# Architecture & Patches

Vulcanium is structured as an ordered patch series (`patches/series`) applied on top of Chromium. All patches live under [`patches/`](https://github.com/lumexren/vulcanium/tree/master/patches).

---

## 1. End-to-End GPU & Video Pipeline

```text
  [Encoded Video Stream]
           │
           ▼  FFmpeg AV_HWDEVICE_TYPE_VULKAN (H.264 / HEVC / VP9 / AV1)
  [VulkanVideoDecoder]  ◄── VRAM Budget Admission (VK_EXT_memory_budget)
           │
           ▼  vkCmdCopyImage (6-slot async ring, preferred Transfer Queue)
  [Tiled NV12 / P010 DMA-BUF]  ◄── GpuSlotSync (event-driven VkFence / Sync FD)
           │
           ▼  MailboxVideoFrameConverter → SharedImage (YCbCr Sampler)
  [GaneshVulkan / ANGLE_VULKAN / Skia Graphite (Dawn)]
           │
           ▼  Ozone/Wayland DMA-BUF Pixmap (tiled-first modifiers)
  [Wayland Compositor]
```

### Key Design Choices
- **Tiled-First DMA-BUFs Everywhere:** Both Wayland compositing pixmaps (`InitializeVulkanBuffer`) and decoded video outputs (`NV12` / `P010`) probe and prefer GPU-tiled DRM modifiers before falling back to `DRM_FORMAT_MOD_LINEAR`.
- **Zero-Timer Fence Synchronization (`GpuSlotSync`):** Output slots and `VkDeviceMemory` allocations are recycled strictly on GPU fence completion (`CommandBufferHelper::WaitForSyncTokens`, Ganesh `VulkanFenceHelper`, Graphite `FlushGraphiteRecorder`, or chained ANGLE `VkFence`) without polling timers or per-frame `vkWaitForFences` stalls.
- **Dynamic VRAM Admission:** `VulkanVideoDevice` tracks live `VK_EXT_memory_budget` headroom and estimates per-session DPB + output pool memory by codec, resolution, and bit depth, falling back cleanly to software decoding when VRAM is tight (capped by `VULCANIUM_MAX_DECODERS`, default `32`).
- **Async Zero-Copy Video Encoding:** `VulkanVideoEncodeAccelerator` (`h264_vulkan`, `hevc_vulkan`, `av1_vulkan`) imports `MappableSharedImage` / `STORAGE_DMABUFS` handles via a 4-slot pipelined `VkCommandPool`/`VkCommandBuffer`/`VkFence` ring and uses a Vulkan `RGB->NV12` compute shader when needed, with CPU upload (`ConvertToMemoryMappedFrame`) as fallback.

---

## 2. Patch Categories

| Directory | Responsibility |
| :--- | :--- |
| **`branding/`** | Vulcanium / Helcanium product strings, `.desktop` / AppStream metadata, and hiding the `--enable-unsafe-webgpu` startup banner. |
| **`vulkan/`** | ANGLE DMA-BUF modifier fallback, narrowed `VK_IMAGE_LAYOUT_GENERAL` transitions, dropping `VkExportMemoryAllocateInfo` on import, multi-planar YCbCr DMA-BUF import, NVIDIA `disable_rgb_to_yuv_conversion` PCI ID match, experimental Linux Wayland Skia Graphite + Dawn Vulkan (`P010` included), WebGL multi-planar DMA-BUF fix, default Linux WebGPU enablement, and the unified `chrome://gpu` Vulkan Video dashboard. |
| **`wayland/`** | Enabling Vulkan on Wayland, tiled-first GBM & Vulkan DMA-BUF pixmap allocation, CSD window alpha preservation, conditional `wp_linux_drm_syncobj_manager_v1` handling, and Wayland PWA `StartupWMClass` window grouping. |
| **`video-decode/`** | `VulkanVideoDevice` capability/modifier/VRAM probing, FFmpeg Vulkan hwaccel enablement, and `VulkanVideoDecoder` (`VideoDecoderType::kVulkan`). |
| **`video-encode/`** | FFmpeg Vulkan encoders (`h264_vulkan`, `hevc_vulkan`, `av1_vulkan`) and `VulkanVideoEncodeAccelerator` with async zero-copy DMA-BUF input and low-latency tuning. |

For file-by-file details, see [`patches/README.md`](https://github.com/lumexren/vulcanium/blob/master/patches/README.md).
