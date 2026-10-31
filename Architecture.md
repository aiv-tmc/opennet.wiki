OpenNet is a LAN peer-to-peer network of `opennetd` daemons that turns a
group of Linux machines into one compute pool. There is no central server:
peers discover each other via multicast, authenticate each other with
ed25519 signatures and coordinate work through two markets — the task
market and the swarm mode.

## Subsystems

| Module | Responsibility |
|--------|----------------|
| `transport` | Persistent TCP connections, versioned `ConnHello` greeting validated against the peer's socket IP, frame codec, a connection budget released by each socket's own reader, and idle deadlines |
| `discovery` | UDP multicast HELLO announcements, validated and joined on every local IPv4 interface |
| `message` | Wire protocol: postcard-encoded `Message` enum and the exact signing payloads for every signed variant |
| `dht` | Peer routing table keyed by address; verified fields are only written by signed traffic |
| `trust` | Capacity points (offered CPU/RAM → price), bid verification, freshness windows |
| `node` | Persistent identity (ed25519 key in `state_dir/node.key`) and runtime state (trust, consumed, in-memory reservations) |
| `compute` | Consumer client, provider scheduler (policy → queue → executor), sandboxed task execution |
| `swarm` | Opt-in hosting of one shared program across the LAN: consent, coordinator, shard worker, runner bridge |
| `reputation` | Valid/invalid message counters per peer, used as a provider-selection tiebreak |
| `heartbeat` | Signed announcements to all peers plus the optional signed swarm offer |
| `dispatch` | Authenticates every signed frame before it reaches a scheduler |
| `control` | Local unix socket command interface used by `opennetctl` |

## Trust economy

* Every node announces a **trust coefficient**. Donating compute raises it,
  consuming compute lowers it. A fresh node starts with `genesis_trust`.
* Hardware is priced in **points**, computed from the capacity the node
  *offers* (`limits.cpu_percent`, `limits.ram_mb`), not raw machine size.
* A task reserves `points × ceil(timeout/60)` units; the **final charge**
  follows the `billed_secs` reported with the result, capped by the wall
  time observed between accept and result plus a small clock-skew slack,
  and never by more than the reservation — so short tasks are cheap, a
  misreporting provider cannot overcharge, and both sides agree on the
  price.
* Reservations live inside `NodeState` under one lock and are held in
  memory; an unclean shutdown discards them, and reservations persisted by
  older versions are refunded at load. Providers accept a bid only while
  `trust − consumed − in_flight ≥ min_trust` holds for the *signed
  snapshot*, and never run more than `max_tasks` concurrently.

## Task market flow

```
consumer                                    provider
   |  TaskBid (signed trust snapshot)           |
   | ------------------------------------------>  | policy check
   |                     TaskAccept / TaskReject  |
   | <------------------------------------------  |
   |  TaskAssign (signed by the same key)         |
   | ------------------------------------------>  | must match accepted bid
   |                                   executor   | temp dir, scrubbed env,
   |                     TaskResult (billed_secs) | process group, wall clock
   | <------------------------------------------  |
   |  settle: consumed += billed, refund rest     |
```

## Swarm execution

Shard runners are spawned only after consent, digest and policy checks
pass, exec'd directly from the local manifest argv (the runner command
never travels on the wire), with the runner sandbox profile: mount/UTS/
IPC/PID namespaces, a read-only root with a tmpfs scratch space and
cgroup limits — but the host network namespace, because the runner must
reach the worker's loopback listener. The bridge applies no inter-frame
read timeout: a shard may idle between pipeline activations for the whole
plan lifetime. Pipeline frames flow directly between neighbouring shard
hosts; the coordinator only relays frames that land on it, collects
output under a 64 MiB cap, and terminates every plan on completion,
failure, or a 30-minute deadline.

## Process model

The daemon is a single async task tree. `Ctx` carries every shared
component behind `Arc`; subsystems talk through it or through the compute
command channel. Every inbound frame passes `dispatch::handle_frame`, the
same code path the unit tests drive. Shutdown is a broadcast watch flag;
state is persisted incrementally so any exit point is safe.
