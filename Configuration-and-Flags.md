## Flag loading order

The launcher wrapper reads flags in this order:

1. `/etc/vulcanium/default-flags.conf` (installed from `config/vulcanium-flags.conf`)
2. `${XDG_CONFIG_HOME:-$HOME/.config}/vulcanium-flags.conf` (or `helcanium-flags.conf` for Helcanium)
3. Command-line arguments passed to the binary

Unlike stock Chromium, where a second `--enable-features=` overwrites the first, the Vulcanium launcher merges all `--enable-features=` and `--disable-features=` values across all three sources.

To keep Chromium's VA-API paths from interfering with `VulkanVideoDecoder` and `VulkanVideoEncodeAccelerator`, the launcher also appends the following to `--disable-features`:

```text
VaapiVideoDecoder,VaapiVideoEncoder,VaapiVideoDecodeLinuxGL,VaapiOnNvidiaGPUs,AcceleratedVideoDecodeLinuxGL
```

## Default flags

| Flag | Purpose |
| :--- | :--- |
| `--ozone-platform-hint=auto` | Uses Wayland when `WAYLAND_DISPLAY` is set, otherwise X11. |
| `--use-gl=angle` | Routes GL/WebGL through ANGLE. |
| `--use-angle=vulkan` | Selects ANGLE's Vulkan backend. |
| `--enable-features=Vulkan,DefaultANGLEVulkan,VulkanFromANGLE,VulkanVideoDecode,VulkanVideoEncode` | Enables Vulkan compositing, shared ANGLE Vulkan instance, and Vulkan Video decode/encode. |
| `--ignore-gpu-blocklist` | Keeps Vulkan enabled on Linux drivers that Chromium's blocklist would otherwise disable. |
| `--enable-gpu-rasterization` | Enables GPU rasterization. |
| `--enable-zero-copy` | Enables zero-copy buffer uploads. |
| `--enable-gpu-memory-buffer-video-frames` | Keeps decoded video frames in GPU memory buffers / DMA-BUFs. |
| `--enable-native-gpu-memory-buffers` | Enables native Linux DRM/GBM GPU memory buffers. |

## Optional overrides

### Skia Graphite (experimental)

Skia Graphite over Dawn Vulkan is opt-in. Add the following line to `~/.config/vulcanium-flags.conf` (existing default features are preserved automatically):

```ini
--enable-features=SkiaGraphite
```

You can also toggle `chrome://flags#skia-graphite`.

### Wayland explicit sync

Vulcanium disables `wp_linux_drm_syncobj_manager_v1` by default only on **NVIDIA + Vulkan**; AMD (`RADV`) and Intel (`ANV`) keep explicit sync enabled. To override this behavior:

- Force enable: `--enable-wayland-drm-syncobj`
- Force disable: `--disable-wayland-drm-syncobj`

### Wayland overlay delegation & WebGPU

- `--enable-features=WaylandOverlayDelegation` can be added to test Wayland subsurface / direct scanout delegation.
- `--enable-unsafe-webgpu` is not needed because Linux WebGPU is enabled by default (`vulkan/0008`). If present in an existing config, its startup warning banner is hidden automatically.

## Diagnostic logging

To inspect `VulkanVideoDevice`, `VulkanVideoDecoder`, and `VulkanVideoEncodeAccelerator` logs from the terminal:

```bash
vulcanium --enable-logging=stderr --vmodule='vulkan_video*=1' chrome://gpu
```

## Environment variables

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `VULCANIUM_MAX_DECODERS` | `32` | Maximum concurrent hardware `VulkanVideoDecoder` instances before new streams fall back to software decoding. |
| `VULCANIUM_PORTABLE` | unset (`0`) | Build-time flag for `arch/PKGBUILD`. Set `VULCANIUM_PORTABLE=1` to strip `-march=native` and build portable `x86-64` (`-mtune=generic`) binaries. |
