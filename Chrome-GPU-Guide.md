# `chrome://gpu` Guide

Vulcanium replaces the default single-column **Graphics Feature Status** list on `chrome://gpu` with a unified two-column dashboard:

- **Left column (`GRAPHICS FEATURES`):** Chromium's standard graphics feature status entries, with the active **Vulkan API version** (for example `1.4.357`) shown inline beside `Vulkan`.
- **Right column (`VULKAN VIDEO CODECS` & `QUEUES & ZERO-COPY`):** Live hardware capabilities probed from `VulkanVideoDevice`, `VkPhysicalDevice`, and `VideoAccelerationInformation`.

---

## 1. Graphics Features (Left Column)

Key entries to check for a healthy Vulcanium session:

| Feature | Expected Value | What It Means |
| :--- | :--- | :--- |
| **Vulkan** (`1.x.y`) | `Enabled` | Vulkan compositor/rasterization backend is active. The muted label shows the physical device's Vulkan API version. |
| **Video Decode** | `Hardware accelerated` | `VulkanVideoDecoder` (or GPU video decode) is enabled for media playback. |
| **Video Encode** | `Hardware accelerated` | `VulkanVideoEncodeAccelerator` is enabled for WebRTC / MediaRecorder / WebCodecs encoding. |
| **WebGPU** | `Hardware accelerated` | Native Linux WebGPU over Dawn Vulkan is active. |
| **Skia Graphite** | `Disabled` (default) or `Enabled` | Defaults to `Disabled` (GaneshVulkan is used). Shows `Enabled` if you opt into `SkiaGraphite` via flags. |
| **Canvas / Compositing / Rasterization** | `Hardware accelerated` | GPU-accelerated 2D canvas, page compositing, and out-of-process rasterization are active. |

---

## 2. Vulkan Video Codecs (Right Column, Top)

Displays hardware decode and encode support across the four major codecs using compact status badges:

- **`Available` (green):** The GPU exposes the required Vulkan Video queue (`VK_KHR_video_decode_queue` or `VK_KHR_video_encode_queue`) and codec extension, and runtime capability probing succeeded.
  - **Hover tooltip:** Hovering over any `Available` badge displays the maximum probed resolution and bit depth (for example `4096 x 4096 · 8-bit` or `8192 x 8192 · 10-bit`).
- **`Unavailable` (muted gray):** Either the GPU hardware lacks a fixed-function block for that direction/codec (for example, NVIDIA RTX 30 series supports **AV1 Decode** but not **AV1 Encode**, whereas RTX 40 series supports both), or the Vulkan driver does not expose that extension yet.

Full per-profile minimum/maximum resolutions and frame-rate limits remain available further down the page under **Video Acceleration Information**.

---

## 3. Queues & Zero-Copy (Right Column, Bottom)

Every row in this section reflects a specific hardware capability or zero-copy transport path inside the GPU process.

### `Video Decode Queue`
- **Sublabel:** `QF <index> · <N> queue(s)` — the Vulkan Queue Family index and hardware queue count supporting `VK_QUEUE_VIDEO_DECODE_BIT_KHR` (`0x20`).
- **Status:** `Available` (green) or `Unavailable` (red).
- **Why it matters:** Without a Vulkan video decode queue, playback falls back to software decoding on the CPU.

### `Video Encode Queue`
- **Sublabel:** `QF <index> · <N> queue(s)` — the Vulkan Queue Family index supporting `VK_QUEUE_VIDEO_ENCODE_BIT_KHR` (`0x40`).
- **Status:** `Available` (green) or `Unavailable` (gray).
- **Why it matters:** Required for hardware-accelerated video encoding (WebRTC screen share/camera, MediaRecorder, WebCodecs) via `VulkanVideoEncodeAccelerator`.

