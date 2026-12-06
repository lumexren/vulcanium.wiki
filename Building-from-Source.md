## Arch Linux (`makepkg`)

```bash
git clone https://github.com/lumexren/vulcanium.git
cd vulcanium/arch
makepkg -si
```

`arch/PKGBUILD` compiles with `-march=native` by default. To build portable `x86-64` binaries (`-march=x86-64 -mtune=generic`):

```bash
VULCANIUM_PORTABLE=1 makepkg -si
```

## Standalone (`gn` + `ninja`)

The helper scripts under [`scripts/`](https://github.com/lumexren/vulcanium/tree/master/scripts) fetch the Chromium source, apply `patches/series`, and run `gn` + `ninja` using `config/args.gn`:

```bash
./scripts/fetch-source.sh
./scripts/apply-patches.sh
./scripts/build.sh
```

To verify patch series integrity, the installed binary, and host Vulkan Video extensions after building:

```bash
./scripts/smoke-test.sh
```

## Build options (`config/args.gn`)

- **Media & DRM:** `ffmpeg_branding = "Chrome"`, `proprietary_codecs = true`, `enable_widevine = true`
- **Graphics & Wayland:** `enable_vulkan = true`, `use_dawn = true`, `ozone_platform_wayland = true`, `ozone_platform_x11 = true`
- **Audio & Screen Sharing:** `rtc_use_pipewire = true`, `link_pulseaudio = true`
- **Desktop Integration:** `use_qt6 = true`, `use_qt5 = false`, `use_system_libffi = true`

## Profile coexistence

- `vulcanium` and `ungoogled-vulcanium` use `~/.config/chromium` and conflict with `chromium`, `ungoogled-chromium`, and each other.
- `helcanium` uses `~/.config/net.imput.helium`, conflicts with `helium-browser`, and can be installed alongside `vulcanium` or `ungoogled-vulcanium`.
