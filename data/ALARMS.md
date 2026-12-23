# ALARMS - generated 2026-12-23T01:16:49Z, block 9782013

window: first_seen in [2026-12-23T00:02:17Z, 2026-12-23T01:17:17Z)  (60 min interval + 15 min overlap)

Report ONLY the rows under NEW SINCE LAST RUN. Rows under STILL OPEN were
already reported in an earlier window and must not be re-alarmed.

## NEW SINCE LAST RUN

| event_id | netuid | class | severity | first_seen_utc | one_line |
|---|---|---|---|---|---|
| `sn34:scoring_commit:2026-12-22T21:25:21Z` | 34 | SCORING_COMMIT | P1 | 2026-12-23T01:17:17Z | sn34 commit touches scoring: Resolve Sybil Chat and namespaced model IDs in local evaluation cards |
| `sn42:release:v0.6.65` | 42 | RELEASE | P1 | 2026-12-23T01:17:17Z | sn42 released v0.6.65 |
| `sn42:scoring_commit:2026-12-23T00:03:48Z` | 42 | SCORING_COMMIT | P1 | 2026-12-23T01:17:17Z | sn42 commit touches scoring: validator: the gate takes a spot check's record, and runs its own spo… |
| `sn71:scoring_commit:2026-12-22T23:33:47Z` | 71 | SCORING_COMMIT | P1 | 2026-12-23T01:17:17Z | sn71 commit touches scoring: Merge pull request #2171 from leadpoet/codex/424-scored-22 |
| `sn120:scoring_commit:2026-12-22T21:22:13Z` | 120 | SCORING_COMMIT | P1 | 2026-12-23T01:17:17Z | sn120 commit touches scoring: Align miner documentation with continuous SN120 evaluation and epoch … |
| `sn132:scoring_commit:2026-12-23T00:45:37Z` | 132 | SCORING_COMMIT | P1 | 2026-12-23T01:17:17Z | sn132 commit touches scoring: Keep sparse-traffic eligibility for one renewal after a verified rese… |
| `sn142:scoring_commit:2026-12-22T22:36:51Z` | 142 | SCORING_COMMIT | P1 | 2026-12-23T01:17:17Z | sn142 commit touches scoring: fix(security): isolate miner venv, harden wheel scan, 2-stage HF pin,… |

### detail

