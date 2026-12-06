# Building from Source

Vulcanium can be built either as an Arch Linux package (`makepkg`) or standalone via `gn` + `ninja`.

---

## 1. Arch Linux (`makepkg`)

Clone the repository and build from [`arch/`](https://github.com/lumexren/vulcanium/tree/master/arch):

```bash
git clone https://github.com/lumexren/vulcanium.git
cd vulcanium/arch
makepkg -si
```

### Portable `x86_64` Build
By default, `arch/PKGBUILD` compiles with `-march=native` for the local CPU. To build portable binaries (`-march=x86-64 -mtune=generic`) suitable for redistribution:

```bash
VULCANIUM_PORTABLE=1 makepkg -si
```

---

## 2. Standalone (`gn` + `ninja`)

Use the helper scripts under [`scripts/`](https://github.com/lumexren/vulcanium/tree/master/scripts):

```bash
./scripts/fetch-source.sh
./scripts/apply-patches.sh
./scripts/build.sh
```

`config/args.gn` holds the default GN build arguments.

---

## 3. Variant Coexistence & Profiles

| Variant | Profile Path | Conflicts With |
| :--- | :--- | :--- |
| `vulcanium` | `~/.config/chromium` | `chromium`, `ungoogled-chromium`, `ungoogled-vulcanium` |
| `ungoogled-vulcanium` | `~/.config/chromium` | `chromium`, `ungoogled-chromium`, `vulcanium` |
| `helcanium` | `~/.config/net.imput.helium` | `helium-browser` (can coexist with `vulcanium` / `ungoogled-vulcanium`) |
