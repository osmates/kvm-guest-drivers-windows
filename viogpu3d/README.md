# viogpu3d

A full WDDM driver (render and display) for a virtio GPU with 3D: virgl contexts, blob resources and Venus. It lives
in its own directory with its own copy of viogpu's `common` code, its own names, GUIDs and INF, so that the
display-only driver in `viogpu` stays as it is.

## Status

- Compiled for Windows 11 ARM64 and x64 with clang and lld-link through `Tools/build-macos.sh`. Not built with MSVC yet.
- WDDM 2.9 with hardware queues since 2026-12-04, so that Mesa's Venus ICD of merge request 38731 runs unchanged; not
  run in a guest yet. Before that, WDDM 2.0, run in Windows 11 ARM64 guests on OSMates' accelerated GPU: the desktop
  on this adapter at the host's size from boot on, DWM composing on Venus, Direct3D 11 and 12 windows presenting in
  ARM64, x64 and x86 processes, D3D9 apps through D3D9On12.
- dxgkrnl fails the adapter after a successful start, code 43, when its software key has no `UserModeDriverName`
  (`Microsoft-Windows-DxgKrnl-Admin` event 549, "Object Name not found", `StartAdapter_AddAdapterFailed`). So the
  package always carries the Direct3D driver, and the build refuses to pack it without the Direct3D driver's DLLs,
  which come from this or an earlier `--d3d-umd`.
- The package carries Mesa's Venus Vulkan driver, cross-built with llvm-mingw, named by `VulkanDriverName` and
  `VulkanDriverNameWow`, and the Direct3D 10, 11 and 12 user-mode driver of `umd/`, named by `UserModeDriverName` and
  `UserModeDriverNameWow`, with vkd3d-proton beside it. On ARM64 the 64-bit DLLs are ARM64X, for ARM64 and x64
  processes; on x64 they are x64. The `_x86` DLLs serve x86 processes. What works and what fails: `umd/README.md`.
- WDDM 2.9 needs Windows 11 or Windows Server 2022. No Windows 10 client release has it, so the Win10 package
  starts only on Server 2022.

## Device

- Needs `VIRTIO_GPU_F_VIRGL` and Venus. Without either the device fails to start and Windows keeps Basic Display.
- Takes `EDID`, `RESOURCE_BLOB`, `CONTEXT_INIT` and `BLOB_ALIGNMENT` when offered.
- Venus needs blobs, context init, the `VENUS` capability set and the host-visible region: shared memory region 1
  of a `VIRTIO_PCI_CAP_SHARED_MEMORY_CFG` capability, which may sit behind a 64-bit BAR of 4 GiB. The driver needs it
  for the surfaces dxgkrnl asks for (below).
- The INF matches QEMU's virtio-gpu-gl-pci (subsystem `1100`, revision 1, the IDs of QEMU's 2D GPU too) and
  OSMates' accelerated GPU (subsystem `1af4:1101`, revision 2). OSMates' 2D GPU is revision 1, so viogpudo keeps it
  with both drivers installed.

## Model

- WDDM 2.9 with GPU virtual addressing (GpuMmu) and software scheduling. The page tables are written by the CPU, in
  the implicit system memory segment (segment 0), one page each, as `DXGK_PAGE_TABLE_LEVEL_DESC` documents for that
  segment: two levels of 256 entries and a root of 16 over 32 bits. The device never reads a GPU virtual address: it
  addresses memory by resource. VidMm makes and fills them through `UPDATE_PAGE_TABLE`.
- One segment: a 1 GiB aperture of system memory.
- 64 nodes, numbered by engine as the ICD's interface numbers them: 0 the blit node, the system's, in physical mode,
  so CDD's context there gets the documented allocation list in `DxgkDdiPresent` (below); 1 paging; 2 graphics, where
  the ICD makes its hardware queue context; 3 to 63 others. The Direct3D drivers open their present and queue
  contexts on node 8 (`VIOGPU3D_NODE_RUNTIME`, `shared/viogpu3d_uapi.h`), apart from the hardware queue node. Every
  node but the system's reports `GpuMmuSupported`: without it dxgkrnl refuses every virtual context with
  `STATUS_INVALID_PARAMETER` before the driver sees it.
