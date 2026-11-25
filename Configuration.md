Full reference is installed as `man noirpass` (`noirpass(1)`) and `man noirpass.toml`
(`noirpass.toml(5)`).

## Store Location

Store resolution order (first match wins):

1. `--store-dir <DIR>`
2. `NOIRPASS_STORE=<DIR>`
3. `$XDG_DATA_HOME/noirpass` (when absolute)
4. `~/.local/share/noirpass`

Use the same store path for both the daemon and CLI maintenance commands. Stores outside
`%h/.local/share` require a systemd override adding the store's parent to `ReadWritePaths=`.

## `config.toml`

Created by `noirpass init --recipient <FILE|->` inside the store directory (`0600` inside `0700`).
Recipient fields (`version`, `recipient_fingerprint`, `recipient_cert`) are managed by Noirpass;
edit only `idle_exit`.

### `idle_exit`

Controls daemon exit once no handler is active, no transport session is open, and the temporary
`session` collection is empty:

| Value | Behavior |
| ---: | :--- |
| `-1` | Keep running until signal (`SIGINT`/`SIGTERM`), bus disconnect, or fatal store error |
| `0` | Exit after the first completed Noirpass application handler |
| `> 0` | Exit after this many inactive seconds (default: `300`) |

- Override for one daemon run with `--idle-exit <VALUE>`.
- Re-running `noirpass init` for the same primary key preserves `idle_exit`.
- Temporary secrets in `session` keep the daemon alive until deleted or daemon exit (bounded to
  256 items, 16 MiB total, 1 MiB per secret).
- `zbus`-handled calls (`Peer.Ping`, `Introspectable.Introspect`) do not count as activity.

```toml
# Examples:
idle_exit = 0    # exit right after first completed handler
idle_exit = -1   # never idle-exit
idle_exit = 600  # exit after 10 inactive minutes
```

## Maintenance Commands

| Command | Purpose |
| :--- | :--- |
| `noirpass init --recipient <FILE\|->` | Initialize store or refresh cert for the same primary key |
| `noirpass deinit` | Permanently delete Noirpass state (interactive TTY, 2 confirmations, no `--yes`) |
| `noirpass status` | Check config, recipient cert, store health, and `gpg-agent` key access |
| `noirpass list` | List indexed items without decrypting |
| `noirpass delete <ID> [--yes]` | Delete one item and its ciphertext |
| `noirpass check [--yes]` | Check metadata/ciphertext integrity and offer repairs |

Stop the daemon before exclusive maintenance (`init`, `check`, `delete`, `deinit`):

```sh
systemctl --user stop noirpass.service
noirpass check
```

Back up the store directory before repairs or upgrades. Changing primary OpenPGP keys requires
`noirpass deinit` (which deletes saved data) followed by `noirpass init`.
