Peer-to-peer compute pool without a central server. Linux machines
discover each other (LAN multicast or WAN seed gossip), authenticate with
ed25519, and trade CPU/GPU time through a trust economy backed by
**countersigned billing receipts**. Consent-gated *swarm mode* runs one
shared program — e.g. a sharded LLM — across the network with a hot
spare. Wire protocol v7.

Two binaries: `opennetd` (daemon) and `opennetctl` (CLI over a unix
socket). Rust 2021, tokio, no external services, no blockchain, no
tokens.

## Pages

| Page | Contents |
|---|---|
| **[Protocol](https://github.com/aiv-tmc/opennet/wiki/Protocol)** | Wire protocol v7: all frames, signing payloads, handshake, transport hardening, versioning rules |
| **Architecture** | Subsystems, module map, trust economy flow, state files |
| **Trust Economy** | Capacity points, reservations, billing caps, receipts journal, stranger pricing, `--verify` |
| **GPU Support** | `[gpu]` config, scheduling/pinning, pricing, troubleshooting |
| **Swarm** | Consent, manifests, placement, pipeline protocol, runner contract, spare failover |
| **Inference** | GPU inference recipe (llama.cpp), reference runner, checkpointing limits |
| **WAN** | Seed gossip, deployment topologies, NAT considerations |
| **Operations** | Install, systemd/OpenRC/runit/dinit, config reference, security checklist, benchmarks, troubleshooting |

## Quick start

```sh
git clone https://github.com/aiv-tmc/opennet.git && cd opennet
./install.sh            # builds, installs, enables and starts the service
opennetctl status       # node overview: trust, receipts, sandbox capability
```

Without installing:

```sh
cargo build --release
sudo ./target/release/opennetd &
sudo ./target/release/opennetctl status
```

On a second machine on the same LAN the daemons discover each other
within seconds (`opennetctl peers`). Run work on the pool:

```sh
opennetctl compute - 'uname -a && nproc'                  # anywhere
opennetctl compute - --gpus 1 --ram-mb 4096 'python3 train.py'
opennetctl compute - --verify 3 'make -j4 test'           # majority-verified
```

## Feature tour (0.7.0)

- **GPU market** — donate accelerators with `[gpu]`; tasks pin devices
  via signed resource requests; per-device pricing.
- **Receipts** — every settlement produces a provider-signed receipt
  the consumer countersigns; both journals chain into an auditable log
  whose head is announced with the identity.
- **Verification** — `--verify N` runs a task on N peers and keeps the
  majority output hash.
- **Sybil pricing** — receipt-less identities (wiped state) pay a
  configurable surcharge; history cannot be forged without
  countersignatures.
- **WAN mode** — static seeds + signed gossip relay meshes across NAT
  segments on the same encrypted transport.
- **Swarm reliability** — capability-aware placement (GPU), hot spare
  with in-place failover, bounded queues everywhere.

## Repository

- Code, issues, releases: https://github.com/aiv-tmc/opennet
- Release gates: `cargo fmt --check`, `cargo clippy --all-targets
  --all-features`, `cargo test --release` — all enforced in CI, plus a
  nightly two-node smoke test that runs a real task across two daemons.
- License: MPL-2.0.
