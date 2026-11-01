One `Message` enum, postcard-encoded, riding a persistent encrypted TCP
transport. Signed variants carry the ed25519 public key and signature
inline; verification always recomputes the domain-tagged signing
payload from the decoded fields, so a signature never covers bytes the
receiver cannot reconstruct.

`PROTOCOL_VERSION` (currently **9**) is negotiated before any signature
is checked, and every signing payload includes the version — downgrade
and cross-version confusion fail closed.

## Frame transport

- Length-prefixed frames: 4-byte little-endian length + payload, hard
  cap 1 MiB (`MAX_FRAME`) enforced on both read and write.
- Every connection: X25519 ephemeral key exchange with ed25519-signed
  greetings → directional ChaCha20-Poly1305 session keys (blake3 KDF
  over `shared ‖ i_nonce ‖ r_nonce ‖ i_eph ‖ r_eph`, two domain-
  separated contexts).
- Data-frame nonces: strictly increasing 96-bit counter per direction.
  `open()` allows one position of lookahead (a failed or one-slot-early
  frame never desyncs the session) and advances past consumed slots only
  on success; replays of consumed slots still fail.
- Limits: greeting 10 s, connect 5 s, write deadline 30 s, connection
  budget 256 (accept loop refuses beyond it; each socket's own reader
  releases its claim exactly once).
- Greeting validation order: version → advertised listen address vs
  real socket IP (wildcard accepted) → signature. Wildcard
  advertisements are rewritten to the peer's real socket IP at
  registration; discovery advertises the egress IP probed by
  `advertise_id()`.

## Messages and signing payloads

Domain tags in brackets; all payloads are postcard tuples of
`(tag, PROTOCOL_VERSION, fields...)`.

### Connection layer

| Frame | Fields | Signing payload |
|---|---|---|
| `ConnHello` | version, listen_addr, eph_pubkey, nonce, pubkey, signature | `("conn_hello", v, listen_addr, eph, nonce)` |
| `ConnAccept` | version, eph_pubkey, nonce, pubkey, signature | `("conn_accept", v, dialer_nonce, acceptor_nonce, dialer_eph, acceptor_eph)` — the dialer nonce binds the accept to one handshake |

### Identity and market

| Frame | Fields | Signing payload |
|---|---|---|
| `Ann` | node_id, mode, trust, points, gpus, receipt_head, unix_ts, pubkey, signature | `("ann", v, node_id, mode, trust, points, gpus, receipt_head, unix_ts)` |
| `TaskBid` | task_id, trust, consumed, expires_unix, pubkey, signature | `("bid", v, task_id, trust, consumed, expires_unix)` |
| `TaskAssign` | task_id, command, timeout_secs, ram_mb, gpus, pubkey, signature | `("assign", v, task_id, command, timeout_secs, ram_mb, gpus)` |
| `TaskAccept` | task_id, unix_ts, pubkey, signature | `("accept", v, task_id, unix_ts)` |
| `TaskReject` | task_id, reason, unix_ts, pubkey, signature | `("reject", v, task_id, reason, unix_ts)` |
| `TaskResult` | task_id, outcome, unix_ts, pubkey, signature | `("result", v, task_id, outcome_hash, unix_ts)` — the outcome hash commits to exit_code, stdout and stderr |

Every market decision is signed by the provider's identity key: a
consumer's request waiter completes only when the frame's signature
verifies against the exact provider node id the request was booked
with, so a decision injected from any other key — even one sharing the
provider's listener port — can never satisfy or poison an in-flight
request. Task identifiers are 128-bit random values.

`Ann.receipt_head` is the rolling blake3 chain over the node's receipt
journal; the genesis head means "no history". `TaskResult.outcome`
carries exit_code, stdout, stderr (each capped at 64 KiB) and
billed_secs.

### Billing receipts (v5)

| Frame | Fields | Signing payload |
|---|---|---|
| `Receipt` | task_id, provider_node, billed_secs, charge, outcome_hash, unix_ts, pubkey, signature | `("receipt", v, task_id, provider_node, billed_secs, charge, outcome_hash, unix_ts)` |
| `ReceiptAck` | task_id, receipt_hash, unix_ts, pubkey, signature | `("receipt_ack", v, task_id, receipt_hash, unix_ts)` |

