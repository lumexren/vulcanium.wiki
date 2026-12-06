# Building from Source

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

## Profile coexistence

- `vulcanium` and `ungoogled-vulcanium` use `~/.config/chromium` and conflict with `chromium`, `ungoogled-chromium`, and each other.
- `helcanium` uses `~/.config/net.imput.helium`, conflicts with `helium-browser`, and can be installed alongside `vulcanium` or `ungoogled-vulcanium`.
