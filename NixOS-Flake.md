The flake provides packages, apps, checks, and dev shells for `x86_64-linux` and `aarch64-linux`.
It installs `bin/noirpass`, `share/man/man{1,5}/`, and D-Bus / systemd user activation files with
immutable Nix store paths.

## Declarative NixOS Setup

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    noirpass = {
      url = "github:nathawatc/noirpass";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = { nixpkgs, noirpass, ... }:
    let
      system = "x86_64-linux";
    in
    {
      nixosConfigurations.example = nixpkgs.lib.nixosSystem {
        inherit system;
        modules = [
          ({ ... }: {
            environment.systemPackages = [
              noirpass.packages.${system}.noirpass
            ];
          })
        ];
      };
    };
}
```

Update only Noirpass:

```sh
nix flake update noirpass
```

No NixOS module is bundled yet; disable any competing Secret Service provider in your desktop or
NixOS config first.

## User Profile Install

```sh
nix profile install github:nathawatc/noirpass#noirpass
systemctl --user daemon-reload
```

Update or remove:

```sh
nix profile upgrade noirpass
systemctl --user daemon-reload
systemctl --user try-restart noirpass.service
```

```sh
systemctl --user stop noirpass.service
nix profile remove noirpass
systemctl --user daemon-reload
```

Removing the package leaves your encrypted store in `~/.local/share/noirpass` intact.

## Custom Store or Idle Timeout

```sh
systemctl --user edit noirpass.service
```

```ini
[Service]
ExecStart=
ExecStart=%h/.nix-profile/bin/noirpass --store-dir %h/.local/share/noirpass --idle-exit 600
```

Stores outside `~/.local/share` also require a matching `ReadWritePaths=` override.

## Local Build & Check

```sh
nix build
nix flake check
```
