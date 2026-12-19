Vulcanium is a Linux Chromium build with native Wayland Vulkan rendering, native Linux WebGPU (enabled by default), and hardware-accelerated Vulkan Video decoding and encoding (including 10-bit `P010` HDR) over DMA-BUF. Builds ship with proprietary codecs, Widevine DRM, and PipeWire screen-sharing support enabled.

## Pages

- **[`chrome://gpu` Guide](Chrome-GPU-Guide)** — What each codec badge, Vulkan queue, and zero-copy row on `chrome://gpu` means.
- **[Configuration & Flags](Configuration-and-Flags)** — Default flags, `~/.config/vulcanium-flags.conf`, VA-API stripping, Skia Graphite opt-in, and environment variables.
- **[Architecture & Patches](Architecture-and-Patches)** — How the decode, encode, and Wayland DMA-BUF pipelines work and how the patch series is organized.
- **[Troubleshooting & Hardware](Troubleshooting-and-Hardware)** — Verifying `VulkanVideoDecoder` in `chrome://media-internals`, driver notes (NVIDIA, RADV, ANV), and common issues.
- **[Building from Source](Building-from-Source)** — Building with Arch `makepkg` or standalone `gn` + `ninja`.
- **[Hardware Compatibility](https://vulcanium.lumexren.workers.dev)** — Live anonymous GPU, driver, Wayland, and Vulkan Video compatibility dashboard.

## Variants (Arch Linux / AUR)

| Variant | Base | AUR Packages |
| :--- | :--- | :--- |
| **Vulcanium** | Chromium | [vulcanium](https://aur.archlinux.org/packages/vulcanium), [vulcanium-bin](https://aur.archlinux.org/packages/vulcanium-bin) |
| **Ungoogled Vulcanium** | ungoogled-chromium | [ungoogled-vulcanium](https://aur.archlinux.org/packages/ungoogled-vulcanium), [ungoogled-vulcanium-bin](https://aur.archlinux.org/packages/ungoogled-vulcanium-bin) |
| **Helcanium** | Helium | [helcanium](https://aur.archlinux.org/packages/helcanium), [helcanium-bin](https://aur.archlinux.org/packages/helcanium-bin) |

- `vulcanium` and `ungoogled-vulcanium` share `~/.config/chromium` and `~/.config/vulcanium-flags.conf`, and conflict with `chromium`, `ungoogled-chromium`, and each other.
- `helcanium` uses `~/.config/net.imput.helium` and `~/.config/helcanium-flags.conf`, conflicts with `helium-browser`, and can be installed alongside `vulcanium` or `ungoogled-vulcanium`.

Major Chromium updates are released on a monthly cadence once matching Ungoogled-Chromium and Helium releases are available; bug fixes are shipped on top of the current version as soon as they are ready.
