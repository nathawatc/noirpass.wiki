## Inspect Status and Logs

```sh
noirpass status
systemctl --user status noirpass.service
journalctl --user -u noirpass.service
```

## Another Keyring Answers `org.freedesktop.secrets`

Check which process currently owns the bus name:

```sh
busctl --user status org.freedesktop.secrets
```

Disable the Secret Service component of GNOME Keyring, KWallet, or other providers, then sign out
and back in. Verify activation with:

```sh
secret-tool store --label='Noirpass test' service noirpass-test
secret-tool lookup service noirpass-test
```

## Daemon Fails to Start

- Check the `ExecStart=` / `Exec=` paths in your installed `noirpass.service` and
  `org.freedesktop.secrets.service`.
- If using a custom `--store-dir` / `NOIRPASS_STORE` outside `%h/.local/share`, add the store's
  parent directory to `ReadWritePaths=` via `systemctl --user edit noirpass.service`.
- Verify GnuPG and `gpg-agent` can access your key (and any required hardware token is connected)
  with `noirpass status`.

## Busy Store During Maintenance

Maintenance commands (`check`, `delete`, `init`, `deinit`) need exclusive store access. Stop the
running service (and any manually started instance) first:

```sh
systemctl --user stop noirpass.service
```

D-Bus will restart Noirpass automatically on the next secret request.

## `org.freedesktop.DBus.Error.LimitsExceeded`

Close unused Secret Service sessions, wait for in-flight requests to finish, or fetch fewer secrets
per bulk call. Individual `GetSecret` can retrieve persistent items that exceed the bulk response
limit.
