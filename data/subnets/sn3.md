# sn3 - Teutonic (γ)

snapshot_utc: 2026-12-26T18:47:35Z  |  block: 9808867  |  row_status: ok

## Chain row

- miner_burn: **0.0**
- registration cost: 0.0 TAO (0.0 USD), open=True
- tempo: 360.0  |  max_uids: 2500  |  active: 11  |  free: 1158
- subnet age: 783.8 days  |  registered at block 4165565
- weights_version: 2000  |  mechanisms: 1

## Income (miner side)

- **competitive_miner_usd_day: 4871.513989476087** (uid 0) <- the only figure quotable as achievable
- median_miner_usd_day: 4871.513989476087
- top_miner_usd_day: 4871.513989476087 (uid 0, owner=False, validator_permitted=False) <- NOT achievable if owner or permitted

## Incentive structure (display only - never scored)

- earners: 1  |  gini: 0.0  |  top1_share: 1.0  |  top10_share: 1.0
- owner_incentive_share: 0.0 (independent check on miner_burn; disagreement 0.0)

## Repository

- on-chain URL: `https://github.com/unarbos/teutonic`
- resolved URL: `https://github.com/unarbos/teutonic`
- status: **ok** 
- README: 5802 bytes, sha 6a0b5f4b0df2fc79
- latest release: (none) 
- last commit: 2026-12-26T18:38:41Z
- scoring-related commit: Add head reset (type=reset), reset_block filtering, miner auto-resync… 2026-12-26T18:38:41Z

## Resources

- min_compute.yml present: False  |  unmodified template: False
- required: unknown (~[UNKNOWN] GB VRAM)  |  basis: **no evidence**
- cheapest satisfying machine: rtx4090 at 8.2192 USD/day  <- ASSUMED default box; no hardware evidence was found, so the margin below is indicative only
- net margin: 4863.2948 USD/day  |  payback on registration: 0.0 days

## Score

- gate: **OK** 
- score: 53.9 (rank 18), confidence 0.6 - hardware requirement unknown; income rests on 1 competitive miner (n<=2: not a distribution)
- components: income 33.53 / freshness 35.0 / resource 11.25 / registration 10.0
- freshness basis: SCORING_COMMIT 0.0d ago

## On-chain description

> Coordinated Learning

## README excerpt (evidence for the brief)

```markdown
# teutonic-mech1

Teutonic Mechanism 1 (Bittensor SN3) — full-layer (100% parameter trainability) collaborative epochal pretraining of `teutonic-looped-qwen-35b` using **Ed25519-sealed pre-signed private R2 uploads**, **on-chain SHA-256 commitments**, **vLLM dense `collective_rpc` weight-swap**, and **Pure LOO+LCB scoring**.

See [docs/async_stream_llms.txt](docs/async_stream_llms.txt) for the complete miner/validator operational guide and [SPEC.md](SPEC.md) for the shared interface contract.

## Architecture Highlights
- **100% Parameter Trainability (`teutonic_full_layer_v2`):**
  - Low-rank 2D LoRA pairs (`lora_A`, `lora_B`) on all 240 2D matrices (`q/k/v/o_proj`, `gate/up/down_proj` across 34 physical layers + `embed_tokens` + `lm_head`).
  - Direct additive deltas (`delta.<param_name>`, ~2.25 MB in bf16) on all 141 non-LoRA parameters (138 `RMSNorm` weights + `prelude_reinjection_gate`, `loop_adaln_scale`, `loop_adaln_shift`).
  - Strict validator schema + numerical checks in `teutonic_m1.protocol.adapter.validate_adapter`.
- **vLLM Dense (`enable_lora=False`) + In-VRAM `collective_rpc` Weight-Swap:**
  - Launch vLLM once per epoch in dense mode with `--weight-swap` (`VLLM_SERVER_DEV_MODE=1`, `--worker-extension-cls teutonic_m1.eval_server.vllm_weight_swap.TeutonicWeightSwapExtension`).
  - Keeps a read-only bf16 base shadow copy in HBM3e and swaps coalition weights in-VRAM via `POST /collective_rpc` + `POST /reset_prefix_cache` (~50–100 ms/swap), scoring at full dense throughput with bit-exact parity against `protocol/merge.py`.
- **Fast GPU FP32 Merge (`teutonic_m1.protocol.merge.merge_loras`):**
  - Merges both 2D LoRA pairs and additive deltas in canonical FP32 order on CUDA (with CPU fallback) into deterministic safetensors shards + canonical JSON manifest.

## Submission Flow (Ed25519 Pre-Signed Private R2)

1. **Ed25519 Hotkey Registration:** Miners register on SN3 (`netuid=3`) using an **Ed25519** hotkey (canonical SS58 network 42).
2. **Per-Epoch Pre-Signed PUT URLs:** At the start of each epoch (and continuously as new UIDs register or URLs near expiry), the validator generates time-bounded S3/R2 pre-signed `PUT` URLs targeting the private `teutonic-mech1-submissions` bucket (`submissions/epoch_{epoch:04d}/uid_{uid:04d}_{hotkey}.safetensors`), seals each URL payload to that miner's Ed25519 public key via PyNaCl `Ed25519 -> Curve25519` `SealedBox`, and publishes `presigned/epoch_{epoch:04d}/{hotkey}.json` + `manifest.json` to the public `teutonic-mech1` R2 bucket.
3. **Unencrypted Adapter Upload:** Miners fetch their mailbox, decrypt their pre-signed `PUT` URL with their Ed25519 hotkey, and HTTP `PUT` their **unencrypted** `.safetensors` adapter directly into `teutonic-mech1-submissions` (public access disabled; only the validator can read `submissions/`).
4. **On-Chain SHA-256 Commitment:** Miners submit `Commitments.set_commitment_to` on finney SN3 (`netuid=3, mecid=0, channel=1`) with `m1:<epoch>:<sha256_64>:<object_key>` to preserve commitment-rate mechanics.
5. **Validator Ingestion & Verification:** After epoch cutoff, the validator reads on-chain commitments, pulls each committed adapter directly from `teutonic-mech1-submissions` via master R2 S3 credentials, verifies `object_key` ownership and exact SHA-256 match, validates the full-layer adapter, and runs Pure LOO+LCB scoring via vLLM dense weight-swap.

## Quickstart

```bash
pip install -e ".[live]"