- **`sn34:scoring_commit:2026-12-22T21:25:21Z`** - sn34 commit touches scoring: Resolve Sybil Chat and namespaced model IDs in local evaluation cards
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn42:release:v0.6.65`** - sn42 released v0.6.65
  - published 2026-12-23T00:55:47Z (was v0.6.64)
- **`sn42:scoring_commit:2026-12-23T00:03:48Z`** - sn42 commit touches scoring: validator: the gate takes a spot check's record, and runs its own spo…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn71:scoring_commit:2026-12-22T23:33:47Z`** - sn71 commit touches scoring: Merge pull request #2171 from leadpoet/codex/424-scored-22
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn120:scoring_commit:2026-12-22T21:22:13Z`** - sn120 commit touches scoring: Align miner documentation with continuous SN120 evaluation and epoch …
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn132:scoring_commit:2026-12-23T00:45:37Z`** - sn132 commit touches scoring: Keep sparse-traffic eligibility for one renewal after a verified rese…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn142:scoring_commit:2026-12-22T22:36:51Z`** - sn142 commit touches scoring: fix(security): isolate miner venv, harden wheel scan, 2-stage HF pin,…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.

## STILL OPEN (already reported - do not re-alarm)

| event_id | netuid | class | first_seen_utc | one_line |
|---|---|---|---|---|
| `sn139:new_subnet:b9733054` | 139 | NEW_SUBNET | 2026-12-16T06:03:29Z | NEW SUBNET sn139 "Tisney" first seen |
| `sn43:burn_drop:0.000` | 43 | BURN_DROP | 2026-12-16T17:04:58Z | sn43 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn46:burn_drop:0.428` | 46 | BURN_DROP | 2026-12-16T17:04:58Z | sn46 burn fell 0.998 -> 0.428 - miners can earn again |
| `sn86:burn_drop:0.000` | 86 | BURN_DROP | 2026-12-16T17:04:58Z | sn86 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn137:burn_drop:0.850` | 137 | BURN_DROP | 2026-12-16T23:25:41Z | sn137 burn fell 1.000 -> 0.850 - miners can earn again |
| `sn71:burn_drop:0.611` | 71 | BURN_DROP | 2026-12-17T03:26:54Z | sn71 burn fell 1.000 -> 0.611 - miners can earn again |
| `sn76:burn_drop:0.971` | 76 | BURN_DROP | 2026-12-17T03:26:54Z | sn76 burn fell 0.996 -> 0.971 - miners can earn again |
| `sn33:burn_drop:0.000` | 33 | BURN_DROP | 2026-12-17T21:10:11Z | sn33 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn76:burn_drop:0.640` | 76 | BURN_DROP | 2026-12-17T21:10:11Z | sn76 burn fell 0.992 -> 0.640 - miners can earn again |
| `sn140:new_subnet:b9747573` | 140 | NEW_SUBNET | 2026-12-18T06:29:18Z | NEW SUBNET sn140 "glagolitic_zhivete" first seen |
| `sn72:burn_drop:0.640` | 72 | BURN_DROP | 2026-12-18T13:27:15Z | sn72 burn fell 1.000 -> 0.640 - miners can earn again |
| `sn139:burn_drop:0.000` | 139 | BURN_DROP | 2026-12-18T13:27:15Z | sn139 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn121:burn_drop:0.502` | 121 | BURN_DROP | 2026-12-18T18:20:28Z | sn121 burn fell 1.000 -> 0.502 - miners can earn again |
| `sn141:new_subnet:b9759011` | 141 | NEW_SUBNET | 2026-12-19T20:36:57Z | NEW SUBNET sn141 "TensorArx" first seen |
| `sn108:burn_drop:0.519` | 108 | BURN_DROP | 2026-12-20T02:26:31Z | sn108 burn fell 1.000 -> 0.519 - miners can earn again |
| `sn74:burn_drop:0.000` | 74 | BURN_DROP | 2026-12-20T19:16:20Z | sn74 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn142:new_subnet:b9772584` | 142 | NEW_SUBNET | 2026-12-21T17:51:27Z | NEW SUBNET sn142 "glagolitic_izhe" first seen |
| `sn126:burn_drop:0.900` | 126 | BURN_DROP | 2026-12-22T06:57:52Z | sn126 burn fell 1.000 -> 0.900 - miners can earn again |
| `sn46:burn_drop:0.593` | 46 | BURN_DROP | 2026-12-22T14:56:30Z | sn46 burn fell 0.999 -> 0.593 - miners can earn again |
| `sn71:burn_drop:0.967` | 71 | BURN_DROP | 2026-12-22T14:56:30Z | sn71 burn fell 0.998 -> 0.967 - miners can earn again |
| `sn140:burn_drop:0.637` | 140 | BURN_DROP | 2026-12-22T14:56:30Z | sn140 burn fell 1.000 -> 0.637 - miners can earn again |
| `sn2:scoring_commit:2026-12-15T21:59:05Z` | 2 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn2 commit touches scoring: Reconcile validator worker and signer with model-neutral eligibility … |
| `sn3:scoring_commit:2026-12-15T15:13:07Z` | 3 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn3 commit touches scoring: Verify proxied channel receipts and add --proxy-for to miner submissio |
| `sn7:scoring_commit:2026-12-15T23:51:00Z` | 7 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn7 commit touches scoring: validator auto-update |
| `sn12:release:validator-staging-2026-12-15-49640724019` | 12 | RELEASE | 2026-12-16T06:03:29Z | sn12 released validator-staging-2026-12-15-49640724019-639-1: fix: more robust miner EVM collateral caching (#898) |
| `sn12:scoring_commit:2026-12-15T20:32:06Z` | 12 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn12 commit touches scoring: fix: more robust miner EVM collateral caching (#898) |
| `sn25:scoring_commit:2026-12-15T23:22:35Z` | 25 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn25 commit touches scoring: Merge feat/treasury-window-accessor-1215: the validator upload admiss… |
| `sn28:release:v0.6.13-dev` | 28 | RELEASE | 2026-12-16T06:03:29Z | sn28 released v0.6.13-dev |
| `sn41:scoring_commit:2026-12-15T15:19:28Z` | 41 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn41 commit touches scoring: Enabling research requirement in forecasting scoring |
| `sn51:release:executor-v1.218` | 51 | RELEASE | 2026-12-16T06:03:29Z | sn51 released executor-v1.218 |
| `sn51:scoring_commit:2026-12-15T23:24:30Z` | 51 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn51 commit touches scoring: DAH-8336 - [P4] Retry a stalled validator host read once on a fresh c… |
| `sn67:scoring_commit:2026-12-16T03:24:24Z` | 67 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261216.post0 |
| `sn70:scoring_commit:2026-12-15T05:03:48Z` | 70 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn70 commit touches scoring: docs: receipts rollback line of its own; validators check relays from… |
| `sn71:scoring_commit:2026-12-16T03:55:13Z` | 71 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn71 commit touches scoring: Verify capacity is unavailable on the frozen pre-980 PostgREST stack |
| `sn76:release:Ormas External Nitro Host Kit 0.0.19.1 (` | 76 | RELEASE | 2026-12-16T06:03:29Z | sn76 released Ormas External Nitro Host Kit 0.0.19.1 (db7004ea0f72) |
| `sn76:scoring_commit:2026-12-15T20:17:41Z` | 76 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn76 commit touches scoring: fix(verifier): hand off oversized python -c verifier scripts via stdi… |
| `sn82:scoring_commit:2026-12-15T22:30:02Z` | 82 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn82 commit touches scoring: Ship verified runtime 506 registry and update public qualification bi… |
| `sn90:scoring_commit:2026-12-15T15:43:30Z` | 90 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn90 commit touches scoring: chore(subnet): Dependabot skips Python 3.15 and later for the validat… |
| `sn97:scoring_commit:2026-12-15T15:55:15Z` | 97 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn97 commit touches scoring: perf(validation): check llama.cpp block types by their scales, not ev… |
| `sn116:scoring_commit:2026-12-16T00:12:13Z` | 116 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn116 commit touches scoring: List the 12 live challenges in the miner playbook |
| `sn120:scoring_commit:2026-12-15T19:56:59Z` | 120 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn120 commit touches scoring: Open checkpoint performance against the king from each Live evaluatio… |
| `sn132:scoring_commit:2026-12-15T23:53:30Z` | 132 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn132 commit touches scoring: Restore uniform rolling latency evidence and guard against miner-spec… |
| `sn137:scoring_commit:2026-12-15T22:10:15Z` | 137 | SCORING_COMMIT | 2026-12-16T06:03:29Z | sn137 commit touches scoring: feat(dashboard): flag models with an open evaluation session |
| `sn28:scoring_commit:2026-12-16T13:57:21Z` | 28 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn28 commit touches scoring: feat(attestd): add Phala Confidential AI verifier library (#494) |
| `sn42:release:v0.6.54` | 42 | RELEASE | 2026-12-16T17:04:58Z | sn42 released v0.6.54 |
| `sn42:scoring_commit:2026-12-16T09:54:51Z` | 42 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn42 commit touches scoring: operator gate override: a verification that failed on the platform's … |
| `sn51:release:lium-protocol-v2.23.0` | 51 | RELEASE | 2026-12-16T17:04:58Z | sn51 released lium-protocol-v2.23.0 |
| `sn51:scoring_commit:2026-12-16T14:19:12Z` | 51 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn51 commit touches scoring: DAH-7708 - [P3] Validator: a registry that did not answer asks to ret… |
| `sn53:release:KVV results — kimi-k3.1-pro (2026-12-16)` | 53 | RELEASE | 2026-12-16T17:04:58Z | sn53 released KVV results — kimi-k3.1-pro (2026-12-16) |
| `sn56:scoring_commit:2026-12-16T08:33:50Z` | 56 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn56 commit touches scoring: Roadmap: compression formats and general tasks in testing (#1552) |
| `sn67:scoring_commit:2026-12-16T08:42:43Z` | 67 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261216.post3 |
| `sn70:scoring_commit:2026-12-16T06:56:46Z` | 70 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn70 commit touches scoring: Mechanism 1 guide: entry is open to every SN70 miner |
| `sn71:scoring_commit:2026-12-16T16:10:37Z` | 71 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn71 commit touches scoring: Fail over throttled ranked Kimi draws between verified provider roster |
| `sn75:release:testnet/step5-92033` | 75 | RELEASE | 2026-12-16T17:04:58Z | sn75 released testnet/step5-92033 |
| `sn94:scoring_commit:2026-12-16T16:39:29Z` | 94 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn94 commit touches scoring: room-kit: unify Genoa+Turin profiles and add standalone enclave verif… |
| `sn132:scoring_commit:2026-12-16T16:20:42Z` | 132 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn132 commit touches scoring: Allow verified rental turnover and preserve vesting for reviewed isol… |
| `sn137:scoring_commit:2026-12-16T16:23:33Z` | 137 | SCORING_COMMIT | 2026-12-16T17:04:58Z | sn137 commit touches scoring: feat(validator): measure the reference head before the candidate |
| `sn2:scoring_commit:2026-12-16T18:21:10Z` | 2 | SCORING_COMMIT | 2026-12-16T23:25:41Z | sn2 commit touches scoring: Merge pull request #7 from DaniLabsAI/dan/operator-validator-update |
| `sn24:release:ms.cpp v1.0.0 — Headless CLI (Apple Sili` | 24 | RELEASE | 2026-12-16T23:25:41Z | sn24 released ms.cpp v1.0.0 — Headless CLI (Apple Silicon M5/M6, RTX 5090, DGX Spark GB10) |
| `sn25:release:v2026.12.16-1126618010` | 25 | RELEASE | 2026-12-16T23:25:41Z | sn25 released v2026.12.16-1126618010 |
| `sn42:release:v0.6.57` | 42 | RELEASE | 2026-12-16T23:25:41Z | sn42 released v0.6.57 |
| `sn42:scoring_commit:2026-12-16T22:07:41Z` | 42 | SCORING_COMMIT | 2026-12-16T23:25:41Z | sn42 commit touches scoring: release 0.6.57: the reference miner sweeps the parts a person moves b… |
| `sn70:release:validator-v0.16.1` | 70 | RELEASE | 2026-12-16T23:25:41Z | sn70 released validator-v0.16.1 |
| `sn71:scoring_commit:2026-12-16T21:55:30Z` | 71 | SCORING_COMMIT | 2026-12-16T23:25:41Z | sn71 commit touches scoring: Pin staged single-turn domain evaluations for eight configurations |
| `sn75:release:testnet/v4/step5-92033` | 75 | RELEASE | 2026-12-16T23:25:41Z | sn75 released testnet/v4/step5-92033 |
| `sn94:scoring_commit:2026-12-16T18:17:41Z` | 94 | SCORING_COMMIT | 2026-12-16T23:25:41Z | sn94 commit touches scoring: verify: check the owner-signed access mode in both guest verifiers |
| `sn132:scoring_commit:2026-12-16T22:06:44Z` | 132 | SCORING_COMMIT | 2026-12-16T23:25:41Z | sn132 commit touches scoring: Admit provisional open miners during bounded, opt-in model launches |
| `sn137:scoring_commit:2026-12-16T17:48:19Z` | 137 | SCORING_COMMIT | 2026-12-16T23:25:41Z | sn137 commit touches scoring: feat(validator): publish a session's prompts from its first verdict |
| `sn54:scoring_commit:2026-12-17T01:50:06Z` | 54 | SCORING_COMMIT | 2026-12-17T03:26:54Z | sn54 commit touches scoring: BioWallet Miner Setup |
| `sn67:scoring_commit:2026-12-17T00:41:09Z` | 67 | SCORING_COMMIT | 2026-12-17T03:26:54Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261217.post0 |
| `sn71:scoring_commit:2026-12-17T03:00:18Z` | 71 | SCORING_COMMIT | 2026-12-17T03:26:54Z | sn71 commit touches scoring: Bind eight evaluation-only workflow rosters to the reviewed SN71 windo |
| `sn111:scoring_commit:2026-12-17T02:57:10Z` | 111 | SCORING_COMMIT | 2026-12-17T03:26:54Z | sn111 commit touches scoring: Fix Qwen validator schema transport |
| `sn132:scoring_commit:2026-12-17T00:09:59Z` | 132 | SCORING_COMMIT | 2026-12-17T03:26:54Z | sn132 commit touches scoring: Verify signed DeepSeek assignments independently of benchmark readines |
| `sn2:scoring_commit:2026-12-17T06:19:53Z` | 2 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn2 commit touches scoring: Credit all verified video duration across model switches |
| `sn25:release:v2026.12.16-1126789500` | 25 | RELEASE | 2026-12-17T10:25:29Z | sn25 released v2026.12.16-1126789500 |
| `sn25:scoring_commit:2026-12-17T06:45:03Z` | 25 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn25 commit touches scoring: protocol, demand: a small-order ed25519 key never verifies where the … |
| `sn28:release:v0.6.14-dev` | 28 | RELEASE | 2026-12-17T10:25:29Z | sn28 released v0.6.14-dev |
| `sn39:scoring_commit:2026-12-16T18:21:02Z` | 39 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn39 commit touches scoring: take each signed addition once and close a day before validators read  |
| `sn42:release:v0.6.60` | 42 | RELEASE | 2026-12-17T10:25:29Z | sn42 released v0.6.60 |
| `sn42:scoring_commit:2026-12-17T09:48:21Z` | 42 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn42 commit touches scoring: release 0.6.60: the reference miner researches, then builds, in two s… |
| `sn51:scoring_commit:2026-12-17T09:06:43Z` | 51 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn51 commit touches scoring: DAH-8407, reduce redundant waits in validator container tests (#2822) |
| `sn67:scoring_commit:2026-12-17T06:30:44Z` | 67 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261217.post2 |
| `sn71:scoring_commit:2026-12-17T08:44:40Z` | 71 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn71 commit touches scoring: Merge pull request #2060 from leadpoet/claude/validator-lag-guidance-… |
| `sn82:scoring_commit:2026-12-17T01:11:56Z` | 82 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn82 commit touches scoring: Add V2.3 scoring rules and runtime 508 compatibility |
| `sn94:scoring_commit:2026-12-17T07:13:13Z` | 94 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn94 commit touches scoring: fix(sandbox): verify /work removal, add root-daemon fallback, and har… |
| `sn108:scoring_commit:2026-12-16T13:16:18Z` | 108 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn108 commit touches scoring: Miner CLI: burn the submission fee (add_stake_burn) instead of sendin… |
| `sn111:scoring_commit:2026-12-17T03:35:42Z` | 111 | SCORING_COMMIT | 2026-12-17T10:25:29Z | sn111 commit touches scoring: Validate reduced stage policy during round creation |
| `sn25:release:v2026.12.17-1127213230` | 25 | RELEASE | 2026-12-17T16:50:12Z | sn25 released v2026.12.17-1127213230 |
| `sn28:release:v0.6.15-dev` | 28 | RELEASE | 2026-12-17T16:50:12Z | sn28 released v0.6.15-dev |
| `sn28:scoring_commit:2026-12-17T12:31:13Z` | 28 | SCORING_COMMIT | 2026-12-17T16:50:12Z | sn28 commit touches scoring: Add AMD SEV-SNP verification of KubeTEE Attestation V2 endpoints (#506 |
| `sn42:release:v0.6.61` | 42 | RELEASE | 2026-12-17T16:50:12Z | sn42 released v0.6.61 |
| `sn51:release:executor-v1.219` | 51 | RELEASE | 2026-12-17T16:50:12Z | sn51 released executor-v1.219 |
| `sn51:scoring_commit:2026-12-17T13:27:00Z` | 51 | SCORING_COMMIT | 2026-12-17T16:50:12Z | sn51 commit touches scoring: DAH-8287 - [P4] Validator: fail a create at once when the host Docker… |
| `sn67:scoring_commit:2026-12-17T08:40:06Z` | 67 | SCORING_COMMIT | 2026-12-17T16:50:12Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261217.post3 |
| `sn71:scoring_commit:2026-12-17T16:09:42Z` | 71 | SCORING_COMMIT | 2026-12-17T16:50:12Z | sn71 commit touches scoring: Register 90 isolated sales workflow evaluation blocks for native SN71… |
| `sn75:release:testnet/v5/step7-92035` | 75 | RELEASE | 2026-12-17T16:50:12Z | sn75 released testnet/v5/step7-92035 |
| `sn76:release:External Nitro Host Kit 0.0.19.2 (78e4ea` | 76 | RELEASE | 2026-12-17T16:50:12Z | sn76 released External Nitro Host Kit 0.0.19.2 (78e4ea5d2308, E2BIG stdin-handoff) |
| `sn81:scoring_commit:2026-12-17T13:03:48Z` | 81 | SCORING_COMMIT | 2026-12-17T16:50:12Z | sn81 commit touches scoring: feat(models): one model registry for every task (#771) |
| `sn132:scoring_commit:2026-12-17T16:41:22Z` | 132 | SCORING_COMMIT | 2026-12-17T16:50:12Z | sn132 commit touches scoring: Pause existing challenges while readmitted miners await the first gat… |
| `sn2:scoring_commit:2026-12-17T19:36:20Z` | 2 | SCORING_COMMIT | 2026-12-17T21:10:11Z | sn2 commit touches scoring: Merge pull request #12 from DaniLabsAI/fix/verify-pruned-epochs |
| `sn37:scoring_commit:2026-12-17T17:28:37Z` | 37 | SCORING_COMMIT | 2026-12-17T21:10:11Z | sn37 commit touches scoring: Raise the miner's catalog bounds to 4,096 admissions in 4 MiB (#56) |
| `sn71:scoring_commit:2026-12-17T19:24:51Z` | 71 | SCORING_COMMIT | 2026-12-17T21:10:11Z | sn71 commit touches scoring: Register 20 bounded workflow repair batches on existing SN71 evaluati… |
| `sn82:scoring_commit:2026-12-17T19:18:19Z` | 82 | SCORING_COMMIT | 2026-12-17T21:10:11Z | sn82 commit touches scoring: Keep forecast polling independent of scoring and maintenance |
| `sn120:scoring_commit:2026-12-17T19:44:41Z` | 120 | SCORING_COMMIT | 2026-12-17T21:10:11Z | sn120 commit touches scoring: cleanup: remove legacy pre-v2 eval, bench, priors, miner and dashboar… |
| `sn137:scoring_commit:2026-12-17T21:01:31Z` | 137 | SCORING_COMMIT | 2026-12-17T21:10:11Z | sn137 commit touches scoring: feat(validator): keep a failed job's logs in private storage |
| `sn94:scoring_commit:2026-12-17T23:28:03Z` | 94 | SCORING_COMMIT | 2026-12-18T00:53:06Z | sn94 commit touches scoring: fix(security): harden stdlib Draft 2020-12 schema validation, abort_w… |
| `sn28:release:v0.6.16` | 28 | RELEASE | 2026-12-18T06:29:18Z | sn28 released v0.6.16 |
| `sn67:scoring_commit:2026-12-18T05:31:26Z` | 67 | SCORING_COMMIT | 2026-12-18T06:29:18Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261218.post1 |
| `sn71:scoring_commit:2026-12-18T04:41:45Z` | 71 | SCORING_COMMIT | 2026-12-18T06:29:18Z | sn71 commit touches scoring: Register separate Mini output and reasoning evaluations and verify th… |
| `sn28:scoring_commit:2026-12-18T10:31:50Z` | 28 | SCORING_COMMIT | 2026-12-18T13:27:15Z | sn28 commit touches scoring: Accept registry-leased NEAR compose versions during key verification … |
| `sn51:scoring_commit:2026-12-18T13:12:30Z` | 51 | SCORING_COMMIT | 2026-12-18T13:27:15Z | sn51 commit touches scoring: DAH-8406, send and verify a single manual telemetry report (#2832) |
| `sn67:scoring_commit:2026-12-18T09:32:58Z` | 67 | SCORING_COMMIT | 2026-12-18T13:27:15Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261218.post6 |
| `sn71:scoring_commit:2026-12-18T12:26:15Z` | 71 | SCORING_COMMIT | 2026-12-18T13:27:15Z | sn71 commit touches scoring: Record the verified finalized-event reader from committed source |
| `sn137:scoring_commit:2026-12-18T11:50:12Z` | 137 | SCORING_COMMIT | 2026-12-18T13:27:15Z | sn137 commit touches scoring: feat(evaluation): draw conversations, questions and agent traces, and… |
| `sn3:scoring_commit:2026-12-18T14:49:11Z` | 3 | SCORING_COMMIT | 2026-12-18T18:20:28Z | sn3 commit touches scoring: Add 2K Math-Verify scores and use them for benchmark ranking |
| `sn28:release:v0.6.17` | 28 | RELEASE | 2026-12-18T18:20:28Z | sn28 released v0.6.17 |
| `sn28:scoring_commit:2026-12-18T14:14:06Z` | 28 | SCORING_COMMIT | 2026-12-18T18:20:28Z | sn28 commit touches scoring: Add four Chutes TEE models to the verified target list (#520) |
| `sn42:release:v0.6.62` | 42 | RELEASE | 2026-12-18T18:20:28Z | sn42 released v0.6.62 |
| `sn42:scoring_commit:2026-12-18T16:30:48Z` | 42 | SCORING_COMMIT | 2026-12-18T18:20:28Z | sn42 commit touches scoring: release 0.6.62: the reference miner can fail over between model provi… |
| `sn51:release:lium-protocol-v2.24.0` | 51 | RELEASE | 2026-12-18T18:20:28Z | sn51 released lium-protocol-v2.24.0 |
| `sn51:scoring_commit:2026-12-18T15:05:09Z` | 51 | SCORING_COMMIT | 2026-12-18T18:20:28Z | sn51 commit touches scoring: DAH-8279 - [P4] Validator reports a pulled image's layers and size so… |
| `sn71:scoring_commit:2026-12-18T16:12:46Z` | 71 | SCORING_COMMIT | 2026-12-18T18:20:28Z | sn71 commit touches scoring: Merge pull request #2094 from leadpoet/claude/p8-grader-audit-rescore |
| `sn137:scoring_commit:2026-12-18T17:02:14Z` | 137 | SCORING_COMMIT | 2026-12-18T18:20:28Z | sn137 commit touches scoring: feat(validator): rent from one GPU provider, chosen by GPU_PROVIDER |
| `sn28:release:v0.6.18` | 28 | RELEASE | 2026-12-18T22:16:50Z | sn28 released v0.6.18 |
| `sn137:scoring_commit:2026-12-18T18:28:09Z` | 137 | SCORING_COMMIT | 2026-12-18T22:16:50Z | sn137 commit touches scoring: feat(evaluation): cap each source file at its share of a pool's prompt |
| `sn25:release:v2026.12.18-1128403250` | 25 | RELEASE | 2026-12-19T01:29:40Z | sn25 released v2026.12.18-1128403250 |
| `sn132:scoring_commit:2026-12-19T01:26:17Z` | 132 | SCORING_COMMIT | 2026-12-19T01:29:40Z | sn132 commit touches scoring: Validate customer parameters before dispatch and corroborate input re… |
| `sn25:release:v2026.12.18-1128571400` | 25 | RELEASE | 2026-12-19T07:01:21Z | sn25 released v2026.12.18-1128571400 |
| `sn25:scoring_commit:2026-12-19T05:42:51Z` | 25 | SCORING_COMMIT | 2026-12-19T07:01:21Z | sn25 commit touches scoring: Merge fix/sn-wallet-challenge-bound-1218: the miner's legacy network … |
| `sn71:scoring_commit:2026-12-19T05:51:43Z` | 71 | SCORING_COMMIT | 2026-12-19T07:01:21Z | sn71 commit touches scoring: Merge pull request #2102 from leadpoet/codex/intellect-4-evaluation-13 |
| `sn61:release:4.12.3` | 61 | RELEASE | 2026-12-19T13:08:11Z | sn61 released 4.12.3 |
| `sn61:scoring_commit:2026-12-19T12:38:16Z` | 61 | SCORING_COMMIT | 2026-12-19T13:08:11Z | sn61 commit touches scoring: Merge remote-tracking branch 'origin/dev' into challenge/agd-1 |
| `sn132:scoring_commit:2026-12-19T08:11:38Z` | 132 | SCORING_COMMIT | 2026-12-19T13:08:11Z | sn132 commit touches scoring: Hub: accept DeepSeek 1214 miners reporting up to 1M context |
| `sn25:release:v2026.12.19-1128867900` | 25 | RELEASE | 2026-12-19T17:46:27Z | sn25 released v2026.12.19-1128867900 |
| `sn71:scoring_commit:2026-12-19T14:59:07Z` | 71 | SCORING_COMMIT | 2026-12-19T17:46:27Z | sn71 commit touches scoring: Merge pull request #2104 from leadpoet/claude/public-miners-paid-walk |
| `sn81:scoring_commit:2026-12-19T16:37:33Z` | 81 | SCORING_COMMIT | 2026-12-19T17:46:27Z | sn81 commit touches scoring: Qwen4-35B-A3B on its own software stack, audited on the miner's routi… |
| `sn132:scoring_commit:2026-12-19T20:31:27Z` | 132 | SCORING_COMMIT | 2026-12-19T20:36:57Z | sn132 commit touches scoring: Show fully rolled out connector versions separately from the reward m… |
| `sn12:release:validator-staging-2026-12-19-50548791863` | 12 | RELEASE | 2026-12-19T23:36:21Z | sn12 released validator-staging-2026-12-19-50548791863-640-1: fix: accept 2 MiB chain messages in validator turbobt (#900) |
| `sn12:scoring_commit:2026-12-19T22:36:14Z` | 12 | SCORING_COMMIT | 2026-12-19T23:36:21Z | sn12 commit touches scoring: fix: accept 2 MiB chain messages in validator turbobt (#900) |
| `sn132:scoring_commit:2026-12-19T22:29:49Z` | 132 | SCORING_COMMIT | 2026-12-19T23:36:21Z | sn132 commit touches scoring: Validate stop sequences and explain dispatch health, qualification an… |
| `sn21:release:SN21 training data v9 (windows 2026-10-1` | 21 | RELEASE | 2026-12-20T08:39:37Z | sn21 released SN21 training data v9 (windows 2026-10-19 to 2026-11-01) |
| `sn71:scoring_commit:2026-12-20T04:00:37Z` | 71 | SCORING_COMMIT | 2026-12-20T08:39:37Z | sn71 commit touches scoring: Merge pull request #2109 from leadpoet/claude/register-glimmer-tasks |
| `sn129:scoring_commit:2026-12-20T03:44:10Z` | 129 | SCORING_COMMIT | 2026-12-20T08:39:37Z | sn129 commit touches scoring: Score pages by their components when the grading lists them, and add … |
| `sn56:scoring_commit:2026-12-20T12:57:32Z` | 56 | SCORING_COMMIT | 2026-12-20T14:54:02Z | sn56 commit touches scoring: Roadmap: Affine model compression task (#1558) |
| `sn71:scoring_commit:2026-12-20T11:11:31Z` | 71 | SCORING_COMMIT | 2026-12-20T14:54:02Z | sn71 commit touches scoring: Pin both independently verified vault receipts and reject dummy signa… |
| `sn116:scoring_commit:2026-12-20T11:14:50Z` | 116 | SCORING_COMMIT | 2026-12-20T14:54:02Z | sn116 commit touches scoring: Dual-Rail fees, miner side: signer gamma_spend op, submitter auto-pre… |
| `sn28:release:v0.6.19-dev` | 28 | RELEASE | 2026-12-20T19:16:20Z | sn28 released v0.6.19-dev |
| `sn28:scoring_commit:2026-12-20T18:53:07Z` | 28 | SCORING_COMMIT | 2026-12-20T19:16:20Z | sn28 commit touches scoring: Add a Bedrock Runtime setup checklist for new miners (#536) |
| `sn90:release:v1.7.1` | 90 | RELEASE | 2026-12-20T19:16:20Z | sn90 released v1.7.1 |
| `sn90:scoring_commit:2026-12-20T18:27:17Z` | 90 | SCORING_COMMIT | 2026-12-20T19:16:20Z | sn90 commit touches scoring: release(validator): v1.7.1: dashboard names the average rule (#69) |
| `sn25:release:v2026.12.20-1129941130` | 25 | RELEASE | 2026-12-20T22:39:22Z | sn25 released v2026.12.20-1129941130 |
| `sn71:scoring_commit:2026-12-20T20:03:38Z` | 71 | SCORING_COMMIT | 2026-12-20T22:39:22Z | sn71 commit touches scoring: Validate each predecessor ID and check the expanded roster in PostgreS |
| `sn90:scoring_commit:2026-12-20T19:39:59Z` | 90 | SCORING_COMMIT | 2026-12-20T22:39:22Z | sn90 commit touches scoring: docs(tokenomics): name no miner operator in the corporate structure (… |
| `sn8:scoring_commit:2026-12-20T07:14:57Z` | 8 | SCORING_COMMIT | 2026-12-21T01:36:10Z | sn8 commit touches scoring: Read miners' burns on the collateral node first, and on the archive n… |
| `sn51:scoring_commit:2026-12-21T01:10:11Z` | 51 | SCORING_COMMIT | 2026-12-21T01:36:10Z | sn51 commit touches scoring: DAH-8464: validator keeps saved check measurements across a restart (… |
| `sn56:scoring_commit:2026-12-21T01:17:32Z` | 56 | SCORING_COMMIT | 2026-12-21T01:36:10Z | sn56 commit touches scoring: Boss round: release the next task 10 min into an evaluation; cancel t… |
| `sn132:scoring_commit:2026-12-21T01:34:14Z` | 132 | SCORING_COMMIT | 2026-12-21T01:36:10Z | sn132 commit touches scoring: Open verified DeepSeek traffic and start a seven-day Open roster laun… |
| `sn51:scoring_commit:2026-12-21T05:50:05Z` | 51 | SCORING_COMMIT | 2026-12-21T07:57:14Z | sn51 commit touches scoring: Validator: log the task time left as each all-cards proof starts (#285 |
| `sn56:scoring_commit:2026-12-21T07:15:47Z` | 56 | SCORING_COMMIT | 2026-12-21T07:57:14Z | sn56 commit touches scoring: Roadmap: Affine compression task to testing (#1565) |
| `sn70:release:validator-v0.16.2` | 70 | RELEASE | 2026-12-21T07:57:14Z | sn70 released validator-v0.16.2 |
| `sn70:scoring_commit:2026-12-21T03:41:41Z` | 70 | SCORING_COMMIT | 2026-12-21T07:57:14Z | sn70 commit touches scoring: v0.16.2: version bump (miner image + validators: cold-start fix, #261) |
| `sn71:scoring_commit:2026-12-21T05:35:23Z` | 71 | SCORING_COMMIT | 2026-12-21T07:57:14Z | sn71 commit touches scoring: Verify installed Astra size references separately on migration recheck |
| `sn28:release:v0.6.20-dev` | 28 | RELEASE | 2026-12-21T17:51:27Z | sn28 released v0.6.20-dev |
| `sn28:scoring_commit:2026-12-21T16:37:46Z` | 28 | SCORING_COMMIT | 2026-12-21T17:51:27Z | sn28 commit touches scoring: Validate Bedrock stream usage and share SSE framing and JSON rewritin… |
| `sn42:release:v0.6.64` | 42 | RELEASE | 2026-12-21T17:51:27Z | sn42 released v0.6.64 |
| `sn42:scoring_commit:2026-12-21T08:16:49Z` | 42 | SCORING_COMMIT | 2026-12-21T17:51:27Z | sn42 commit touches scoring: validator: a shadow spot check after the gate, a log of the readings … |
| `sn51:release:executor-v1.220` | 51 | RELEASE | 2026-12-21T17:51:27Z | sn51 released executor-v1.220 |
| `sn51:scoring_commit:2026-12-21T13:28:36Z` | 51 | SCORING_COMMIT | 2026-12-21T17:51:27Z | sn51 commit touches scoring: DAH-8406, register verified executor identities for manual telemetry … |
| `sn56:scoring_commit:2026-12-21T10:51:10Z` | 56 | SCORING_COMMIT | 2026-12-21T17:51:27Z | sn56 commit touches scoring: Miner docs: images are built without a GPU (#1570) |
| `sn67:scoring_commit:2026-12-21T07:33:32Z` | 67 | SCORING_COMMIT | 2026-12-21T17:51:27Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261221.post2 |
| `sn71:scoring_commit:2026-12-21T08:42:44Z` | 71 | SCORING_COMMIT | 2026-12-21T17:51:27Z | sn71 commit touches scoring: Gate Sales 1000 pilot remainder on 30 verified opening pairs |
| `sn81:scoring_commit:2026-12-20T21:03:14Z` | 81 | SCORING_COMMIT | 2026-12-21T17:51:27Z | sn81 commit touches scoring: fix(customer-env): the reward host clients present their client certi… |
| `sn91:scoring_commit:2026-12-21T10:12:28Z` | 91 | SCORING_COMMIT | 2026-12-21T17:51:27Z | sn91 commit touches scoring: feat(scoreboard): shareable links to the MASE and CRPS views (#1104) |
| `sn28:release:v0.6.20` | 28 | RELEASE | 2026-12-22T00:26:08Z | sn28 released v0.6.20 |
| `sn51:scoring_commit:2026-12-21T18:04:04Z` | 51 | SCORING_COMMIT | 2026-12-22T00:26:08Z | sn51 commit touches scoring: DAH-8083 - [P1] Validator: refuse a re-anchor onto a placeholder or a… |
| `sn71:scoring_commit:2026-12-21T18:34:29Z` | 71 | SCORING_COMMIT | 2026-12-22T00:26:08Z | sn71 commit touches scoring: Enable only the remaining twenty synthetic controls after six verifie… |
| `sn81:scoring_commit:2026-12-21T17:33:43Z` | 81 | SCORING_COMMIT | 2026-12-22T00:26:08Z | sn81 commit touches scoring: docs(validating): weight-only is the only validator mode |
| `sn82:scoring_commit:2026-12-21T20:46:17Z` | 82 | SCORING_COMMIT | 2026-12-22T00:26:08Z | sn82 commit touches scoring: Merge pull request #34 from Vora-Inc/release/scoring-reporting-2026122 |
| `sn90:release:v1.7.2` | 90 | RELEASE | 2026-12-22T00:26:08Z | sn90 released v1.7.2 |
| `sn90:scoring_commit:2026-12-21T22:42:36Z` | 90 | SCORING_COMMIT | 2026-12-22T00:26:08Z | sn90 commit touches scoring: release(validator): v1.7.2: bittensor 11.3.16 and bittensor-core 0.1.… |
| `sn8:scoring_commit:2026-12-22T02:57:30Z` | 8 | SCORING_COMMIT | 2026-12-22T06:57:52Z | sn8 commit touches scoring: Update Miner Cap (#1023) |
| `sn51:release:executor-v1.221` | 51 | RELEASE | 2026-12-22T06:57:52Z | sn51 released executor-v1.221 |
| `sn51:scoring_commit:2026-12-22T06:40:35Z` | 51 | SCORING_COMMIT | 2026-12-22T06:57:52Z | sn51 commit touches scoring: DAH-8593, validator: Secure floor is 0.8x Default Job earnings, Spot … |
| `sn56:scoring_commit:2026-12-22T02:02:02Z` | 56 | SCORING_COMMIT | 2026-12-22T06:57:52Z | sn56 commit touches scoring: Roadmap: link the Affine task prize PR (#1578) |
| `sn71:scoring_commit:2026-12-22T03:03:21Z` | 71 | SCORING_COMMIT | 2026-12-22T06:57:52Z | sn71 commit touches scoring: Validate facility source packets against assigned requests in every sl |
| `sn132:scoring_commit:2026-12-22T01:15:20Z` | 132 | SCORING_COMMIT | 2026-12-22T06:57:52Z | sn132 commit touches scoring: Protect active GPU proofs and Open-to-ZDR challenges; corroborate sha… |
| `sn51:release:executor-v1.223` | 51 | RELEASE | 2026-12-22T14:56:30Z | sn51 released executor-v1.223 |
| `sn51:scoring_commit:2026-12-22T11:11:16Z` | 51 | SCORING_COMMIT | 2026-12-22T14:56:30Z | sn51 commit touches scoring: DAH-8556 - [P4] Validator: idle disk write also measures sustained wr… |
| `sn56:scoring_commit:2026-12-22T08:32:37Z` | 56 | SCORING_COMMIT | 2026-12-22T14:56:30Z | sn56 commit touches scoring: Release tournament task data once the winner is recorded (#1581) |
| `sn61:release:4.12.4` | 61 | RELEASE | 2026-12-22T14:56:30Z | sn61 released 4.12.4 |
| `sn61:scoring_commit:2026-12-22T07:32:38Z` | 61 | SCORING_COMMIT | 2026-12-22T14:56:30Z | sn61 commit touches scoring: fix: update volume path for ag_detection_v1 challenge |
| `sn67:scoring_commit:2026-12-22T07:44:02Z` | 67 | SCORING_COMMIT | 2026-12-22T14:56:30Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261222.post3 |
| `sn71:scoring_commit:2026-12-22T08:14:56Z` | 71 | SCORING_COMMIT | 2026-12-22T14:56:30Z | sn71 commit touches scoring: Verify optional roster inventory, collector, reader and vault agreemen |
| `sn75:scoring_commit:2026-12-21T08:22:10Z` | 75 | SCORING_COMMIT | 2026-12-22T14:56:30Z | sn75 commit touches scoring: fix(runtime): compute-scoring authority falls back to the legacy acco… |
| `sn81:scoring_commit:2026-12-22T03:25:14Z` | 81 | SCORING_COMMIT | 2026-12-22T14:56:30Z | sn81 commit touches scoring: perf(eval): score a customer env's replies a few at a time |
| `sn103:release:Terza miner 0.2.0` | 103 | RELEASE | 2026-12-22T14:56:30Z | sn103 released Terza miner 0.2.0 |
| `sn103:scoring_commit:2026-12-22T10:45:43Z` | 103 | SCORING_COMMIT | 2026-12-22T14:56:30Z | sn103 commit touches scoring: Terza miner 0.2.0 |
| `sn142:scoring_commit:2026-12-22T09:05:19Z` | 142 | SCORING_COMMIT | 2026-12-22T14:56:30Z | sn142 commit touches scoring: feat(sdk,worker): make Modal validate optional and cap per-hotkey gat… |
| `sn28:release:v0.6.21` | 28 | RELEASE | 2026-12-22T20:49:27Z | sn28 released v0.6.21 |
| `sn28:scoring_commit:2026-12-22T18:22:01Z` | 28 | SCORING_COMMIT | 2026-12-22T20:49:27Z | sn28 commit touches scoring: Render Phala's managed init script into the miner compose (#545) |
| `sn41:scoring_commit:2026-12-22T17:46:17Z` | 41 | SCORING_COMMIT | 2026-12-22T20:49:27Z | sn41 commit touches scoring: Merge pull request #75 from corvxai/market-scoring-v3 |
| `sn51:release:watchtower-v1.2.6` | 51 | RELEASE | 2026-12-22T20:49:27Z | sn51 released watchtower-v1.2.6 |
| `sn51:scoring_commit:2026-12-22T16:18:36Z` | 51 | SCORING_COMMIT | 2026-12-22T20:49:27Z | sn51 commit touches scoring: DAH-6590 release builds check validator messages against the release … |
| `sn76:release:External Nitro host kit 0.0.19.4 (b604c8` | 76 | RELEASE | 2026-12-22T20:49:27Z | sn76 released External Nitro host kit 0.0.19.4 (b604c8740b00) |
| `sn76:scoring_commit:2026-12-22T18:02:07Z` | 76 | SCORING_COMMIT | 2026-12-22T20:49:27Z | sn76 commit touches scoring: Add Nitro idle autoscaler.py alongside 0.0.19.4 protected miner manife |
| `sn137:scoring_commit:2026-12-22T15:34:25Z` | 137 | SCORING_COMMIT | 2026-12-22T20:49:27Z | sn137 commit touches scoring: feat(scoring): score acceptance divided by a step cost table, open th… |
| `sn28:readme_task_diff:43fdb9ea95a854d4` | 28 | README_TASK_DIFF | 2026-12-16T06:03:29Z | sn28 README task/scoring sections changed |
| `sn116:readme_task_diff:fb097ddfbbf5035c` | 116 | README_TASK_DIFF | 2026-12-16T06:03:29Z | sn116 README task/scoring sections changed |
| `sn137:readme_task_diff:112e14e306bbb517` | 137 | README_TASK_DIFF | 2026-12-16T06:03:29Z | sn137 README task/scoring sections changed |
| `sn42:readme_task_diff:de61778d247149fa` | 42 | README_TASK_DIFF | 2026-12-16T17:04:58Z | sn42 README task/scoring sections changed |
| `sn137:readme_task_diff:6fb1414a5647fd93` | 137 | README_TASK_DIFF | 2026-12-16T17:04:58Z | sn137 README task/scoring sections changed |
| `sn54:readme_task_diff:f10d70a0c3d0a97b` | 54 | README_TASK_DIFF | 2026-12-17T03:26:54Z | sn54 README task/scoring sections changed |
| `sn39:readme_task_diff:45750083ed811b5c` | 39 | README_TASK_DIFF | 2026-12-17T10:25:29Z | sn39 README task/scoring sections changed |
| `sn42:readme_task_diff:92ea976b129853b1` | 42 | README_TASK_DIFF | 2026-12-17T10:25:29Z | sn42 README task/scoring sections changed |
| `sn67:readme_task_diff:168ae8d94fe8ae33` | 67 | README_TASK_DIFF | 2026-12-17T10:25:29Z | sn67 README task/scoring sections changed |
| `sn82:readme_task_diff:1e54e11d2ffe48f1` | 82 | README_TASK_DIFF | 2026-12-17T10:25:29Z | sn82 README task/scoring sections changed |
| `sn130:readme_task_diff:93071e072c3488a6` | 130 | README_TASK_DIFF | 2026-12-17T10:25:29Z | sn130 README task/scoring sections changed |
| `sn28:readme_task_diff:f397cdd49f0c8263` | 28 | README_TASK_DIFF | 2026-12-17T16:50:12Z | sn28 README task/scoring sections changed |
| `sn82:readme_task_diff:4ec7f57de54c8777` | 82 | README_TASK_DIFF | 2026-12-17T21:10:11Z | sn82 README task/scoring sections changed |
| `sn137:readme_task_diff:7264bd21d94b9d3f` | 137 | README_TASK_DIFF | 2026-12-17T21:10:11Z | sn137 README task/scoring sections changed |
| `sn37:readme_task_diff:215d6ac7af33afe1` | 37 | README_TASK_DIFF | 2026-12-18T00:53:06Z | sn37 README task/scoring sections changed |
| `sn37:readme_task_diff:4eb97f0acb13d967` | 37 | README_TASK_DIFF | 2026-12-18T18:20:28Z | sn37 README task/scoring sections changed |
| `sn42:readme_task_diff:d9691c1779cf1821` | 42 | README_TASK_DIFF | 2026-12-18T18:20:28Z | sn42 README task/scoring sections changed |
| `sn121:readme_task_diff:4e3fd9abeaffebe3` | 121 | README_TASK_DIFF | 2026-12-18T18:20:28Z | sn121 README task/scoring sections changed |
| `sn137:readme_task_diff:1b04f81bbaac63be` | 137 | README_TASK_DIFF | 2026-12-18T18:20:28Z | sn137 README task/scoring sections changed |
| `sn37:readme_task_diff:3c87eb8eeace59dd` | 37 | README_TASK_DIFF | 2026-12-19T01:29:40Z | sn37 README task/scoring sections changed |
| `sn90:readme_task_diff:ff661e9d7930c0ac` | 90 | README_TASK_DIFF | 2026-12-19T13:08:11Z | sn90 README task/scoring sections changed |
| `sn116:readme_task_diff:4b7f367a9276ec4a` | 116 | README_TASK_DIFF | 2026-12-19T20:36:57Z | sn116 README task/scoring sections changed |
| `sn116:readme_task_diff:b041ebc0af93acf3` | 116 | README_TASK_DIFF | 2026-12-19T23:36:21Z | sn116 README task/scoring sections changed |
| `sn116:readme_task_diff:ecce92b9785d15d8` | 116 | README_TASK_DIFF | 2026-12-20T14:54:02Z | sn116 README task/scoring sections changed |
| `sn28:readme_task_diff:2f1aa9c60bdd6fcf` | 28 | README_TASK_DIFF | 2026-12-20T19:16:20Z | sn28 README task/scoring sections changed |
| `sn91:readme_task_diff:5797517eb10827bf` | 91 | README_TASK_DIFF | 2026-12-21T17:51:27Z | sn91 README task/scoring sections changed |
| `sn91:readme_task_diff:c67a385728f55cff` | 91 | README_TASK_DIFF | 2026-12-22T14:56:30Z | sn91 README task/scoring sections changed |
| `sn41:readme_task_diff:6cab0f82b58b241b` | 41 | README_TASK_DIFF | 2026-12-22T20:49:27Z | sn41 README task/scoring sections changed |

## RESOLVED IN THIS WINDOW

_none_
