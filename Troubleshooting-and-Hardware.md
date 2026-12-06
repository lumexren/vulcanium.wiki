# Troubleshooting & Hardware Compatibility

---

## 1. Verifying Hardware Acceleration

### Step 1: Check `chrome://gpu`
Open `chrome://gpu` and verify:
- **Left column:** `Vulkan` is `Enabled`, `Video Decode` and `Video Encode` are `Hardware accelerated`, and `WebGPU` is `Hardware accelerated`.
- **Right column:** Your expected codecs show `Available` under `DECODE` / `ENCODE`, and `DMA-BUF Modifiers`, `External Sync FD`, and `YCbCr Sampler` show `Supported`.

### Step 2: Check `chrome://media-internals`
1. Open a video (for example on YouTube or a local MP4/WebM file) in one tab.
2. Open `chrome://media-internals` in another tab and select the active player.
3. Look for **`kVideoDecoderName`**:
   - **`VulkanVideoDecoder`** → Hardware Vulkan Video decoding is active.
   - **`FFmpegVideoDecoder` / `Dav1dVideoDecoder` / `VpxVideoDecoder`** → Software decoding was used (check codec support, VRAM availability, or `VULCANIUM_MAX_DECODERS`).

---

## 2. Vendor Notes

| GPU Vendor / Driver | Status & Notes |
| :--- | :--- |
| **NVIDIA (Proprietary)** | Primary tested target. `VK_KHR_video_decode_queue` / `VK_KHR_video_encode_queue`, `VK_EXT_image_drm_format_modifier`, and `VK_EXT_memory_budget` are supported on recent drivers. Note: RTX 30 series supports AV1 decode only; RTX 40 series supports both AV1 decode and encode. |
| **AMD (`RADV` / Mesa)** | Supported via Mesa RADV Vulkan Video extensions (depending on GPU generation and Mesa version). Explicit Wayland sync (`wp_linux_drm_syncobj_manager_v1`) remains enabled by default. |
| **Intel (`ANV` / Mesa)** | Supported via Mesa ANV Vulkan Video extensions (depending on GPU generation and Mesa version). Explicit Wayland sync remains enabled by default. |

---

## 3. Common Issues

### Video falls back to software decoding
- Check whether the codec/profile is listed as `Available` under **Vulkan Video Codecs** on `chrome://gpu`.
- Check **Video Acceleration Information** for max resolution limits (for example, H.264 is commonly capped at `4096x4096`).
- If many video tabs are open simultaneously, `VulkanVideoDevice` may decline new hardware sessions to protect VRAM (`VRAM Memory Budget`) or after reaching `VULCANIUM_MAX_DECODERS` (default `32`).

### `NV12 Modifiers` or `P010 Modifiers` shows `Linear` instead of `Tiled`
- Zero-copy still functions, but the Vulkan driver did not advertise any exportable non-linear tiled DRM modifier for that format. Updating your GPU driver / Mesa / Linux kernel may expose tiled modifiers.

### Running under X11 instead of Wayland
- `--ozone-platform-hint=auto` uses Wayland when `WAYLAND_DISPLAY` is present and falls back to X11 otherwise. Vulcanium's primary target is **Wayland**.

### Issues after enabling `SkiaGraphite`
- `SkiaGraphite` on Linux Wayland is **experimental** and opt-in. If you encounter visual glitches or crashes after enabling it, remove `--enable-features=SkiaGraphite` from `~/.config/vulcanium-flags.conf` (or reset `chrome://flags#skia-graphite`).

### Reporting Hardware Results
If you test Vulcanium on AMD (`RADV`), Intel (`ANV`), or a different NVIDIA setup, please share your `chrome://gpu` details using the [Hardware Compatibility Report](https://github.com/lumexren/vulcanium/issues/new?template=hardware_report.yml) template.
