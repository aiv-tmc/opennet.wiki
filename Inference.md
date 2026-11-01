# GPU inference with OpenNet swarm

Swarm shards can pin GPU devices end to end since protocol v6: the
manifest declares `gpus_per_shard`, peers announce the devices they
donate for shard hosting in their swarm offer, placement only picks
peers whose offer covers the requirement, and the shard host pins
`CUDA_VISIBLE_DEVICES`/`ROCR_VISIBLE_DEVICES` before spawning the
runner. Operators partition cards between compute tasks and shard
runners with the `[gpu].devices` list.

## Manifest with GPUs

```json
{
  "artifact": "model.gguf",
  "blake3": "<hex digest>",
  "layers": 80,
  "shard_ram_mb": 4096,
  "gpus_per_shard": 1,
  "runner": ["./run-shard.sh"]
}
```

## Runner contract for inference engines

A model runner is any executable implementing the runner frame
protocol (see `scripts/runners/pipeline-echo.sh` for a complete
reference). For llama.cpp-style inference the recipe is:

1. Read `ARTIFACT` (the model path), `LAYER_FROM`/`LAYER_TO` and the
   pinned `CUDA_VISIBLE_DEVICES`.
2. Start the engine in server mode bound to `127.0.0.1:$PORT` with the
   shard's layer slice offloaded (`-ngl` / `--tensor-split` as
   appropriate for the pinned device).
3. For every inbound frame (tag 0), run the engine on the payload and
   emit exactly one frame: tag 1 with the next activations when
   `NEXT_ADDR` is set, otherwise tag 2 with the final output, then a
   tag 4 completion frame.
4. Emit one tag 3 readiness frame once the engine is loaded.

The frame codec is `[u32 len][u8 tag][payload]` in both directions;
frames are capped at 1 MiB, so activations must be quantized or chunked
by the runner if they exceed the cap.

## Verify a plan without a model

`scripts/runners/pipeline-echo.sh` implements the whole contract
against a demo digest computation: enable consent with a manifest
whose `runner` points at the script, place the artifact (any file with
the matching blake3), and run `opennetctl swarm run demo prompt.txt`.
The plan output is the chained digest of every shard's slice — enough
to validate discovery, consent, placement, GPU pinning and the relay
before wiring a real model.
