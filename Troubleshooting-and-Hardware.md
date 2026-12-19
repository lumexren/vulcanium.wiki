## Verifying hardware decode

1. Open `chrome://gpu` and check that `Vulkan` is `Enabled`, `Video Decode` / `Video Encode` show `Hardware accelerated`, and the codecs you need are `Available` under **Vulkan Video Codecs**.
2. Start playing a video, open `chrome://media-internals` in another tab, and select the active player.
3. Check **`kVideoDecoderName`**:
   - `VulkanVideoDecoder` means hardware Vulkan Video decoding is active.
   - `FFmpegVideoDecoder`, `Dav1dVideoDecoder`, or `VpxVideoDecoder` means software decoding was used.
4. For 10-bit HDR (`P010`) playback, test a 10-bit HDR video on a Wayland compositor supporting `wp-color-management-v1` (such as KDE Plasma 6 / KWin or Hyprland) and confirm `VulkanVideoDecoder` in `chrome://media-internals`.

From a terminal, you can also run `./scripts/smoke-test.sh` (verifies `patches/series`, the installed binary, and required Vulkan Video / DMA-BUF extensions via `vulkaninfo`) or launch with verbose decoder/encoder logging:

```bash
vulcanium --enable-logging=stderr --vmodule='vulkan_video*=1' chrome://gpu
```

## Driver notes

- **NVIDIA (proprietary):** Primary tested target. Recent drivers expose `VK_KHR_video_decode_queue`, `VK_KHR_video_encode_queue`, `VK_EXT_image_drm_format_modifier`, and `VK_EXT_memory_budget`. RTX 30 series supports AV1 decode only; RTX 40 series supports both AV1 decode and encode.
- **AMD (`RADV` / Mesa):** Supported where Mesa RADV exposes Vulkan Video extensions for your GPU generation. Wayland explicit sync (`wp_linux_drm_syncobj_manager_v1`) remains enabled by default.
- **Intel (`ANV` / Mesa):** Supported where Mesa ANV exposes Vulkan Video extensions for your GPU generation. Wayland explicit sync remains enabled by default.

## Common issues

**Playback falls back to software decoding**
- Check whether the codec is `Available` in **Vulkan Video Codecs** and check the resolution limits under **Video Acceleration Information** (H.264 is commonly capped at `4096x4096`).
- If many video tabs are open, `VulkanVideoDevice` may fall back to software decoding to stay within `VRAM Memory Budget` or `VULCANIUM_MAX_DECODERS` (default `32`).

**`NV12 Modifiers` or `P010 Modifiers` shows `Linear`**
- Zero-copy still works, but the driver did not report any exportable non-linear tiled DRM modifier for that format. Updating Mesa, the NVIDIA driver, or the kernel may expose tiled modifiers.

**Session runs on X11 instead of Wayland**
- `--ozone-platform-hint=auto` selects Wayland when `WAYLAND_DISPLAY` is set and falls back to X11 otherwise. Vulcanium targets Wayland.

**Glitches after enabling `SkiaGraphite`**
- Linux Wayland Skia Graphite is experimental and opt-in. Remove `--enable-features=SkiaGraphite` from `~/.config/vulcanium-flags.conf` (or reset `chrome://flags#skia-graphite`) to return to GaneshVulkan.

## Hardware reports

Check aggregated results from other Linux setups on the [Hardware Compatibility](https://vulcanium.lumexren.workers.dev) dashboard. If you test Vulcanium on AMD (`RADV`), Intel (`ANV`), or another NVIDIA setup, you can share your `chrome://gpu` output using the [Hardware Report](https://github.com/lumexren/vulcanium/issues/new?template=hardware_report.yml) form.
