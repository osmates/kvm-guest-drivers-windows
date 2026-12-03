# viogpu3d user-mode drivers

The Direct3D 10, 11 and 12 driver of viogpu3d, and the Vulkan driver it runs on:

- `viogpu3d_umd.dll` (64-bit processes) and `viogpu3d_umd_x86.dll` (x86 processes): `OpenAdapter10_2` and
  `OpenAdapter12`. Direct3D 10 and 11 on DXVK, linked in; Direct3D 12 on vkd3d-proton.
- `viogpu3d_vkd3d.dll` and `viogpu3d_vkd3d_x86.dll`: vkd3d-proton built with its vkd3d.h API and without D3DKMT, a DLL
  of its own (LGPL-2.1), which the Direct3D 12 driver loads by path.
- `vulkan_virtio.dll` and `vulkan_virtio_x86.dll` with their manifests: Mesa's Venus Vulkan driver for Windows.
- `viogpu3d_umd_notices.txt`: the licences of the third-party code in these DLLs.

The INF installs them in the driver store and names them by full path, so they never go to System32.

## Layers

- `triton/`: Triton's Direct3D 10/11, 12 and DXGI DDI layers, MIT, vendored (`triton/README.md`). They turn the
  runtime's DDI calls into `ID3D11Device` and `ID3D12Device` calls on the device below.
- `src/`: `OpenAdapter10_2`, `OpenAdapter12` and the backends Triton calls.
- `dxvk/`, `vkd3d-proton/`, `mesa/`: submodules, forks for now (below).

## How it works

- `OpenAdapter10_2` and `OpenAdapter12` take the adapter only when the kernel driver answers
  `DXGKQAITYPE_UMDRIVERPRIVATE` with its tag, 3D, the host-visible region and the Venus capability set.
- `CreateDevice` loads the Venus driver of its own architecture from its own folder and makes a Vulkan instance with
  the runtime's adapter, device and callbacks (`VkD3DDDICallbacksMESA`, Mesa merge request 38731). Venus then makes its
  contexts, allocations and submissions through the runtime, not D3DKMT. DXVK or vkd3d-proton takes that instance.
- Shared textures and primaries are blobs the runtime allocates. The surface's record (`VIOGPU3D_SURFACE`,
  `shared/viogpu3d_uapi.h`) follows the blob request in the allocation's private data, so a process that opens the
  resource imports the blob.
- Before a flip of a scanout primary the frame is submitted and the present's kernel context waits on the GPU for it.
  After each Direct3D 12 `ExecuteCommandLists` the queue's kernel context waits for vkd3d-proton's work the same way.
- With `VIOGPU3D_UMD_LOG` naming a folder, each process writes its log lines to `<folder>\<exe>-<pid>.log`.

## Status

- Built with llvm-mingw for aarch64, arm64ec and i686: an ARM64X DLL for the ARM64 package and an x86 one. Not built
  for x86-64, so there is no x64 package with these drivers yet. Not built with MSVC.
- Run in Windows 11 ARM64 guests on OSMates: Direct3D 11 and 12 devices in ARM64, x64 and x86 processes, DWM composing
  the desktop on Venus, Direct3D 11 and 12 windows presenting, D3D9 through D3D9On12.
- Not done: a D3D9 DDI; opening Direct3D 12 shared resources; waits on CPU-signalled Direct3D 12 fences, which are
  kernel packets the driver never sees.
- `tests/run-host-tests.sh` builds the platform-free parts with the build machine's compiler and runs their unit tests.
  `tests/check-package.sh` checks a built package: exports, imports (no D3DKMT import in the Direct3D drivers and
  vkd3d-proton), versions and notices.

## Dependencies

All three submodules point at forks with changes that are not upstream yet:

- DXVK: a `umd` build option (static libraries, no GDI or D3DKMT imports) and C entry points for a user-mode driver.
- vkd3d-proton: an option to build without D3DKMT, an option to build `vkd3d-proton.dll` with the vkd3d.h API, and a
  `pNext` for the Vulkan instance it creates.
- Mesa: Venus for Windows is Mesa merge request 38731, not merged. The submodule is an earlier state of it with a
  fallback to one context per ring for kernel drivers without hardware queues, which this kernel driver needs.

Until these are in the official repositories at a tag, these drivers cannot be built from official sources.

## Building

Not part of `buildAll.bat` yet. Each submodule builds with meson; the DLLs, manifests and notices go to
`umd\bin\<arch>`, where `viogpu3d.vcxproj` packs them next to the `.sys`. So far they have been built on macOS with
llvm-mingw only.

## Licences

- `src/`, `tests/`: BSD-3-Clause, as `viogpu3d/LICENSE`.
- `triton/`: MIT, Turing Software LLC.
- DXVK: zlib; its libdisplay-info and dxbc-spirv subprojects: MIT.
- vkd3d-proton: LGPL-2.1, as DLLs of their own; dxil-spirv and dxbc-spirv in them: MIT.
- Mesa's Venus driver: mostly MIT, some files under other permissive licences.
- The llvm-mingw runtime, linked statically into every DLL: mingw-w64's runtime licence and LLVM's Apache-2.0 with
  LLVM exceptions.
