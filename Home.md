# Vulcanium Wiki

Vulcanium is a Linux Chromium build with native Wayland Vulkan rendering, native WebGPU, and hardware-accelerated Vulkan Video decoding and encoding over DMA-BUF.

## Pages

- **[`chrome://gpu` Guide](Chrome-GPU-Guide)** — What each codec badge, Vulkan queue, and zero-copy row on `chrome://gpu` means.
- **[Configuration & Flags](Configuration-and-Flags)** — Default flags, `~/.config/vulcanium-flags.conf`, VA-API stripping, Skia Graphite opt-in, and environment variables.
- **[Architecture & Patches](Architecture-and-Patches)** — How the decode, encode, and Wayland DMA-BUF pipelines work and how the patch series is organized.
- **[Troubleshooting & Hardware](Troubleshooting-and-Hardware)** — Verifying `VulkanVideoDecoder` in `chrome://media-internals`, driver notes (NVIDIA, RADV, ANV), and common issues.
- **[Building from Source](Building-from-Source)** — Building with Arch `makepkg` or standalone `gn` + `ninja`.

## Variants (Arch Linux / AUR)

| Variant | Base | AUR | Profile | Flags File |
| :--- | :--- | :--- | :--- | :--- |
| Vulcanium | Chromium | [`vulcanium`](https://aur.archlinux.org/packages/vulcanium) / [`vulcanium-bin`](https://aur.archlinux.org/packages/vulcanium-bin) | `~/.config/chromium` | `~/.config/vulcanium-flags.conf` |
| Ungoogled Vulcanium | ungoogled-chromium | [`ungoogled-vulcanium`](https://aur.archlinux.org/packages/ungoogled-vulcanium) / [`ungoogled-vulcanium-bin`](https://aur.archlinux.org/packages/ungoogled-vulcanium-bin) | `~/.config/chromium` | `~/.config/vulcanium-flags.conf` |
| Helcanium | Helium | [`helcanium`](https://aur.archlinux.org/packages/helcanium) / [`helcanium-bin`](https://aur.archlinux.org/packages/helcanium-bin) | `~/.config/net.imput.helium` | `~/.config/helcanium-flags.conf` |

`vulcanium` and `ungoogled-vulcanium` share `~/.config/chromium` and conflict with `chromium`, `ungoogled-chromium`, and each other. `helcanium` uses `~/.config/net.imput.helium`, conflicts with `helium-browser`, and can be installed alongside `vulcanium` or `ungoogled-vulcanium`.

Major Chromium updates are released on a monthly cadence once matching Ungoogled-Chromium and Helium releases are available; bug fixes are shipped on top of the current version as soon as they are ready.
