## Install and service management

`./install.sh` builds release binaries, installs them to `/usr/local/bin`,
writes `/etc/opennet/config.toml` only when missing, prepares
`/var/lib/opennet` (including the swarm artifacts directory) and hooks
the daemon into systemd, dinit, OpenRC or runit — whichever is present.
It must run as root.

Manual service files live in `init/` (systemd unit with `Type=notify` and
a hardened sandbox; dinit/OpenRC/runit variants).

## Daily commands

```sh
opennetctl status                    # node overview
opennetctl peers                     # verified peers with trust/points
opennetctl limits                    # offered capacity and pricing
opennetctl trust                     # coefficient, consumed, reservations
opennetctl reputation                # peer verification scores
opennetctl mode seed                 # switch mode (persisted)
opennetctl compute - 'uname -a'      # run on the best peer
opennetctl compute <prefix> <cmd>    # run on a specific peer
```

Swarm mode:

```sh
opennetctl swarm status                # consent, local shards, live plans
opennetctl swarm enable <program>      # grant consent (writes swarm.toml)
opennetctl swarm disable               # revoke consent (announced at once)
opennetctl swarm run <program> <prompt-file>   # coordinate a swarm run
```

## State files (in `state_dir`, default `/var/lib/opennet`)

| File | Contents | Permissions |
|------|----------|-------------|
| `node.key` | ed25519 secret key | 0600 |
| `state.json` | mode, trust, consumed, counters | 0600 |
| `reputation.json` | peer verification counters | 0644 |
| `swarm.toml` | swarm consent (enabled, program, caps) | 0644 |
| `swarm/` | program manifests and hash-verified artifacts | 0755 |

Reservations live in memory: an unclean shutdown discards them, and
reservations recorded by older state files are refunded into trust at
load time, because their tasks can never complete. Nothing is owed across
restarts either way. The state file is written atomically (tmp file +
rename) with owner-only permissions.

## Troubleshooting

* **No peers**: check the multicast group/port in the config, that the NIC
  is up and that no firewall blocks UDP 9999 and the TCP listen port.
* **`compute` answers "no suitable peer"**: peers need one announcement
  round (up to `heartbeat_interval_secs`) to become verified; `peers`
  shows which entries still have an empty node id.
* **Bid rejected with "insufficient trust"**: donate compute back to the
  network — see `opennetctl trust`.
* **Swarm run finds no candidates**: every participant needs the
  manifest + verified artifact, `swarm enable <program>`, and one
  heartbeat round to announce the offer (`swarm status` shows offers).
* **Swarm runner never connects back**: the runner must reach
  `127.0.0.1:$PORT` in the daemon's network namespace — it runs without
  a private network namespace by design; check that the manifest runner
  path is executable and that its argv is correct (arguments are passed
  verbatim, no shell is involved).
* **Stale control socket**: the daemon replaces the socket file on start.

## Benchmarks

```sh
cargo bench                 # full suite, results in target/criterion
cargo bench -- --save-baseline main   # baseline before changes
cargo bench -- --baseline main        # compare against the baseline
```

The suite (`benches/bench.rs`) covers wire encode/decode, ed25519
sign/verify, routing-table lookups at 1024 peers, trust accounting
(reserve/settle with persistence), the bid priority queue and a loopback
transport roundtrip. See `TEST.md` for the regression pins and the
manual integration scenarios.

## Security checklist

* Control socket is root-only by default (`/run/opennet`).
* Compute tasks run sandboxed with private mount/UTS/IPC/PID/network
  namespaces, a read-only root with a tmpfs scratch space, and cgroup v2
  limits; swarm runners get the same minus the network namespace so they
  can reach the worker's loopback listener. With the stock unprivileged
  systemd unit the namespace layers degrade silently (cgroups still apply);
  run with sufficient privileges for full isolation.
* Connection greetings are validated: an advertised listen address whose
  IP does not match the peer's socket IP is dropped, so unsigned frames
  (`TaskResult`, `ShardFwd`, …) cannot be injected through a borrowed
  address.
* Task billing is capped by the wall time observed between accept and
  result plus a small clock-skew slack, and by the reservation.
* Swarm shards only execute hash-verified artifacts under explicit
  per-program consent with RAM/CPU caps; `swarm disable` announces the
  retraction immediately.
* The transport is unencrypted: treat the LAN as trusted, or run the
  daemon's traffic over an isolated network segment until the
  authenticated transport lands (see roadmap).
* `install.sh` and the systemd unit assume root; unprivileged operation
  requires adjusting `state_dir`, `socket_path` and the unit.