- Hardware queues on nodes 2 to 63: `DxgkDdiSubmitCommandToHwQueue` hands each packet to the submit thread, which
  sends its commands at `PASSIVE_LEVEL` in the order the scheduler gave them. A packet completes once every fenced
  command it sent has signalled; the queue's progress fence then takes the value of its last completed packet, in
  order, and `DXGK_INTERRUPT_MONITORED_FENCE_SIGNALED` names the node. The fence only rises: one dxgkrnl already moved
  past that value, as it does for a lost device, stays where it is. Node 2 reports
  `ContextSchedulingSupported`: `DxgkDdiSuspendContext` completes, with `DXGK_INTERRUPT_SUSPEND_CONTEXT_COMPLETED`,
  once the context's queues have nothing running.
- An allocation's driver object comes from `DxgkCbAcquireHandleData`, released with `DxgkCbReleaseHandleData` when
  the call is done. dxgkrnl answers `DxgkCbGetHandleData` with NULL to a WDDM 2.x driver (DxgKrnl event 494, "WDDM2
  driver calls WDDM1.x DDI!").
- A DMA buffer of a legacy context completes once every fenced command it sent has signalled, in the order the
  scheduler gave them.
- One Venus context of the driver's own, made at start, which gets no Venus command: its blobs are plain shared
  memory on the host.
- Preemption only between DMA buffers: a preemption is reported once the node has nothing left.
- A GPU timeout resets its node alone (`SupportPerEngineTDR`, each node its own engine group). The host already has
  every command of the node's DMA buffers and packets, so `DxgkDdiResetEngine` aborts all of them, reports the last
  DMA buffer as the last aborted fence and moves each hardware queue's progress fence of that node to what was
  submitted.

## Interface for user-mode drivers

`shared/viogpu3d_uapi.h` is the interface of Mesa's Venus driver for Windows (`src/virtio/virtio-gpu/wddm_hw.h`,
merge request 38731 as of 2026-11-30): the same tags, layouts and engine numbers.

- `DXGKQAITYPE_UMDRIVERPRIVATE`: the adapter's LUID, capability sets and DRM context (none). The Venus bit is set only
  when blobs, context init and the host-visible region are there as well.
- Contexts: the ICD makes one context with a hardware queue on the graphics node, and on the paging node
  synchronization-only contexts.
- Escapes: `CAPSET`, `CONTEXT_INIT` (on a device), `RESOURCE_INFO`, `BLOB_MAP` and its unmap, `EXEC_BUF` (on a
  context, returns the fence). `BLOB_MAP` maps with `DxgkCbMapMemory`, and for a 32-bit process with
  `MmMapLockedPagesSpecifyCache`, which maps into its own 32-bit range: a WOW64 process reads only the low half of
  the pointer. A 32-bit process that still gets a view past 4 GiB gets the map refused.
- Allocation private data: `ALLOCATE_BLOB` of `HOST3D` memory, and `ALLOCATE_3D`. The resource id and, for a blob,
  its real size come back. A blob's size is rounded up to the device's blob alignment, 16 KiB on a Mac host. A blob
  the host refuses is logged with the process id, its context's name (the ICD names it after the process), the memory
  id, the rounded size and the size the ICD asked.
- Resource private data: `CREATE_RESOURCE`, and a `SUBMIT` command that the host runs before it makes the blob.
- Submissions, on hardware queues and on legacy virtual contexts: `SUBMIT`, `FENCE` (waits for an `EXEC_BUF` fence),
  `TRANSFER_TO_HOST`, `TRANSFER_FROM_HOST` and `NOP`.
- Not there: `RESOURCE_BUSY`, `BLIT_INIT`, guest memory blobs.
- OSMates' own: `VIOGPU3D_SURFACE`, a surface's record after `VIRTIO_WDDM_CREATE_ALLOCATION` in the allocation's
  private data. The user-mode driver writes it for its shared textures, this driver for its own surfaces, and a
  process that opens an allocation reads what it is from it.
- OSMates' own: `VIOGPU3D_ALLOCATE_EMPTY_TAG`, an allocation that names no memory: no host resource, a page of
  aperture, refused for presents, maps and opens, and not CPU visible. The Direct3D 12 driver gives one to heaps
  and committed resources that have no memory of their own in the kernel, because the Direct3D 12 runtime answers
  `SetResidencyPriority` itself and refuses an object without an allocation.

## Surfaces dxgkrnl asks for

- The shared primary and GDI textures: Venus blobs of the driver's own context (`HOST3D`, blob id 0, mappable), one
  linear plane of rows `width * 4` rounded up to 16 bytes, as Metal pads a linear texture's rows on Apple GPUs.
  Not CPU visible (`NonCpuVisiblePrimary`). Any process's Venus driver imports them, so the Direct3D driver opens them.
