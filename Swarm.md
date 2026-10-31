Swarm mode runs **one shared program** — for example a large LLM split by
layer ranges — across all consenting nodes of the LAN. It is strictly
opt-in; the sections below cover consent, artifacts, the placement
protocol and the runner contract.

## Consent

* Default: disabled. A node without consent never announces capacity, never
  enters a placement plan and refuses every `ShardLaunch` before spawning
  anything.
* `opennetctl swarm enable <program>` grants consent for one named program
  and persists it to `<state_dir>/swarm.toml` (root-owned state).
* `opennetctl swarm disable` revokes consent and immediately broadcasts a
  signed `SwarmLeave` to every known peer, so placement stops at once
  instead of waiting for offers to age out; already running shards finish
  their plan lifetime.
* The coordinator must hold consent for the program itself.

## Artifacts

The artifacts directory (default `/var/lib/opennet/swarm`) holds one JSON
manifest per program plus the artifact file it references:

```json
{
  "artifact": "model.gguf",
  "blake3": "<hex digest>",
  "layers": 80,
  "shard_ram_mb": 4096,
  "runner": ["./run-shard.sh"]
}
```

Verification before every shard launch: manifest schema, program-name
validation, artifact path confined to the artifacts directory, blake3
digest equality, requested RAM within the consent cap, sane layer range
inside the manifest, and no duplicate shard index for the plan. Any
mismatch refuses the launch and retracts the whole plan with `SwarmDone`.

## Placement protocol

1. The coordinator collects signed `SwarmJoin` offers for the program from
   the routing table and splits the layer space proportionally to the
   offered RAM. Hosts offering zero capacity — or a rounded share too
   small to hold one layer — are skipped; the last contributing host
   takes the remainder, so the ranges always cover `[0, layers)`.
2. One signed `ShardLaunch` per shard carries
   `plan_id, shard_index, program, artifact_hash, layer_from, layer_to,
   ram_mb, next_addr`; the signature covers all fields plus a fresh
   timestamp. The worker additionally requires the coordinator to be a
   verified peer.
3. Each runner connects back to its worker and sends tag 3 (`ShardReady`).
   The coordinator starts the run only when every shard is ready (120 s
   patience per event, 30 min overall, otherwise abort).
4. The coordinator injects the prompt as one `ShardFwd` to shard 0. Prompts
   are capped at the wire frame limit (1 MiB) and rejected before any
   launch is sent.
5. Runners stream pipeline frames; the worker bridge converts them:
   tag 1 → `ShardFwd` to `NEXT_ADDR` (an empty `NEXT_ADDR` marks the last
   shard, which must deliver with tag 2 instead), tag 2 → `ShardOut` to
   the coordinator, tag 4 → `SwarmDone` to the coordinator. Frames in both
   directions are capped at 1 MiB, so the local protocol can never
   produce a frame the transport rejects.
6. `SwarmDone` kills every shard process group and frees plan state on all
   nodes. A 30-minute run deadline aborts stuck plans the same way, and
   the coordinator caps total collected output at 64 MiB.

## Runner contract

The runner command from the manifest is exec'd directly — no shell is
involved, so arguments pass through verbatim — in a scrubbed environment
(`PATH`, `HOME`, `TMPDIR`) with these variables exported:
`PLAN_ID`, `SHARD_INDEX`, `LAYER_FROM`, `LAYER_TO`, `ARTIFACT`, `PORT`,
`NEXT_ADDR`, `COORD_ADDR`, `RAM_MB`. The runner sandbox profile keeps the
host network namespace (the worker's listener lives on the daemon's
loopback), while mount/UTS/IPC/PID isolation and cgroup limits still
apply. The runner must connect to `127.0.0.1:$PORT` and speak frames:

```
worker → runner : [u32 len][u8 tag = 0][payload]
runner → worker : [u32 len][u8 tag][payload]   tag: 1 forward, 2 output,
                                                  3 ready, 4 done
```

Reads on the runner socket carry no inter-frame timeout: a shard may sit
idle between pipeline activations for the whole plan lifetime; liveness is
bounded by the plan deadline and by the socket closing when the runner
exits.

Any program implementing these frames can serve as a shard runner — a
thin wrapper around a sharded inference engine, a map-reduce worker, etc.
