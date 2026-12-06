# `chrome://gpu` Guide

Vulcanium replaces Chromium's single-column **Graphics Feature Status** section on `chrome://gpu` with a two-column view. The left column shows Chromium's standard feature status (with the physical device's Vulkan API version next to `Vulkan`), and the right column summarizes live Vulkan Video codecs, hardware queues, and zero-copy capabilities probed in the GPU process.

## Graphics Features

In a standard Wayland + Vulkan session, expect:

- **Vulkan** (`1.x.y`): `Enabled` — GaneshVulkan is active; the muted label shows the Vulkan API version reported by the driver.
- **Video Decode** / **Video Encode**: `Hardware accelerated` — `VulkanVideoDecoder` and `VulkanVideoEncodeAccelerator` are enabled.
- **WebGPU**: `Hardware accelerated` — Native Linux WebGPU over Dawn Vulkan is enabled.
- **Skia Graphite**: `Disabled` by default (GaneshVulkan is used). Shows `Enabled` if you opt into `SkiaGraphite`.
- **Canvas**, **Compositing**, **Rasterization**: `Hardware accelerated`.

## Vulkan Video Codecs

The top-right table shows hardware decode and encode availability for **H.264**, **HEVC**, **VP9**, and **AV1**.

- **Available**: The driver exposes `VK_KHR_video_decode_queue` / `VK_KHR_video_encode_queue` along with the codec extension, and capability probing succeeded. Hover over the badge to see the probed maximum resolution and bit depth (for example `8192 x 8192 · 10-bit`).
- **Unavailable**: Either the GPU lacks a fixed-function block for that direction (for example, NVIDIA RTX 30 series supports AV1 decode only, while RTX 40 series supports both decode and encode), or the Vulkan driver does not expose it yet.

Full per-profile minimum/maximum resolutions and frame-rate limits are listed further down `chrome://gpu` under **Video Acceleration Information**.

## Queues & Zero-Copy

| Entry | Sublabel | Values | Backed By |
| :--- | :--- | :--- | :--- |
| **Video Decode Queue** | `QF <idx> · <N> queue(s)` | `Available`, `Unavailable` | `VK_QUEUE_VIDEO_DECODE_BIT_KHR` |
| **Video Encode Queue** | `QF <idx> · <N> queue(s)` | `Available`, `Unavailable` | `VK_QUEUE_VIDEO_ENCODE_BIT_KHR` |
| **Transfer Queue** | `QF <idx> · <N> queue(s)` | `Dedicated`, `Shared`, `Unavailable` | `VK_QUEUE_TRANSFER_BIT` |
| **Compute Queue** | `QF <idx> · <N> queue(s)` | `Dedicated`, `Shared`, `Unavailable` | `VK_QUEUE_COMPUTE_BIT` |
| **DMA-BUF Modifiers** | — | `Supported`, `Unavailable` | `VK_EXT_image_drm_format_modifier` |
| **NV12 Modifiers** | `<N> modifier(s)` | `Tiled`, `Linear`, `None` | Exportable 8-bit NV12 modifiers |
| **P010 Modifiers** | `<N> modifier(s)` | `Tiled`, `Linear`, `None` | Exportable 10-bit P010 modifiers |
| **External Sync FD** | — | `Supported`, `Unavailable` | `VK_KHR_external_fence_fd` |
| **YCbCr Sampler** | — | `Supported`, `Unavailable` | `featureSamplerYcbcrConversion` |
| **RGB->NV12 Shader** | — | `Ready`, `Available`, `CPU fallback` | Compute shader on encode path |
| **VRAM Memory Budget** | `<N> MiB` | `Available`, `Unavailable` | `VK_EXT_memory_budget` |

### Hardware queues

`Video Decode Queue` and `Video Encode Queue` show the Vulkan queue family (`QF`) index and queue count used by FFmpeg Vulkan hwaccel.

For copies and color conversion, `Transfer Queue` and `Compute Queue` distinguish between `Dedicated` (a queue family without graphics flags) and `Shared` (shared with graphics). A `Dedicated` transfer queue lets `VulkanVideoDecoder` copy decoded frames into exportable DMA-BUF images asynchronously without contending with graphics submissions.

### DMA-BUF and format modifiers

`DMA-BUF Modifiers` checks whether the driver supports `VK_EXT_image_drm_format_modifier`, which lets the video decoder, ANGLE/Skia/Dawn, and the Wayland compositor agree on GPU memory layouts without CPU copies.

`NV12 Modifiers` (8-bit SDR) and `P010 Modifiers` (10-bit HDR) show how many exportable DRM modifiers the driver reports for each format:

- **Tiled**: At least one non-linear GPU-tiled modifier is exportable. Vulcanium prefers tiled output for better memory bandwidth and texture cache locality.
- **Linear**: Only `DRM_FORMAT_MOD_LINEAR` (`0x0`) is exportable. Zero-copy still works, but buffers use a linear layout.
- **None**: No exportable modifiers were found for that format.

### Synchronization, sampling, and shaders

- **External Sync FD** (`VK_KHR_external_fence_fd`): Allows Vulkan fences to be exported as OS file descriptors and passed between FFmpeg Vulkan, ANGLE, and Skia/Dawn so buffer recycling is event-driven with no CPU polling stalls.
- **YCbCr Sampler** (`featureSamplerYcbcrConversion`): Lets Vulkan sample multi-planar `NV12` / `P010` DMA-BUF images directly in hardware without an extra RGB conversion pass.
- **RGB->NV12 Shader**: Compute shader used on the encode path to convert RGB frames to NV12 inside Vulkan. `Ready` means the shader is already compiled and initialized; `Available` means a compute queue is present and the shader will initialize on demand; `CPU fallback` means no compute queue was found and encoding falls back to CPU mapping.

### VRAM memory budget

`VRAM Memory Budget` shows total device-local VRAM and whether `VK_EXT_memory_budget` (`vkGetPhysicalDeviceMemoryProperties2`) is supported. `VulkanVideoDevice` uses this extension to track live VRAM headroom and estimate DPB + output pool requirements per stream (by codec, resolution, and bit depth), falling back to software decoding before GPU memory runs out.
