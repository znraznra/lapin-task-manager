# Lapin Task Manager

The Task Manager for [Lapin UX](https://github.com/znraznra/lapin-ux): processes, performance, startup apps and details.

It is a separate project. Lapin UX installs it as a package when you install the desktop, and it opens with Ctrl+Shift+Esc from inside a Lapin session.

## Build

You need a Rust toolchain (1.93 or newer) and the system libraries listed in `packaging/arch/PKGBUILD`.

```bash
cargo build --release
```

On Arch, build and install the package instead:

```bash
cd packaging/arch
makepkg -si
```

## Dependency on Lapin UX

`Cargo.toml` pins `lapin-ux-core` and `lapin-ux-ui` to one commit of [Lapin UX](https://github.com/znraznra/lapin-ux), and `libcosmic` to the same revision that commit uses. Both pins must move together. The PKGBUILD reads the Lapin UX patches for the COSMIC libraries from that same commit.

## License

GPL-3.0-only. See [LICENSE](LICENSE).

Not affiliated with or endorsed by Microsoft. No Microsoft logos, artwork or proprietary fonts are used.
