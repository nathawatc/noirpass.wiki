Session D-Bus starts Noirpass on demand. Do not enable `noirpass.service`.

## Nix

Supports `x86_64-linux` and `aarch64-linux`.

```sh
nix profile install github:nathawatc/noirpass#noirpass
systemctl --user daemon-reload
```

For declarative NixOS flake setup and overrides, see [NixOS Flake](NixOS-Flake).

## Arch Linux (AUR)

```sh
paru -S noirpass
```

## Build from Source

Requires Rust 1.95+, GnuPG, OpenSSL, Clang, Cap'n Proto, and `pkg-config`.

```sh
cargo build --locked --release
```

Install the binary, man pages, and D-Bus / systemd activation files:

```sh
sudo install -Dm755 target/release/noirpass /usr/bin/noirpass
sudo install -Dm644 man/noirpass.1 /usr/local/share/man/man1/noirpass.1
sudo install -Dm644 man/noirpass.toml.5 /usr/local/share/man/man5/noirpass.toml.5
install -Dm644 systemd/noirpass.service \
  "$HOME/.config/systemd/user/noirpass.service"
install -Dm644 systemd/org.freedesktop.secrets.service \
  "$HOME/.local/share/dbus-1/services/org.freedesktop.secrets.service"
systemctl --user daemon-reload
```

If you install `noirpass` outside `/usr/bin/noirpass`, replace `/usr/bin/noirpass` in both copied
activation files with the absolute path.

Next: initialize your recipient on [Home](Home#quick-start).
