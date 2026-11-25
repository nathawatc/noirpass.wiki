Minimal, on-demand GPG-backed freedesktop Secret Service for Linux.

Applications talk to Noirpass over the standard Secret Service D-Bus API (`org.freedesktop.secrets`).
Persistent secrets are OpenPGP-encrypted on disk and decrypted through `gpg-agent`; labels and
search attributes stay plaintext. Temporary secrets in the `session` collection live in zeroizing
memory until deleted or daemon exit.

Noirpass provides a maintenance CLI only—no password-manager UI, secret editing, recipient migration,
or sync.

## Requirements

- Linux 5.6+ with mounted `/proc`
- User D-Bus session
- GnuPG, an encryption-capable OpenPGP key, and working `gpg-agent` / pinentry
- No other active `org.freedesktop.secrets` provider (disable GNOME Keyring / KWallet Secret Service
  first)

## Quick Start

1. Install Noirpass — see [Installation](Installation) (or [NixOS Flake](NixOS-Flake) for NixOS).
2. Initialize with your primary OpenPGP key's public certificate:

   ```sh
   gpg --list-secret-keys --keyid-format long
   gpg --armor --export <FINGERPRINT> | noirpass init --recipient -
   noirpass status
   ```

3. Use any Secret Service client (D-Bus starts Noirpass on demand; do not enable `noirpass.service`).

## Reference & Guides

- **CLI reference:** `man noirpass`
  ([`man/noirpass.1`](https://github.com/nathawatc/noirpass/blob/main/man/noirpass.1))
- **Config reference:** `man noirpass.toml`
  ([`man/noirpass.toml.5`](https://github.com/nathawatc/noirpass/blob/main/man/noirpass.toml.5))
- [Installation](Installation) — Nix, Arch Linux (AUR), and source builds
- [Configuration](Configuration) — Custom store systemd rules, `session` limits, and maintenance workflow
- [NixOS Flake](NixOS-Flake) — Declarative flake setup, overrides, and updates
- [Troubleshooting](Troubleshooting) — Common startup, keyring conflict, and busy-store fixes
