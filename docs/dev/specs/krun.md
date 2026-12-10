# krun Runtime Spec

- [Summary](#summary)
- [User Story](#user-story)
- [Scope](#scope)
- [How krun Runs a Container](#how-krun-runs-a-container)
- [Eligibility](#eligibility)
- [Configuration](#configuration)
- [Command Contract](#command-contract)
- [Sizing the MicroVM](#sizing-the-microvm)
- [Lifecycle](#lifecycle)
- [Setup Assistant](#setup-assistant)
- [Status Reporting](#status-reporting)
- [Upstream Dependencies](#upstream-dependencies)
- [Maintenance Plan](#maintenance-plan)
- [Risks](#risks)
- [Future Work: API Remoting](#future-work-api-remoting)
- [Appendix A: Measurements](#appendix-a-measurements)
- [Appendix B: Ramalama's krun Support](#appendix-b-ramalamas-krun-support)
- [Appendix C: Implementation Plan](#appendix-c-implementation-plan)

## Summary

This spec adds an opt-in **krun runtime** for Vulkan [container backends](./container-backends.md). With it on, Podman runs the backend's container inside a libkrun microVM instead of a plain Linux container, and the GPU reaches the guest through Venus, Mesa's Vulkan-over-virtio-gpu driver.

- It is a per-backend setting, `<backend>_runtime`, `default` or `krun`; `default` keeps every behavior in the [container backends spec](./container-backends.md).
- Only container backends whose `ContainerPolicy` declares the Vulkan GPU API can use it. Today that is `llamacpp:nathanw`.
- Inference speed under krun matches the plain container on Strix Halo (see [Appendix A](#appendix-a-measurements)).
- Two upstream PRs, pending as of 2026-12-09, lift the design's two limits (see [Upstream Dependencies](#upstream-dependencies)): [containers/crun#2514](https://github.com/containers/crun/pull/2514) raises the 8 GiB GPU memory cap, and [containers/container-selinux#495](https://github.com/containers/container-selinux/pull/495) lets krun run with SELinux labeling on.

## User Story

People running community-built inference images want a hardware boundary between the image and their host. A container shares the host kernel, so a kernel exploit in an image published outside Lemonade reaches the host. A microVM gives the image its own kernel, and only virtio devices cross into the host.

Ramalama offers this as `--oci-runtime krun` (see [Appendix B](#appendix-b-ramalamas-krun-support)). Lemonade's version adds what Ramalama leaves to the user: the GPU annotation, memory sizing, and a setup check for every host package krun needs.

## Scope

- **Platform.** Linux, rootless Podman, one GPU. Docker and rootful Podman are refused by the [Setup Assistant](#setup-assistant).
- **GPU path.** Venus only. Llama.cpp's API remoting backend is [Future Work](#future-work-api-remoting).
- **Backends.** Container backends whose `ContainerPolicy.gpu_api` is `vulkan` (see [Eligibility](#eligibility)). Native backends and ROCm container backends are out of scope: Venus carries Vulkan only, and `/dev/kfd` has no virtio equivalent.

## How krun Runs a Container

`krun` is crun built with libkrun. When Podman runs a container with `--runtime krun`, crun starts a microVM in place of the container's process, with the container's root filesystem shared into the guest over virtiofs. Each piece and its source:

| Piece | Runs on | Comes from |
| --- | --- | --- |
| crun's krun handler | Host, as the container's OCI runtime | `crun-krun` package (Fedora) |
| libkrun VMM, the guest kernel and `init.krun` | Host process; guest PID 1 | `libkrun` package, built with GPU support |
| `virgl_render_server`, which runs Venus commands on the host GPU | Host, sandboxed by crun with `bwrap` | `virglrenderer` built with `-Dvenus=true`, `bubblewrap` |
| Host Vulkan driver (RADV) | Inside `virgl_render_server` | Host Mesa |
| Venus ICD (`virtio_icd.x86_64.json`) | Guest | The image's Mesa. The `vulkan-radv-performance` image ships it |
| llama.cpp built with `GGML_VULKAN` | Guest | The image |

crun 1.30.1 and newer start the host's `virgl_render_server` themselves, and only when the container carries `krun.gpu_flags`; crun 1.27.1 removed the older automatic detection.

## Eligibility

A container backend can use krun when its `ContainerPolicy` sets the new `gpu_api` field to `vulkan`.

| `ContainerPolicy` field | Values | Meaning |
| --- | --- | --- |
| `gpu_api` | `rocm` (default), `vulkan` | The GPU API the image's engine uses. `vulkan` makes `<backend>_runtime` available for the backend |

`llamacpp:nathanw` sets `gpu_api` to `vulkan`. Every other container backend keeps the default, `rocm`.

A `vulkan` policy must leave `user` unset: inside the guest, `/dev/dri` nodes belong to root with mode `0600`, so only an image that runs as root can open them.

A `<backend>_bin` value from [#4102](https://github.com/lemonade-sdk/lemonade/pull/4102) does not change eligibility. A user who points a ROCm backend's `_bin` at a Vulkan tag still gets `rocm`, because the backend's arguments and devices stay ROCm's.

## Configuration

Each eligible backend gets three keys in its recipe's section of `config.json`. They follow the `<backend>_bin` keys from #4102: `ModelManager` generates them from the descriptor through `BackendDescriptor::config_defaults()`, and `docs/tools/gen_backend_boilerplate.py` writes them into `defaults.json`.

| Key | Values | Default | Meaning |
| --- | --- | --- | --- |
| `<backend>_runtime` | `default`, `krun` | `default` | `krun` runs the backend in a microVM |
| `<backend>_krun_gpu_mib` | `auto`, or an integer number of MiB | `auto` | Size of the guest's GPU memory window (see [Sizing the MicroVM](#sizing-the-microvm)) |
| `<backend>_krun_ram_mib` | `auto`, or an integer number of MiB | `auto` | Guest RAM (see [Sizing the MicroVM](#sizing-the-microvm)) |

Example:

```bash
lemonade config set llamacpp.nathanw_runtime=krun
lemonade config set llamacpp.nathanw_krun_gpu_mib=65536
```

`RuntimeConfig` rejects `<backend>_runtime` and the two sizing keys for a backend whose policy is not `vulkan`, and rejects an integer below 1024.

## Command Contract

With `<backend>_runtime` set to `krun`, `ContainerManager::run_command()` builds the [container backends Command Contract](./container-backends.md#command-contract) with these changes, so that every other option stays identical.

Options added:

| Option | Value | Why |
| --- | --- | --- |
| `--runtime` | `krun` | Selects crun's krun handler |
| `--annotation krun.gpu_flags=962` | `VIRGLRENDERER_THREAD_SYNC \| VENUS \| NO_VIRGL \| USE_ASYNC_FENCE_CB \| RENDER_SERVER`, from libkrun's `include/libkrun.h` | Turns on the virtio-gpu device with Venus and the host render server |
| `--annotation krun.gpu_shm_mib` | The window from [Sizing the MicroVM](#sizing-the-microvm) | Raises libkrun's 8 GiB default. Passed only when crun supports it, which needs [containers/crun#2514](https://github.com/containers/crun/pull/2514) (see [Upstream Dependencies](#upstream-dependencies)) |
| `--memory` | `<krun_ram_mib>m` | crun sizes guest RAM from the OCI memory limit; without it the guest gets 1 GiB |
| `--security-opt=label=disable` | Fixed | `container-selinux` 2.251 denies the libkrun VMM (`container_kvm_t`) `write` on the render server's `memfd:vkr-shmem` (`container_runtime_tmpfs_t`), and every Venus blob allocation fails. Dropped once [containers/container-selinux#495](https://github.com/containers/container-selinux/pull/495) ships (see [Upstream Dependencies](#upstream-dependencies)) |
| `--label ai.lemonade.runtime=krun` | Fixed | Lets a client tell microVM containers apart |

Options changed:

| Option | Default runtime | krun runtime | Why |
| --- | --- | --- | --- |
| `-v` | `<host>:<dest>:ro,z` | `<host>:<dest>:ro` | Labeling is disabled, so relabeling with `z` would change the model files' labels to no effect |
| `--device` | `ContainerPolicy.devices` | `/dev/dri` | crun refuses `krun.gpu_flags` without `/dev/dri` in the container; Venus needs no other node |

`--init`, `--cap-drop=all`, `--security-opt=no-new-privileges`, `--group-add keep-groups`, `--network` with the `--internal` network, and `-p 127.0.0.1:<port>:<port>` stay as they are. All of them were measured to work under krun (see [Appendix A](#appendix-a-measurements)).

### Complete Example

The [Complete Example](./container-backends.md#complete-example) in the container backends spec, with `llamacpp.nathanw_runtime=krun` and both sizing keys at `auto`, becomes:

```
podman run \
  --rm \
  --init \
  --runtime krun \
  --annotation krun.gpu_flags=962 \
  --annotation krun.gpu_shm_mib=131072 \
  --memory 4096m \
  --name lemonade-13305-llamacpp-nathanw-Qwen3-4B-GGUF \
  --label ai.lemonade \
  --label ai.lemonade.recipe=llamacpp \
  --label ai.lemonade.backend=nathanw \
  --label ai.lemonade.model=Qwen3-4B-GGUF \
  --label ai.lemonade.port=8001 \
  --label ai.lemonade.runtime=krun \
  --cap-drop=all \
  --security-opt=no-new-privileges \
  --security-opt=label=disable \
  --pull=never \
  --network=lemonade-13305-llamacpp-nathanw-Qwen3-4B-GGUF \
  --device /dev/dri \
  --group-add keep-groups \
  -v /home/alice/.cache/huggingface/hub/models--unsloth--Qwen3-4B-GGUF/snapshots/a1b2c3d4e5f67890a1b2c3d4e5f67890a1b2c3d4/Qwen3-4B-Q4_K_M.gguf:/mnt/models/Qwen3-4B-Q4_K_M.gguf:ro \
  --env HOME=/tmp \
  -p 127.0.0.1:8001:8001 \
  docker.io/kyuz0/amd-strix-halo-toolboxes@sha256:<digest> \
  llama-server -m /mnt/models/Qwen3-4B-Q4_K_M.gguf --ctx-size 8192 --port 8001 --host 0.0.0.0 --jinja --metrics --parallel 1
```

## Sizing the MicroVM

A krun guest has two memory sizes, and under Venus they scale with different things:

| Size | What lives in it | `auto` value | Basis |
| --- | --- | --- | --- |
| GPU window (`krun_gpu_mib`) | Every Vulkan allocation llama.cpp maps. On a UMA GPU such as Strix Halo, ggml-vulkan allocates weights, KV cache and compute buffers from memory that is both device-local and host-visible and maps each one, and falls back to device-local-only memory only when an allocation fails, not when its mapping fails. Venus does expose device-local-only types, which take no window | The AMD GPU's VRAM plus GTT, from `SystemInfo::get_amd_vram()` and `SystemInfo::get_amd_gtt()`, which together bound what RADV can allocate on a UMA GPU | An allocation past the window fails with `vk::Device::mapMemory: ErrorOutOfDeviceMemory`. The window reserves guest address space, not host RAM. **Unverified:** the largest window libkrun accepts |
| Guest RAM (`krun_ram_mib`) | The guest kernel, `llama-server`'s CPU-side buffers, and page cache for the model file, which virtiofs pages in on demand | 4096 MiB | A 1.1 GB model loads and generates in a 1 GiB guest |

When crun lacks `krun.gpu_shm_mib`, pending in [containers/crun#2514](https://github.com/containers/crun/pull/2514), the window stays at libkrun's 8 GiB default whatever `krun_gpu_mib` says, and `lemond` logs once per load that the backend's weights, KV cache and buffers must fit in 8 GiB.

## Lifecycle

These are the differences from the [`ContainerProcess`](./container-backends.md#serverprocess) lifecycle:

| Event | Behavior under krun |
| --- | --- |
| Install, upgrade, uninstall | Unchanged. The same image runs under both runtimes |
| `<backend>_runtime` or a sizing key changes | Inside `/internal/set`, a loaded model on that backend is reloaded under the new setting, the way a `<backend>_bin` change is in #4102 |
| Stop | `stop --time 0`. SIGTERM does not reach a process inside the guest, so the default `--time 10` always waits the full 10 seconds before SIGKILL. `llama-server` holds no state to flush |
| `exec` | Not supported by crun's krun handler. `lemond` never runs `exec`, so nothing changes |

## Setup Assistant

With `<backend>_runtime` set to `krun`, the backend runs these checks after the [container backends checks](./container-backends.md#setup-assistant) for its install type, and reports `action_required` while any fails. The checks rerun on each `/system-info` request, like the existing ones.

| Check | Fails when | `action` |
| --- | --- | --- |
| Rootless Podman | The container tool is Docker, or Podman is rootful | Unset `CONTAINER_HOST` to use rootless Podman (Docker: the Podman install command for the host's `ID`) |
| krun installed | `krun` is not on `PATH` | `sudo dnf install crun-krun` on `fedora`; otherwise "Install crun built with libkrun with the host's package manager" |
| crun new enough | `krun --version` reports below 1.30.1, the first release that starts the host's render server | Update crun |
| KVM accessible | The account cannot read and write `/dev/kvm` | 1. `sudo usermod -aG kvm $USER` (`lemonade` for `lemond.service`)<br>2. Log out and back in (`sudo systemctl restart lemond`) |
| Render server installed | Neither `/usr/libexec/virgl_render_server` nor `/usr/lib/virgl_render_server` exists | The install command for `virglrenderer` for the host's `ID` |
| bubblewrap installed | `/usr/bin/bwrap` does not exist | The install command for `bubblewrap` for the host's `ID` |

The SELinux check for `/dev/kfd` does not apply, since a krun container gets no `/dev/kfd`.

## Status Reporting

`/system-info` adds one field to each eligible backend: `runtime`, `default` or `krun`, from `<backend>_runtime`. `lemonade backends` prints it next to the backend's state, and the Backend Manager panel shows it as a badge. Panel and CLI changes are left to their code owners.

## Upstream Dependencies

The design works on today's packages within the 8 GiB window and with SELinux labeling off. Two upstream changes lift those limits, and Lemonade picks each up without a spec change:

| Change | Project | State | What Lemonade does once it ships |
| --- | --- | --- | --- |
| `krun.gpu_shm_mib` annotation, passing the size to `krun_set_gpu_options2()`, which libkrun 1.19.8 already exports | containers/crun | Proposed in [containers/crun#2514](https://github.com/containers/crun/pull/2514), which works on this host: a 14 GiB KV cache that fails at the default window loads with a 32 GiB one | Passes the annotation when `krun --version` is at or above the release that ships it |
| Honor `GGML_VK_DISABLE_HOST_VISIBLE_VIDMEM` on UMA GPUs, so weights and KV cache use device-local-only memory and take no window. Three lines in `ggml-vulkan-buffers.cpp`; the variable is ignored on UMA today | ggml-org/llama.cpp | Drafted and works on this host with stock crun: a 14 GiB KV cache loads. Costs about 1.5 ms per generated token under krun (see [Appendix A](#appendix-a-measurements)) | Needs no Lemonade change beyond setting the variable under krun, once the backend's image includes the fix. The alternative to the crun change when that is not accepted |
| Allow `container_kvm_t` to read and write `container_runtime_tmpfs_t` memfds | containers/container-selinux | Proposed in [containers/container-selinux#495](https://github.com/containers/container-selinux/pull/495). The rule `allow container_kvm_t container_runtime_tmpfs_t:file { getattr read write map };`, loaded as a local module on this host, lets Venus run with labeling on and `ro,z` mounts, with no further denials | Drops `label=disable` and restores `z` on mounts when the installed `container-selinux` includes the rule |

## Maintenance Plan

- **CI.** `test/cpp/test_container_manager.cpp` asserts the krun options, the eligibility rules and every check above against a fake `ContainerHost`, under `add_cpp_ci_test(... CI ON ...)`. CI runners have no GPU passthrough into a VM, so CI does not start a microVM.
- **Human testing.** Each PR that changes krun options is tested by hand on a Strix Halo host with Fedora and `crun-krun`: load a model, chat, unload, and a model whose buffers exceed 8 GiB.
- **Ongoing.** No per-release work: krun uses the backend's existing image pin. A new Vulkan container backend opts in by setting `gpu_api`.

## Risks

- **SELinux off for the VMM process.** `label=disable` takes the SELinux confinement off the libkrun VMM, which runs on the host. The guest kernel, not SELinux, then separates the image from the host. This needs review from the networking and security code owner, and lasts until [containers/container-selinux#495](https://github.com/containers/container-selinux/pull/495) ships.
- **More host code in the trust boundary.** `virgl_render_server` and the host's RADV parse commands from the guest. crun sandboxes the render server with `bwrap`, with no network and a read-only host filesystem.
- **One distribution.** `crun-krun` ships only on Fedora (its spec: "krun only exists on fedora"). Other distributions see the "krun installed" check fail with a generic step.

## Future Work: API Remoting

Llama.cpp's VirtGPU backend (`GGML_VIRTGPU`, merged in ggml-org/llama.cpp#18718 on 2026-01-28) forwards ggml calls over virtio-gpu to a host ggml backend, instead of forwarding Vulkan commands. It would not need Vulkan in the guest and would avoid Venus's mapping window. It becomes a third `<backend>_runtime` value once all of these ship:

1. virglrenderer's APIR support (merge request !1590, open since 2026-01-09).
2. A crun or libkrun option that selects APIR on Linux. Neither project has APIR code today.
3. An x86_64 image with the guest frontend. Ramalama's `quay.io/ramalama/remoting` is arm64-only.

Llama.cpp's `docs/backend/VirtGPU.md` lists Linux as "under development".

## Appendix A: Measurements

All measurements were taken on 2026-12-09 on one host: Fedora 45 Kinoite, kernel 7.3.8, AMD Radeon 8060S (Strix Halo), 62 GiB RAM, Podman 6.2.1 rootless, crun-krun 1.31, libkrun 1.19.8, virglrenderer 1.3.0, container-selinux 2.251.0. The image was `docker.io/kyuz0/amd-strix-halo-toolboxes:vulkan-radv` (Fedora 44, Mesa 26.1.8), and the model was `unsloth/Qwen3-1.7B-GGUF` Q4_K_M.

`llama-bench -p 512 -n 128 -ngl 99 -fa 1`:

| Runtime | pp512 (t/s) | tg128 (t/s) |
| --- | --- | --- |
| Plain container (`crun`) | 3120.94 ± 317.83 | 144.59 ± 10.36 |
| krun, Venus | 3189.24 ± 259.56 | 143.94 ± 5.62 |

The same benchmark with llama.cpp `0bc838c` built with the UMA patch in [Upstream Dependencies](#upstream-dependencies), `-r 5`, two runs each under krun:

| Runtime | `GGML_VK_DISABLE_HOST_VISIBLE_VIDMEM` | pp512 (t/s) | tg128 (t/s) |
| --- | --- | --- | --- |
| Plain container | Unset | 4465.62 ± 143.56 | 156.69 ± 0.38 |
| Plain container | `1` | 4415.23 ± 168.37 | 147.60 ± 0.56 |
| krun, Venus | Unset | 4306.97 / 4250.93 | 152.56 / 153.20 |
| krun, Venus | `1` | 4306.58 / 4289.88 | 124.21 / 125.07 |

Other results:

| Test | Result |
| --- | --- |
| `--runtime krun --device /dev/dri`, no annotation | Guest has no `/dev/dri` |
| `krun.gpu_flags=962`, SELinux labeling on | `vulkaninfo`: `ERROR_OUT_OF_HOST_MEMORY`; guest kernel: `RESOURCE_CREATE_BLOB` answered `ERR_UNSPEC`; host audit log: AVC denial described in [Command Contract](#command-contract) |
| `krun.gpu_flags=962`, `label=disable` | Guest device `Virtio-GPU Venus (AMD Radeon 8060S Graphics (RADV STRIX_HALO))`, 129585 MiB reported |
| Context 57344 (about 7.5 GiB of Vulkan buffers) | Loads |
| Context 65536 (about 8.3 GiB) | `mapMemory: ErrorOutOfDeviceMemory` |
| Context 131072, crun with [containers/crun#2514](https://github.com/containers/crun/pull/2514) and `krun.gpu_shm_mib=32768` | Loads, 112 t/s generation |
| 1.1 GB model, `--memory 1g` | Loads and generates |
| Lemonade's `--internal` network with `-p 127.0.0.1:18765:18765` | `/health` and `/v1/chat/completions` answer from the host |
| `podman stop --time 10` | Takes 10 s |
| llama.cpp `0bc838c` with the `GGML_VK_DISABLE_HOST_VISIBLE_VIDMEM` UMA patch, stock crun, context 131072 | Loads with the variable set; fails with `mapMemory: ErrorOutOfDeviceMemory` without it |
| `podman exec` | "the handler does not support exec" |

## Appendix B: Ramalama's krun Support

Ramalama v0.26.0's whole Linux krun integration is `--oci-runtime krun`, which `ramalama/engine.py` `add_oci_runtime()` turns into `podman run --runtime krun`. Ramalama checks nothing on the host, adds no annotation and sets no memory, so under crun 1.27.1 and newer its krun containers run on the CPU with 1 GiB of RAM unless the user passes `--annotation krun.gpu_flags=...` and `--memory` through `--engine-args`. Its `quay.io/ramalama/ramalama` image is built with `GGML_VULKAN` and Mesa from the `slp/mesa-libkrun-vulkan` COPR. Ramalama issue containers/ramalama#1533 tracks microVM support.

| Concern | Ramalama v0.26.0 | Lemonade |
| --- | --- | --- |
| Selection | `--oci-runtime krun` per command | `<backend>_runtime=krun` per backend, persisted |
| GPU | Not enabled | `krun.gpu_flags=962` |
| Guest RAM | 1 GiB | 4 GiB, configurable |
| GPU window | 8 GiB | Sized to the GPU, once [containers/crun#2514](https://github.com/containers/crun/pull/2514) ships |
| SELinux | `label=disable` on every container by default | `label=disable` under krun only, until [containers/container-selinux#495](https://github.com/containers/container-selinux/pull/495) ships |
| Host checks | None | [Setup Assistant](#setup-assistant) |

## Appendix C: Implementation Plan

The work lands as four PRs on top of #4102, after this spec is approved as an RFC.

1. **Upstream (in parallel, not blocking).**
   1. Land the `krun.gpu_shm_mib` annotation in containers/crun ([#2514](https://github.com/containers/crun/pull/2514)).
   2. Land the `container_kvm_t` memfd rule in containers/container-selinux ([#495](https://github.com/containers/container-selinux/pull/495)).
2. **PR 1: Descriptor and configuration.**
   1. Add `ContainerGpuApi { Rocm, Vulkan }` and `ContainerPolicy::gpu_api` in `backend_descriptor.h`; set `Vulkan` on `llamacpp:nathanw` in `llamacpp.h`.
   2. Generate `<backend>_runtime`, `<backend>_krun_gpu_mib` and `<backend>_krun_ram_mib` in `BackendDescriptor::config_defaults()` for each `vulkan` policy; regenerate with `gen_backend_boilerplate.py`.
   3. Validate the keys in `runtime_config.cpp`, and reload a loaded model when one changes, through the path #4102 uses for `<backend>_bin`.
   4. Tests: `test_runtime_config_backend_validation.cpp`.
3. **PR 2: `ContainerManager`.**
   1. Add `runtime` (`default` or `krun`), `krun_gpu_mib` and `krun_ram_mib` to `ContainerRunSpec`.
   2. In `ContainerManager::run_command()`, apply the [Command Contract](#command-contract) changes when `runtime` is `krun`.
   3. Add `ContainerManager::check_krun()` with the [Setup Assistant](#setup-assistant) checks, reading the host only through `ContainerHost`; add `krun --version` parsing and the `gpu_shm_mib` capability gate.
   4. Pass `--time 0` from `ContainerManager::stop()` for krun containers.
   5. Tests: `test_container_manager.cpp` covers each option, each check and the version gate.
4. **PR 3: Wiring and status.**
   1. In `ContainerProcess::start()`, read `<backend>_runtime` and the sizing keys, resolve `auto` from `SystemInfo::get_amd_vram()` and `SystemInfo::get_amd_gtt()`, and fill the new `ContainerRunSpec` fields.
   2. Call `check_krun()` from `container_setup_failure()` in `backend_ops.cpp` when the backend's runtime is `krun`.
   3. Add `runtime` to each eligible backend in `/system-info`, and print it in `lemonade backends`.
5. **PR 4: Documentation.** A krun section in `docs/guide/configuration/README.md`, a link from [container-backends.md](./container-backends.md), and an entry in `docs/api` for the new `/system-info` field.

Manual test before each PR merges, on Strix Halo with Fedora:

1. `lemonade config set llamacpp.nathanw_runtime=krun` with `crun-krun` removed: the backend is `action_required` and the action is `sudo dnf install crun-krun`.
2. Install `crun-krun`: the backend becomes `installed` without restarting `lemond`.
3. Load `Qwen3-4B-GGUF` on `llamacpp:nathanw`, chat, and unload in under 2 s.
4. Load a model whose buffers exceed 8 GiB: it loads with crun built from [containers/crun#2514](https://github.com/containers/crun/pull/2514), and fails with the logged 8 GiB message on stock crun.
5. Switch back to `default` with the model loaded: it reloads in a plain container.
