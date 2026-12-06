Vulcanium is maintained as an ordered patch queue (`patches/series`) applied on top of Chromium under [`patches/`](https://github.com/lumexren/vulcanium/tree/master/patches).

## Video decode path

`VulkanVideoDevice` runs as a singleton in the GPU process and probes `vkGetPhysicalDeviceVideoCapabilitiesKHR` for H.264, HEVC (8-bit and Main 10), VP9 (8-bit and Profile 2), and AV1 (8-bit and Main 10), along with exportable `NV12` / `P010` DRM modifiers and `VK_EXT_memory_budget` headroom.

`VulkanVideoDecoder` (`VideoDecoderType::kVulkan`) uses FFmpeg's `AV_HWDEVICE_TYPE_VULKAN` to decode frames and copies them through a 6-slot async `VkCommandPool`/`VkCommandBuffer`/`VkFence` ring (preferring a dedicated `VK_QUEUE_TRANSFER_BIT` queue) into tiled `NV12` or `P010` DMA-BUFs. Those DMA-BUFs are wrapped as `SharedImage`s via `MailboxVideoFrameConverter` and sampled directly by GaneshVulkan, ANGLE Vulkan, or Skia Graphite using `samplerYcbcrConversion`.

Output slots and `VkDeviceMemory` allocations are recycled strictly on GPU fence completion (`GpuSlotSync`: sync tokens, Ganesh `VulkanFenceHelper`, Graphite recorder flush callbacks, or chained ANGLE `VkFence`s) rather than polling timers. Before admitting a new decoder session, `VulkanVideoDevice` checks live VRAM budget against estimated DPB and pool usage, falling back to software decoding if VRAM is tight or `VULCANIUM_MAX_DECODERS` (default `32`) is reached.

## Video encode path

`VulkanVideoEncodeAccelerator` exposes FFmpeg's `h264_vulkan`, `hevc_vulkan`, and `av1_vulkan` encoders gated by `VulkanVideoDevice` probing. Input `MappableSharedImage` / `STORAGE_DMABUFS` handles are imported into `AVVkFrame` through a 4-slot pipelined command/fence ring with low-latency tuning (`tune=ll`, `usage=stream`), dynamic CBR/VBR bitrate updates, and dynamic resolution reconfiguration. When RGB-to-NV12 conversion is needed, a Vulkan compute shader handles it on GPU, with CPU mapping (`ConvertToMemoryMappedFrame`) as fallback.

## Rendering, WebGL, and Graphite

- **Wayland Vulkan & DMA-BUF pixmaps:** Tiled-first GBM and Vulkan DMA-BUF allocation (`InitializeVulkanBuffer`) supports 8-bit (`RGBA/BGRA/RGBX/BGRX_8888`), 10-bit (`BGRA/RGBA_1010102`), and `RGBA_F16` formats with preserved CSD window alpha.
- **WebGL multi-planar DMA-BUF uploads:** Linux multi-planar video-to-WebGL uploads route through `CopyVideoFrameTexturesToGLTextureViaIntermediateSI`, avoiding `PrefersExternalSampler()` rejections under GaneshVulkan and NVIDIA Xid 13 MMU faults under Skia Graphite.
- **Experimental Skia Graphite + Dawn Vulkan:** Opting into `SkiaGraphite` uses `SkiaOutputDeviceBufferQueue` with `SharedTextureMemoryDmaBuf`, `kSkiaGraphiteUsePersistentCache`, per-plane multi-planar sampling, and `DRM_FORMAT_P010` / `MultiPlanarFormatP010` support for 10-bit hardware playback.
- **Linux WebGPU by default:** `vulkan/0008` enables WebGPU on Linux out of the box without requiring `--enable-unsafe-webgpu`.

## Patch directories

- **`branding/`**: Hides the `--enable-unsafe-webgpu` startup banner (`0002`). Internal browser strings, profile paths, and PWA IDs stay stock Chromium/Helium; packaging identity uses `.desktop` files, `CHROME_DESKTOP`, and `CHROME_VERSION_EXTRA`.
- **`vulkan/`**: ANGLE DMA-BUF modifier fallback, narrowed `VK_IMAGE_LAYOUT_GENERAL` transitions, dropping `VkExportMemoryAllocateInfo` on DMA-BUF import, multi-planar YCbCr DMA-BUF import, NVIDIA `disable_rgb_to_yuv_conversion` PCI ID match, experimental Linux Wayland Skia Graphite + Dawn Vulkan (`P010` included), WebGL multi-planar DMA-BUF fix, default Linux WebGPU enablement, and the `chrome://gpu` Vulkan Video status panel.
- **`wayland/`**: Enabling Vulkan on Wayland, tiled-first GBM and Vulkan DMA-BUF pixmap allocation, CSD window alpha preservation, and conditional `wp_linux_drm_syncobj_manager_v1` handling.
- **`video-decode/`**: `VulkanVideoDevice`, FFmpeg Vulkan decoder enablement, and `VulkanVideoDecoder`.
- **`video-encode/`**: FFmpeg Vulkan encoder enablement and `VulkanVideoEncodeAccelerator`.

For per-patch descriptions and target files, see [`patches/README.md`](https://github.com/lumexren/vulcanium/blob/master/patches/README.md).