- Shadow and staging surfaces, and CPU-visible GDI staging surfaces: guest memory the CPU draws in, with no host
  resource, accessed physically (`DXGK_ALLOCATIONINFOFLAGS_WDDM2_0.AccessedPhysically`). For CDD's boot blts on the
  physical system node VidMm then maps the shadow surface into the aperture segment (`MAP_APERTURE_SEGMENT`, with its
  MDL), and the allocation list names it there; without the flag it stayed in segment 0 at address 0, with no map and
  so no CPU view. The work thread's CPU view comes from that map alone. The first 64 maps and unmaps of these surfaces
  are logged. A process cannot open them as textures.
- Other GDI surfaces are refused: the driver has no GDI hardware acceleration.
- `DxgkDdiPresent` with blt or color fill, on the contexts of GDI and of kernel clients (CDD's, the system's): the
  work thread copies or fills the rows with the CPU when the DMA buffer runs, between those surfaces and blobs whose
  rows Venus described, then flushes the rectangle if the blob is on screen. No stretch, color keys, rotation or
  overlapping blts in one surface. These contexts are on the system node, in physical mode, with a 64 KiB DMA buffer;
  a context with virtual addressing there would have its DMA buffer in the aperture segment: VidMm maps a virtual
  context's DMA buffer into the process's GPU virtual address space, which takes an allocation in a segment. Without a
  DMA buffer CDD's device on this adapter failed in its first context ("Couldn't allocate a contiguous buffer for the
  DMA buffer"), and one in contiguous memory (`DmaBufferSegmentSet` 0) on a virtual context made dxgmms2 fault in
  `AddDmaBufferToPool` (bug check 0x3B). The contexts of user-mode drivers get no DMA buffer, and their blts and fills
  are refused. The first 16 and every 256th present on a physical context log both surfaces' segment and address.
- A present the driver cannot do fails with a status `DxgkDdiPresent` documents: `STATUS_INVALID_HANDLE` when the
  allocation list has no surface where the present needs one, `STATUS_ILLEGAL_INSTRUCTION` for one the device cannot
  run (color keys, rotation, stretch, a surface it cannot copy), and the first eight and every 256th log the context's
  flags and both surfaces. On a context with virtual addressing dxgkrnl 10.0.26100.9444 passes `DxgkDdiPresent` an
  array of `DXGK_PRESENTALLOCATIONINFO`, which Microsoft reserves for the system, where `pAllocationList` lives; read as
  documented, the list names neither surface. So CDD's blts on this adapter failed that way while its system node had
  virtual addressing (until 2026-11-19).

## Display

- One scanout, at sizes up to 8184 a side and 16,777,216 pixels, so 5120 x 2880.
- The VidPN: target modes of every listed size at 60 Hz with the active size equal to the total size, the host's
  display size preferred, only the pinned source's size once a source is pinned, and the other way round; identity and
  centered scaling (the same thing at equal sizes) and identity rotation, since the scanout shows the source as it is.
  The rotation support keeps the offset bits dxgkrnl set: clearing them is bug check 0x113, subtype 0x1C.
  `DxgkDdiIsSupportedVidPn` refuses a path whose pinned source and target differ in size. `DxgkDdiIsSupportedVidPn`,
  `DxgkDdiEnumVidPnCofuncModality` and `DxgkDdiCommitVidPn` log the paths, pins and mode counts they saw;
  `DxgkDdiRecommendMonitorModes`, `DxgkDdiUpdateActiveVidPnPresentPath`, `DxgkDdiQueryChildStatus`,
  `DxgkDdiSetVidPnSourceVisibility` and each new source address log one line.
- Vsync at the 60 Hz the modes report: the flip thread wakes at fixed times from its first vsync on a high resolution
  timer (`ExAllocateTimer` with `EX_TIMER_HIGH_RESOLUTION`), applies a pending flip and reports
  `DXGK_INTERRUPT_CRTC_VSYNC` while `DxgkDdiControlInterrupt` has it on. A wake late by a whole period drops the
  vsyncs it missed. Every 600 vsyncs it logs their mean and longest interval, how many came over 1.5 periods apart,
  how many were dropped and how many it reported, none while dxgkrnl has the interrupt off. The device gives no
  present feedback: the host completes `RESOURCE_FLUSH` at once.