# Miner: inspect & upload + commit
teutonic-miner status
teutonic-miner download --dest ./checkpoints/epoch_0000
teutonic-miner upload --epoch 0 --adapter ./adapter_model.safetensors --keyfile <ed25519_hotkey> --dry-run

# Validator: publish & refresh per-epoch pre-signed PUT URLs
teutonic-validator \
  --r2-env /home/box/.secrets/r2-teutonic-mech1.env \
  --submissions-r2-env /home/box/.secrets/r2-teutonic-mech1-submissions.env \
  publish-presigned --epoch 0 --expires-in 3600 --refresh-interval 300
```

## Durable Validator State (SQLite WAL)

Validator epoch boundaries, miner submission verification, pre-signed upload authorization history, eval jobs/retries, and scores/weight publication history are persisted in a local SQLite database in WAL mode (`teutonic_m1.storage.ValidatorStateStore`). Configure it with the validator `--state-db PATH` flag or `TEUTONIC_STATE_DB` (default `/root/state/validator_state.db` as root, otherwise `~/.teutonic_m1/validator_state.db`). After a restart the validator rehydrates epoch state (keeping the original `start_block`) and resumes completed coalition/LOO evals without recomputing them.

## Eval Set Seed & Size

`run-epoch` no longer uses the predictable `seed=9000 + epoch`. After the epoch closes (at `close_block`, after the commit cutoff), the validator reads the finney hash of `close_block` and derives

```
eval_seed = int.from_bytes(sha256(f"teutonic-m1-eval:{netuid}:{epoch}:{block_number}:{block_hash.lower()}")[:8], "big")
```

so the eval set cannot be known before miners lock their commitments, yet anyone can recompute it after close. `--eval-seed-block N` pins a later block (`N >= close_block`); `--eval-seed` exists only for offline testing and requires `--dry-run`. The seed, seed block, and block hash are persisted in the SQLite `epochs` table (reused on restart) and published in `loras/mech1/epoch_XXXX/eval_audit.json` and `published_manifest.json`.

The default eval set is `--eval-seqs 256` x `--eval-seq-len 4096` = 1,048,576 tokens, whole-document packed (previously 1024 x 1024 cut at fixed boundaries; before that 256 x 512 = 131,072). `run-epoch --eval-server-url` accepts a comma-separated or repeated list of vLLM eval worker URLs and scores the coalition and leave-one-out passes in parallel across them; `--download-workers` (default 16) parallelizes R2 adapter downloads.

```