### `Transfer Queue`
- **Sublabel:** `QF <index> · <N> queue(s)` — the queue family used for DMA/copy operations (`VK_QUEUE_TRANSFER_BIT`, `0x4`).
- **Status:**
  - `Dedicated` (green): A transfer-only queue family (no graphics or compute flags) is available. Vulcanium prefers this for copying decoded Vulkan Video frames into exportable DMA-BUF images without blocking the main graphics/compute queues.
  - `Shared` (yellow): No transfer-only family exists; transfers share a graphics/compute queue family.
  - `Unavailable` (red): No transfer-capable queue was found.

### `Compute Queue`
- **Sublabel:** `QF <index> · <N> queue(s)` — the queue family supporting `VK_QUEUE_COMPUTE_BIT` (`0x2`).
- **Status:**
  - `Dedicated` (green): A compute-only queue family (without graphics bit) is available.
  - `Shared` (yellow): Compute shares a queue family with graphics.
  - `Unavailable` (gray): No compute queue found.
- **Why it matters:** Used by GPU compute shaders such as `RGB->NV12 Shader` on the encode path.

### `DMA-BUF Modifiers`
- **Status:** `Supported` (green) or `Unavailable` (red).
- **What it checks:** Presence of `VK_EXT_image_drm_format_modifier`.
- **Why it matters:** DRM format modifiers let the video decoder, ANGLE/Skia/Dawn, and the Wayland compositor negotiate exact memory tiling layouts without CPU copies.

### `NV12 Modifiers` & `P010 Modifiers`
- **Formats:**
  - **NV12:** 8-bit 4:2:0 semi-planar YUV (standard SDR video).
  - **P010:** 10-bit 4:2:0 semi-planar YUV (HDR / 10-bit HEVC, VP9 Profile 2, AV1 Main 10).
- **Sublabel:** `<N> modifier(s)` — number of exportable DRM format modifiers reported by the driver for that format.
- **Status:**
  - `Tiled` (green): Non-linear GPU-tiled DRM modifiers are supported and preferred (`vkCmdCopyImage` outputs tiled DMA-BUFs directly, maximizing GPU texture cache locality and bandwidth efficiency).
  - `Linear` (yellow): Only `DRM_FORMAT_MOD_LINEAR` (`0x0`) is exportable; zero-copy still works, but memory access is linear rather than GPU-tiled.
  - `None` (red for NV12, yellow for P010): No exportable modifiers were found for that format.

### `External Sync FD`
- **Status:** `Supported` (green) or `Unavailable` (yellow).
- **What it checks:** Presence of `VK_KHR_external_fence_fd`.
- **Why it matters:** Enables passing OS file descriptors for Vulkan fences across API boundaries (for example between FFmpeg Vulkan decode/encode, ANGLE, and Skia/Dawn) so GPU synchronization is completely event-driven without CPU stalls.

### `YCbCr Sampler`
- **Status:** `Supported` (green) or `Unavailable` (red).
- **What it checks:** `featureSamplerYcbcrConversion` on the Vulkan physical device.
- **Why it matters:** Allows Vulkan shaders to sample multi-planar YUV (`NV12` / `P010`) DMA-BUF images directly in hardware without extra intermediate color-conversion passes.

### `RGB->NV12 Shader`
- **Status:**
  - `Ready` (green): The GPU compute shader for converting RGB/RGBA frames to NV12 inside Vulkan for hardware encoding has compiled and initialized successfully.
  - `Available` (green): A compute queue is present and the shader can be initialized on demand when encoding starts.
  - `CPU fallback` (yellow): No compute queue is available; RGB-to-NV12 conversion falls back to CPU memory mapping (`ConvertToMemoryMappedFrame`).

### `VRAM Memory Budget`
- **Sublabel:** `<N> MiB` — total device-local VRAM reported by `VulkanVideoDevice` (for example `12288 MiB` on an RTX 3060 12 GB).
- **Status:** `Available` (green) or `Unavailable` (yellow).
- **What it checks:** Presence of `VK_EXT_memory_budget` (`vkGetPhysicalDeviceMemoryProperties2`).
- **Why it matters:** Vulcanium uses live VRAM budget queries to admit concurrent hardware decode sessions safely (estimating DPB + output pool VRAM per codec/resolution/bit depth) and fall back cleanly to software decoding before exhausting GPU memory.
