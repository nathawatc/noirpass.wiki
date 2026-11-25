Authoritative reference for CLI flags, subcommands, environment variables, store paths, and
`config.toml` settings (`idle_exit` and managed fields) is installed with Noirpass:

- `man noirpass` ([`man/noirpass.1`](https://github.com/nathawatc/noirpass/blob/main/man/noirpass.1))
- `man noirpass.toml` ([`man/noirpass.toml.5`](https://github.com/nathawatc/noirpass/blob/main/man/noirpass.toml.5))

This page covers operational notes not repeated in the man pages.

## Custom Store Paths with `systemd`

Use the same store path (`--store-dir` or `NOIRPASS_STORE`) for both the daemon and CLI maintenance
commands. The default hardened `noirpass.service` permits writes only under `%h/.local/share`; a
store outside that directory requires a systemd override adding the store's parent directory to
`ReadWritePaths=`. See [NixOS Flake](NixOS-Flake#custom-store-or-idle-timeout) for an override
example.

## Temporary `session` Collection

Temporary secrets live in zeroizing memory until deleted or daemon exit and keep the daemon alive
past `idle_exit`. Disconnecting a client does not delete its temporary items.

- Capacity: up to 256 items, 16 MiB total, and 1 MiB per secret.
- Host memory, swap, and desktop-session security still apply. Lock your desktop when unattended.

## Maintenance Workflow

Stop the daemon before maintenance commands requiring exclusive store access (`init`, `check`,
`delete`, `deinit`):

```sh
systemctl --user stop noirpass.service
noirpass check
```

D-Bus reactivates Noirpass when an application next requests secrets.

- Back up the complete store directory before repairs or upgrades.
- Keep your original OpenPGP secret key; losing it makes persistent values unrecoverable.
- Refreshing the certificate for the same primary key is supported via `noirpass init`. Changing
  primary keys requires `noirpass deinit` (which permanently deletes saved data) and a fresh `init`.
- `deinit` requires an interactive TTY and two explicit confirmations with no `--yes` bypass.
- Unknown or unowned files in the store directory remain untouched.
- A client timeout does not cancel an admitted write; check its result before retrying.
