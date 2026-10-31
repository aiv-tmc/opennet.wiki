All node traffic runs over persistent TCP connections. Every connection
starts with one `ConnHello { version, listen_addr }` frame; mismatched
`PROTOCOL_VERSION` values drop the connection before any payload. Frames
are length-prefixed (`u32` big-endian length + postcard body, max 1 MiB).

## Identifiers

* **node id**: first 8 bytes of blake3 of the ed25519 public key, hex
  encoded. Proving a signature proves the node id.
* **peer address**: `tcp:&lt;ip&gt;:&lt;port&gt;` of the daemon's TCP listener, the same
  string used in multicast HELLOs and as the routing table key.

## Connection validation

The greeting is authenticated against the socket: the advertised
`listen_addr` must parse as a socket address whose IP equals the observed
peer IP of the connection. A greeting borrowing somebody else's address
is dropped before registration, so the unsigned messages that ride on
persistent connections (`TaskResult`, `ShardFwd`, `ShardReady`,
`ShardOut`, `SwarmDone`) cannot be injected through a borrowed identity.
Every registered socket holds one unit of a shared connection budget
released by its own reader on death, so reconnect churn cannot exhaust
the 256-connection cap.

## Signed messages

`Ann`, `SwarmJoin`, `SwarmLeave`, `TaskBid`, `TaskAssign` and `ShardLaunch`
carry `pubkey`, `unix_ts` and `signature`. The signature covers an exact
postcard tuple built by the matching `Message::*_signing_payload` helper;
verifying parties rebuild the tuple byte-for-byte. `signature` travels as
`Vec&lt;u8&gt;` (serde fixed-array limit) and is checked as `[u8; 64]`.
`SwarmLeave` carries only the key material and retracts **all** offers of
that node; peers clear the corresponding routing entries on receipt.

Freshness windows (`ann_max_age_secs`, `ann_future_skew_secs`) reject
replayed announcements. Failed verification is penalized against the
*connection address*, never a claimed node id — a replayed frame must not
damage the reputation of the identity it borrows.

## Task market messages

* `TaskBid { task_id, trust, consumed, expires_unix, pubkey, signature }` —
  `trust` is the post-reservation coefficient; the provider compares it to
  the last announced value and applies the `min_trust` floor with its own
  `in_flight` accounting.
* `TaskAccept` / `TaskReject { reason }` — the bid decision.
* `TaskAssign { task_id, command, timeout_secs, pubkey, signature }` —
  signed by the same key as the bid; the provider launches only task ids it
  accepted from that exact node.
* `TaskResult { task_id, outcome }` — `outcome.billed_secs` is the shared
  billing basis; the consumer caps it by the wall time observed between
  accept and result plus a small slack, and by the reservation.

## Transport hardening

* Single serialized buffer per frame — no header/body split.
* 256-connection cap enforced on both accept and connect, 10 s greeting
  deadline, and an idle read deadline on every persistent socket so dead
  connections are re-established on demand.
* Oversized lengths are rejected before allocation.

## Discovery

Unsigned `HELLO tcp:&lt;ip&gt;:&lt;port&gt;` UDP datagrams to the multicast group,
strictly validated, joined on every local IPv4 interface (getifaddrs).
HELLOs only refresh routing-table freshness; verified fields are written
exclusively by signed traffic.
