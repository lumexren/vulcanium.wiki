# Configuration & Flags

Vulcanium ships with preconfigured Wayland and Vulkan flags and a smart launcher wrapper that merges system defaults, user overrides, and command-line arguments.

---

## 1. Flag Loading & Precedence

When you launch `vulcanium` (or `helcanium`), flags are read in the following order:

1. **System defaults:** `/etc/vulcanium/default-flags.conf` (from `config/vulcanium-flags.conf` in the repo)
2. **User config:** `${XDG_CONFIG_HOME:-$HOME/.config}/vulcanium-flags.conf` (or `helcanium-flags.conf` for Helcanium)
3. **Command-line arguments:** Any flags passed directly to the executable

### Smart Feature Merging
Unlike stock Chromium (where passing `--enable-features=...` a second time overwrites earlier `--enable-features` flags), the Vulcanium launcher **merges** all `--enable-features=` and `--disable-features=` tokens across all three sources into unified lists.

### Automatic VA-API Neutralization
To prevent Chromium's legacy VA-API paths from conflicting with `VulkanVideoDecoder` and `VulkanVideoEncodeAccelerator`, the launcher automatically appends the following to `--disable-features`:

```text
VaapiVideoDecoder,VaapiVideoEncoder,VaapiVideoDecodeLinuxGL,VaapiOnNvidiaGPUs,AcceleratedVideoDecodeLinuxGL
```

---

## 2. Default Flags Explained

The default `config/vulcanium-flags.conf` contains:

| Flag | Purpose |
| :--- | :--- |
| `--ozone-platform-hint=auto` | Automatically selects Wayland when `WAYLAND_DISPLAY` is set, or X11 otherwise. |
| `--use-gl=angle` | Routes Chromium's GL interface through ANGLE. |
| `--use-angle=vulkan` | Selects ANGLE's Vulkan backend so GL/WebGL shares the Vulkan GPU pipeline. |
| `--enable-features=Vulkan,DefaultANGLEVulkan,VulkanFromANGLE,VulkanVideoDecode,VulkanVideoEncode` | Enables Vulkan compositing, ANGLE Vulkan, shared Vulkan instance from ANGLE, and Vulcanium's Vulkan Video decode/encode pipelines. |
| `--ignore-gpu-blocklist` | Ensures Vulkan and hardware acceleration remain enabled on Linux drivers that Chromium's stock blocklist would otherwise disable. |
| `--enable-gpu-rasterization` | Enables GPU-accelerated page rasterization. |
| `--enable-zero-copy` | Enables zero-copy rasterizer/video buffer uploads. |
| `--enable-gpu-memory-buffer-video-frames` | Keeps decoded video frames in GPU memory buffers (`GMB` / DMA-BUF) instead of copying through CPU RAM. |
| `--enable-native-gpu-memory-buffers` | Enables native Linux DRM/GBM GPU memory buffers for zero-copy compositing. |

---

## 3. Optional Features & Overrides

### Enabling Experimental Skia Graphite
Skia Graphite (backed by Dawn Vulkan) is **opt-in** in Vulcanium. To test it, add the feature to `~/.config/vulcanium-flags.conf`:

```ini
--enable-features=SkiaGraphite
```

Because the launcher merges `--enable-features`, you do **not** need to repeat the default features. You can also toggle `chrome://flags#skia-graphite`.

### Wayland Explicit Sync (`wp_linux_drm_syncobj_manager_v1`)
Vulcanium disables `wp_linux_drm_syncobj_manager_v1` by default **only** when running on **NVIDIA + Vulkan** to avoid synchronization/flicker issues on certain Wayland compositors; AMD (`RADV`) and Intel (`ANV`) keep explicit sync enabled by default.

You can override this behavior from the command line or your flags file:
- Force enable: `--enable-wayland-drm-syncobj`
- Force disable: `--disable-wayland-drm-syncobj`

---

## 4. Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `VULCANIUM_MAX_DECODERS` | `32` | Safety ceiling on the maximum number of concurrent hardware `VulkanVideoDecoder` instances before new streams fall back to software decoding. |
| `VULCANIUM_PORTABLE` | unset (`0`) | Build-time option (`arch/PKGBUILD`): set `VULCANIUM_PORTABLE=1` to strip `-march=native` and compile portable `x86-64` (`-mtune=generic`) binaries. |