- Modes come from `GET_DISPLAY_INFO` and the EDID, read by data block as viogpudo now does. The host's display size is
  the custom mode. The framebuffer, for the system display before DWM's primaries exist, is sized for the largest
  listed mode at start and grows, in whole MiB, when a larger mode is set.
- A flip shows a 3D resource with `SET_SCANOUT` or a blob with `SET_SCANOUT_BLOB`, by the allocation: dxgkrnl gives
  these primaries segment 0 and address 0. No hardware cursor yet.
- A flip whose present carries a `VIOGPU3D_FLIP_TRACE` as its private data (the user-mode driver's
  `VIOGPU3D_UMD_DEBUG=frame_trace`, `shared/viogpu3d_uapi.h`) is logged when `DxgkDdiSetVidPnSourceAddress` sets it:
  the flip's number, its frame's fence value and the gate value, the time of the present and the time now
  (`KeQueryPerformanceCounter`).

## Not done yet

- The desktop and presents need virglrenderer `b6e26840` (main `575ca684`'s pin) and KosmicKrisp from osmates/mesa
  `2b0fd564`, which adds `kk: Allow linear 2D color attachments` and `kk: Emit fcanonicalize` to main's Mesa pin;
  Direct3D 12 graphics pipelines need the second (`umd/README.md`). Measured with a host app that has both, not with
  main's.
- CDD's blts after VidMm unmaps the shadow surface (a DWM restart, GDI reading the screen) and blts of staging
  surfaces, which have a CPU view only if VidMm maps them again: not measured.
- After a node reset the device put in the error state is the one that queued the node's last DMA buffer, which need
  not be the one whose stream timed out. Node 8 carries DWM's present and queue contexts with every Direct3D
  process's, so a timeout there can take DWM's device. Not measured.
- Basic Display drives the firmware's framebuffer from a root device of its own beside this adapter, as beside
  viogpudo. OSMates' guest agent has Windows show the GPU's output alone (its `display` command at the first logon,
  `display/set` when the host sets the display), which Windows keeps in its display configuration database. No
  documented DDI or callback retires that Basic Display or chooses Windows' topology.
- A D3D9 DDI. D3D9 lists this adapter now that it drives the display, and a HAL device fails with
  `D3DERR_NOTAVAILABLE`; apps that call `Direct3DCreate9On12` get a HAL device through D3D9On12.
- The GPU's own scheduling (hardware scheduling, WDDM 2.7).
- After a power transition the host has lost its contexts and resources; the driver does not report a lost device
  yet.
- Several scanouts, HDR, the hardware cursor.

## Building

On Windows, as the other drivers (`viogpu3d.sln`), with the user-mode drivers, their manifests and
`viogpu3d_umd_notices.txt` put next to the INF before Inf2Cat; the MSBuild projects do not build or copy them yet. On
macOS, `Tools/build-macos.sh --d3d-umd viogpu3d/viogpu3d/viogpu3d.vcxproj` builds the `.sys`, the Direct3D drivers
and a stamped INF in `viogpu3d/Install/Win11/ARM64`, with the Vulkan drivers of three Mesa builds of the
`venus-windows` branch of github.com/osmates/mesa, for `aarch64-w64-mingw32`, `arm64ec-w64-mingw32` and
`i686-w64-mingw32`, configured with `-Dvulkan-icd-dir=bin` (`--venus-icd`, `--venus-icd-arm64ec`, `--venus-icd-x86`),
and vkd3d-proton from the `umd/vkd3d-proton` submodule, and writes the licence notices of the third-party code in
them, with where vkd3d-proton's source is (`umd/README.md`). With `--arch x64` it builds the x64 package in
`viogpu3d/Install/Win11/amd64`, with `--venus-icd` naming an `x86_64-w64-mingw32` Mesa build and no ARM64EC one. The
catalog is made on Windows with Inf2Cat.

## Credits

- viogpu, the display-only driver this copies its common code from: Vadim Rozenfeld and Red Hat.
- viogpu3d of pull request 943 by Max R: the VidPN code here and the shape of the driver.
- The plan for a separate 3D directory: the virtio-win maintainers on pull request 943.
- The user-mode interface: Mesa merge request 38731.
- What dxgkrnl asks of a WDDM 2.x driver without GPU page tables of its own (the segments and queries it needs before
  it starts the adapter): the notes in the Yttrium driver's sources. No code of it is used here.
