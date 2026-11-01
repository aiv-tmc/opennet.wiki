## First-run behavior (all installation methods)

The daemon materializes everything it needs on first start:

* `/etc/opennet/config.toml` — written from the built-in defaults when
  missing and writable (package installs ship it instead);
* `/var/lib/opennet/` — identity key (`node.key`, 0600), `state.json`,
  `reputation.json`, `swarm.toml` consent and the `swarm/` artifacts dir;
* `/run/opennet/` — control socket directory.

Any piece that cannot be created (insufficient privileges) falls back to
in-memory defaults; the node still joins the network fully functional.

## Arch Linux (AUR)

`PKGBUILD` and `.SRCINFO` live in the repository root.

```sh
# local build/install
updpkgsums        # after every release, refresh the tarball checksum
makepkg -si

# AUR submission
git clone ssh://aur@aur.archlinux.org/opennet.git
cp PKGBUILD .SRCINFO /path/to/repo/opennet/* <aur-checkout>/
# .SRCINFO is regenerated with: makepkg --printsrcinfo > .SRCINFO
```

The package installs: `opennetd`/`opennetctl` into `/usr/bin`, the
systemd unit into `/usr/lib/systemd/system/`, the account and tmpfiles
definitions, and `/etc/opennet/config.toml`. The daemon runs as the
unprivileged `opennet` system user with a delegated cgroup subtree;
`opennetctl` is used via sudo (the control socket is root-accessible).

Enable swarm hosting after install:

```sh
sudo cp my-program.manifest.json model.gguf /var/lib/opennet/swarm/
sudo opennetctl swarm enable my-program
```

## Nix

Flake outputs: `packages.<system>.default`, the `default` overlay and the
`nixosModules.default` module.

```sh
# one-off build (first run fails on purpose — read on)
nix build

# after pasting the real cargoHash printed by the failing build
nix build

# run the module from a flake
# configuration.nix:
#   inputs.opennet.url = "github:aiv-tmc/opennet";
#   services.opennet.enable = true;
#   services.opennet.settings.swarm.enabled = true;
#   services.opennet.settings.swarm.program = "demo";
```

The only value that cannot be known without building is the fixed-output
hash of the vendored Cargo dependencies. On the first `nix build` Nix
aborts with `specified: sha256-... got: sha256-<REAL>` — paste `<REAL>`
into `cargoHash` in `nix/package.nix`. This is the standard
`buildRustPackage` workflow; everything else is ready to publish.

For a stable channel package without flakes, `nix-build -E
'with import <nixpkgs> {}; callPackage ./nix/package.nix {}'` works the
same way after the hash is filled in.

## Other distributions

`install.sh` covers systemd, dinit, OpenRC and runit from a source
checkout; it creates the `opennet` user, state directories and the
service file for the detected init system.
