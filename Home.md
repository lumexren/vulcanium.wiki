# Vulcanium Wiki

**Vulcanium** is a Linux Chromium build focused on native **Wayland + Vulkan** rendering, **Skia Graphite**, native **WebGPU**, and hardware-accelerated **Vulkan Video** (`VK_KHR_video_decode_queue` / `VK_KHR_video_encode_queue`) with zero-copy DMA-BUF transport.

> [!NOTE]
> Maintenance & release cadence: all three browser variants are built locally on a single maintainer machine. Major Chromium version updates follow a monthly cadence and ship once matching **Ungoogled-Chromium** and **Helium** versions are available. Bug fixes are released on top of the current version as soon as they are resolved.

---

## Documentation Index

| Page | Description |
| :--- | :--- |
| **[`chrome://gpu` Guide](Chrome-GPU-Guide)** | Detailed reference for every status row, codec badge, Vulkan queue, and zero-copy capability shown on `chrome://gpu`. |
| **[Configuration & Flags](Configuration-and-Flags)** | Default runtime flags, user overrides (`vulcanium-flags.conf` / `helcanium-flags.conf`), Skia Graphite opt-in, VA-API neutralization, and environment variables. |
| **[Architecture & Patches](Architecture-and-Patches)** | How the Wayland/Vulkan rendering, `VulkanVideoDecoder`, `VulkanVideoEncodeAccelerator`, and VRAM budget systems work under the hood. |
| **[Troubleshooting & Hardware](Troubleshooting-and-Hardware)** | Verifying hardware acceleration (`chrome://media-internals`), vendor notes (NVIDIA, AMD `RADV`, Intel `ANV`), and common fixes. |
| **[Building from Source](Building-from-Source)** | Building via Arch Linux `makepkg` (native or `VULCANIUM_PORTABLE=1`) and standalone `gn` + `ninja`. |

---

## Browser Variants (Arch Linux / AUR)

Prebuilt portable `x86_64` binaries (`-bin`) and source packages are published on the AUR:

| Variant | Base | AUR Packages | Profile Directory | User Flags File |
| :--- | :--- | :--- | :--- | :--- |
| **Vulcanium** | Chromium | [`vulcanium`](https://aur.archlinux.org/packages/vulcanium) / [`vulcanium-bin`](https://aur.archlinux.org/packages/vulcanium-bin) | `~/.config/chromium` | `~/.config/vulcanium-flags.conf` |
| **Ungoogled Vulcanium** | ungoogled-chromium | [`ungoogled-vulcanium`](https://aur.archlinux.org/packages/ungoogled-vulcanium) / [`ungoogled-vulcanium-bin`](https://aur.archlinux.org/packages/ungoogled-vulcanium-bin) | `~/.config/chromium` | `~/.config/vulcanium-flags.conf` |
| **Helcanium** | Helium | [`helcanium`](https://aur.archlinux.org/packages/helcanium) / [`helcanium-bin`](https://aur.archlinux.org/packages/helcanium-bin) | `~/.config/net.imput.helium` | `~/.config/helcanium-flags.conf` |

```bash
paru -S vulcanium-bin   # or ungoogled-vulcanium-bin / helcanium-bin
```

`vulcanium` and `ungoogled-vulcanium` share `~/.config/chromium` and conflict with `chromium`, `ungoogled-chromium`, and each other. `helcanium` uses `~/.config/net.imput.helium`, conflicts with `helium-browser`, and can be installed alongside `vulcanium` or `ungoogled-vulcanium`.