The provider sends `Receipt` one frame **before** its `TaskResult`; the
consumer verifies signature + provider identity + outcome hash, appends
the receipt to its journal, countersigns with `ReceiptAck`, and settles
the reservation by the receipt charge (capped by the reservation). A
receipt is accepted into the journal only when its signature verifies
against the embedded provider key — on append **and** on every replay
from disk, because the journal is evidence and silently skipping
evidence is worse than refusing to start. Every ack must bind to a
receipt the node actually issued: unknown task ids, hash mismatches and
unverifiable signatures are refused and never reach the ack journal.

### Receipt chain audit (v8)

| Frame | Fields | Signing payload |
|---|---|---|
| `ReceiptRequest` | request_id, head_before, limit, unix_ts, pubkey, signature | `("receipt_request", v, request_id, head_before, limit, unix_ts)` |
| `ReceiptResponse` | request_id, head_before, receipts, head_after, complete, unix_ts, pubkey, signature | `("receipt_response", v, request_id, head_before, receipts, head_after, complete, unix_ts)` |

Any node may request one window of a peer's journal; the response
echoes the request id and carries the chain slice, the head after the
slice and `complete` when the slice reached the chain end. The requestor
recomputes the chaining hash, re-verifies every receipt's signature and
compares the final head with the announcement.

Bid policy is evidence-gated (v9): a consumer announcing trust above the
genesis endowment with a non-genesis head must pass this audit at bid
time. A recomputed head that does not match the announcement is a
refusal ("receipt chain audit failed"); a peer that cannot answer the
request at all is a refusal too ("receipt chain audit unavailable").
Unverifiable trust claims never trade at face value.

### Swarm (v6)

| Frame | Fields | Signing payload |
|---|---|---|
| `SwarmJoin` | program, max_shard_ram_mb, cpu_cores, gpus, unix_ts, pubkey, signature | `("swarm_join", v, program, ram, cores, gpus, ts)` |
| `SwarmLeave` | unix_ts, pubkey, signature | `("swarm_leave", v, ts)` |
| `ShardLaunch` | plan_id, shard_index, program, artifact_hash, layer_from, layer_to, ram_mb, gpus, next_addr, unix_ts, pubkey, signature | `("shard_launch", v, plan_id, index, program, artifact_hash, from, to, ram_mb, gpus, next_addr, ts)` |
| `ShardReady` | plan_id, shard_index | unsigned |
| `ShardFwd` | plan_id, seq, src, dst, payload | unsigned; per-source seq strictly increasing |
| `ShardOut` | plan_id, seq, payload | unsigned; plan-local `out_seq` strictly increasing |
| `SwarmDone` | plan_id, reason | unsigned |

Shard-host launch failures are reported as `SwarmDone` with the reason
`"shard &lt;i&gt; launch failed: ..."`; the coordinator relaunches the
identical signed launch on the plan's spare slot.

### WAN gossip (v7)

| Frame | Fields | Signing payload |
|---|---|---|
| `PeerGossip` | addrs (≤64), unix_ts, pubkey, signature | `("peer_gossip", v, addrs, ts)` |

Gossip carries dial addresses only — no identity claims. Receivers seed
addresses as unverified; signed `Ann`s provide every verified field.

## Version history

| Version | Change |
|---|---|
| v4 | `Ann.gpus`, `TaskAssign.ram_mb/gpus` — GPU market |
| v5 | `Receipt`, `ReceiptAck`, `Ann.receipt_head` — billing receipts |
| v6 | `SwarmJoin.gpus`, `ShardLaunch.gpus` — GPU shards |
| v7 | `PeerGossip` — WAN seed gossip |
| v8 | `ReceiptRequest`/`ReceiptResponse` — on-demand receipt-chain audit windows |
| v9 | Signed `TaskAccept`/`TaskReject`/`TaskResult`; strict bid-time chain audit; journal signature enforcement; ack-to-receipt binding |

Bumping rules: any field addition/removal/reordering or semantics change
bumps the version; greets with a mismatched version are dropped before
signature validation; signing payloads always include the version.

## Freshness windows

Announcements, swarm offers, launches and gossip timestamps must satisfy
`now − ann_max_age ≤ ts ≤ now + ann_future_skew` (default 120 s / 120 s)
or they are dropped as replays and the sender address is penalized.
