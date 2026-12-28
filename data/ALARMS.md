# ALARMS - generated 2026-12-28T17:04:26Z, block 9822751

window: first_seen in [2026-12-28T15:49:55Z, 2026-12-28T17:04:55Z)  (60 min interval + 15 min overlap)

Report ONLY the rows under NEW SINCE LAST RUN. Rows under STILL OPEN were
already reported in an earlier window and must not be re-alarmed.

## NEW SINCE LAST RUN

| event_id | netuid | class | severity | first_seen_utc | one_line |
|---|---|---|---|---|---|
| `sn93:burn_drop:0.020` | 93 | BURN_DROP | P0 | 2026-12-28T17:04:55Z | sn93 burn fell 1.000 -> 0.020 - miners can earn again |
| `sn21:scoring_commit:2026-12-28T13:39:14Z` | 21 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn21 commit touches scoring: docs(rewards): the operator-run miners are UIDs 56, 57 and 221 |
| `sn25:scoring_commit:2026-12-28T09:47:33Z` | 25 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn25 commit touches scoring: The validator's authentication and proof tests wait for what they chec |
| `sn42:scoring_commit:2026-12-28T16:44:15Z` | 42 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn42 commit touches scoring: docs: miner docs and reference prompts for Watt language 0.35 and the… |
| `sn51:release:miner-v1.014` | 51 | RELEASE | P1 | 2026-12-28T17:04:55Z | sn51 released miner-v1.014 |
| `sn51:scoring_commit:2026-12-28T08:27:25Z` | 51 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn51 commit touches scoring: DAH-9023 - [P2] Validator: a good node keeps its score, its result an… |
| `sn56:scoring_commit:2026-12-28T10:25:43Z` | 56 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn56 commit touches scoring: Miner docs: current validator hotkey (#1590) |
| `sn67:scoring_commit:2026-12-28T02:27:42Z` | 67 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261228.post2 |
| `sn71:scoring_commit:2026-12-28T16:28:11Z` | 71 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn71 commit touches scoring: Bind 1252 to its original batch and verify private requests behind th… |
| `sn76:release:v0.0.9 — Non-fatal verifying progress he` | 76 | RELEASE | P1 | 2026-12-28T17:04:55Z | sn76 released v0.0.9 — Non-fatal verifying progress heartbeats |
| `sn76:scoring_commit:2026-12-28T16:48:45Z` | 76 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn76 commit touches scoring: release: v0.0.9 — make renew=False verifying progress heartbeats retr… |
| `sn81:scoring_commit:2026-12-28T14:15:35Z` | 81 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn81 commit touches scoring: fix(market): one engine counts once, whatever its keys; the base task… |
| `sn90:scoring_commit:2026-12-28T12:21:03Z` | 90 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn90 commit touches scoring: docs: correct the validator, release and attestation texts (#94) |
| `sn91:scoring_commit:2026-12-28T11:19:38Z` | 91 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn91 commit touches scoring: scoring: treat near-zero-target channels as zero-target (owner 2026-1… |
| `sn97:scoring_commit:2026-12-28T15:32:12Z` | 97 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn97 commit touches scoring: feat(web): a Models page; benchmark scores show their run-to-run sprea |
| `sn116:scoring_commit:2026-12-28T12:08:23Z` | 116 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn116 commit touches scoring: Tests: acceptance tests for the three new challenges |
| `sn120:scoring_commit:2026-12-28T14:04:59Z` | 120 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn120 commit touches scoring: SN120 sync: exclude withdrawn (quality-rejected) tasks from new round… |
| `sn129:scoring_commit:2026-12-28T10:34:17Z` | 129 | SCORING_COMMIT | P1 | 2026-12-28T17:04:55Z | sn129 commit touches scoring: Score schema extraction with the pinned ExtractBench code |
| `sn116:readme_task_diff:8ce441653689211c` | 116 | README_TASK_DIFF | P2 | 2026-12-28T17:04:55Z | sn116 README task/scoring sections changed |

### detail

- **`sn93:burn_drop:0.020`** - sn93 burn fell 1.000 -> 0.020 - miners can earn again
  - This subnet paid miners nothing and now pays. Worth a look before the field fills up.
- **`sn21:scoring_commit:2026-12-28T13:39:14Z`** - sn21 commit touches scoring: docs(rewards): the operator-run miners are UIDs 56, 57 and 221
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn25:scoring_commit:2026-12-28T09:47:33Z`** - sn25 commit touches scoring: The validator's authentication and proof tests wait for what they chec
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn42:scoring_commit:2026-12-28T16:44:15Z`** - sn42 commit touches scoring: docs: miner docs and reference prompts for Watt language 0.35 and the…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn51:release:miner-v1.014`** - sn51 released miner-v1.014
  - published 2026-12-28T10:31:39Z (was executor-v1.234)
- **`sn51:scoring_commit:2026-12-28T08:27:25Z`** - sn51 commit touches scoring: DAH-9023 - [P2] Validator: a good node keeps its score, its result an…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn56:scoring_commit:2026-12-28T10:25:43Z`** - sn56 commit touches scoring: Miner docs: current validator hotkey (#1590)
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn67:scoring_commit:2026-12-28T02:27:42Z`** - sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261228.post2
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn71:scoring_commit:2026-12-28T16:28:11Z`** - sn71 commit touches scoring: Bind 1252 to its original batch and verify private requests behind th…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn76:release:v0.0.9 — Non-fatal verifying progress he`** - sn76 released v0.0.9 — Non-fatal verifying progress heartbeats
  - published 2026-12-28T16:48:49Z (was ormas-subnet v0.0.8)
- **`sn76:scoring_commit:2026-12-28T16:48:45Z`** - sn76 commit touches scoring: release: v0.0.9 — make renew=False verifying progress heartbeats retr…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn81:scoring_commit:2026-12-28T14:15:35Z`** - sn81 commit touches scoring: fix(market): one engine counts once, whatever its keys; the base task…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn90:scoring_commit:2026-12-28T12:21:03Z`** - sn90 commit touches scoring: docs: correct the validator, release and attestation texts (#94)
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn91:scoring_commit:2026-12-28T11:19:38Z`** - sn91 commit touches scoring: scoring: treat near-zero-target channels as zero-target (owner 2026-1…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn97:scoring_commit:2026-12-28T15:32:12Z`** - sn97 commit touches scoring: feat(web): a Models page; benchmark scores show their run-to-run sprea
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn116:scoring_commit:2026-12-28T12:08:23Z`** - sn116 commit touches scoring: Tests: acceptance tests for the three new challenges
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn120:scoring_commit:2026-12-28T14:04:59Z`** - sn120 commit touches scoring: SN120 sync: exclude withdrawn (quality-rejected) tasks from new round…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn129:scoring_commit:2026-12-28T10:34:17Z`** - sn129 commit touches scoring: Score schema extraction with the pinned ExtractBench code
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn116:readme_task_diff:8ce441653689211c`** - sn116 README task/scoring sections changed
  - Only the task-describing headings are hashed, so badge and typo edits do not trigger this.

## STILL OPEN (already reported - do not re-alarm)

| event_id | netuid | class | first_seen_utc | one_line |
|---|---|---|---|---|
| `sn142:new_subnet:b9772584` | 142 | NEW_SUBNET | 2026-12-21T17:51:27Z | NEW SUBNET sn142 "glagolitic_izhe" first seen |
| `sn126:burn_drop:0.900` | 126 | BURN_DROP | 2026-12-22T06:57:52Z | sn126 burn fell 1.000 -> 0.900 - miners can earn again |
| `sn46:burn_drop:0.593` | 46 | BURN_DROP | 2026-12-22T14:56:30Z | sn46 burn fell 0.999 -> 0.593 - miners can earn again |
| `sn71:burn_drop:0.967` | 71 | BURN_DROP | 2026-12-22T14:56:30Z | sn71 burn fell 0.998 -> 0.967 - miners can earn again |
| `sn140:burn_drop:0.637` | 140 | BURN_DROP | 2026-12-22T14:56:30Z | sn140 burn fell 1.000 -> 0.637 - miners can earn again |
| `sn71:burn_drop:0.880` | 71 | BURN_DROP | 2026-12-23T15:15:11Z | sn71 burn fell 1.000 -> 0.880 - miners can earn again |
| `sn143:new_subnet:b9791136` | 143 | NEW_SUBNET | 2026-12-24T07:41:51Z | NEW SUBNET sn143 "glagolitic_initial_izhe" first seen |
| `sn76:burn_drop:0.665` | 76 | BURN_DROP | 2026-12-25T00:55:08Z | sn76 burn fell 0.995 -> 0.665 - miners can earn again |
| `sn71:burn_drop:0.936` | 71 | BURN_DROP | 2026-12-25T15:15:16Z | sn71 burn fell 1.000 -> 0.936 - miners can earn again |
| `sn144:new_subnet:b9802252` | 144 | NEW_SUBNET | 2026-12-25T20:45:08Z | NEW SUBNET sn144 "glagolitic_i" first seen |
| `sn71:burn_drop:0.937` | 71 | BURN_DROP | 2026-12-26T13:49:33Z | sn71 burn fell 1.000 -> 0.937 - miners can earn again |
| `sn145:new_subnet:b9816471` | 145 | NEW_SUBNET | 2026-12-27T20:08:47Z | NEW SUBNET sn145 "glagolitic_djerv" first seen |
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
| `sn34:scoring_commit:2026-12-22T21:25:21Z` | 34 | SCORING_COMMIT | 2026-12-23T01:17:17Z | sn34 commit touches scoring: Resolve Sybil Chat and namespaced model IDs in local evaluation cards |
| `sn42:release:v0.6.65` | 42 | RELEASE | 2026-12-23T01:17:17Z | sn42 released v0.6.65 |
| `sn42:scoring_commit:2026-12-23T00:03:48Z` | 42 | SCORING_COMMIT | 2026-12-23T01:17:17Z | sn42 commit touches scoring: validator: the gate takes a spot check's record, and runs its own spo… |
| `sn71:scoring_commit:2026-12-22T23:33:47Z` | 71 | SCORING_COMMIT | 2026-12-23T01:17:17Z | sn71 commit touches scoring: Merge pull request #2171 from leadpoet/codex/424-scored-22 |
| `sn120:scoring_commit:2026-12-22T21:22:13Z` | 120 | SCORING_COMMIT | 2026-12-23T01:17:17Z | sn120 commit touches scoring: Align miner documentation with continuous SN120 evaluation and epoch … |
| `sn132:scoring_commit:2026-12-23T00:45:37Z` | 132 | SCORING_COMMIT | 2026-12-23T01:17:17Z | sn132 commit touches scoring: Keep sparse-traffic eligibility for one renewal after a verified rese… |
| `sn142:scoring_commit:2026-12-22T22:36:51Z` | 142 | SCORING_COMMIT | 2026-12-23T01:17:17Z | sn142 commit touches scoring: fix(security): isolate miner venv, harden wheel scan, 2-stage HF pin,… |
| `sn25:release:v2026.12.22-1131888770` | 25 | RELEASE | 2026-12-23T07:36:49Z | sn25 released v2026.12.22-1131888770 |
| `sn25:scoring_commit:2026-12-23T01:12:23Z` | 25 | SCORING_COMMIT | 2026-12-23T07:36:49Z | sn25 commit touches scoring: miner: the systemd unit test clears the Top 200 auto-signing opt-out t |
| `sn51:release:executor-v1.227` | 51 | RELEASE | 2026-12-23T07:36:49Z | sn51 released executor-v1.227 |
| `sn51:scoring_commit:2026-12-23T04:11:28Z` | 51 | SCORING_COMMIT | 2026-12-23T07:36:49Z | sn51 commit touches scoring: DAH-8729 - [P4] Validator: power limit, dropped SSH session, early we… |
| `sn67:scoring_commit:2026-12-23T07:08:43Z` | 67 | SCORING_COMMIT | 2026-12-23T07:36:49Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261223.post1 |
| `sn71:scoring_commit:2026-12-23T05:31:41Z` | 71 | SCORING_COMMIT | 2026-12-23T07:36:49Z | sn71 commit touches scoring: Verify private error receipts and reject ambiguous provider bills at … |
| `sn38:scoring_commit:2026-12-23T08:40:01Z` | 38 | SCORING_COMMIT | 2026-12-23T15:15:11Z | sn38 commit touches scoring: Run the validator on a CPU TEE (#33) |
| `sn42:release:v0.6.66` | 42 | RELEASE | 2026-12-23T15:15:11Z | sn42 released v0.6.66 |
| `sn42:scoring_commit:2026-12-23T09:10:21Z` | 42 | SCORING_COMMIT | 2026-12-23T15:15:11Z | sn42 commit touches scoring: release 0.6.66: the reference miner writes the plan first where Watt … |
| `sn51:release:miner-v1.013` | 51 | RELEASE | 2026-12-23T15:15:11Z | sn51 released miner-v1.013 |
| `sn51:scoring_commit:2026-12-23T10:51:30Z` | 51 | SCORING_COMMIT | 2026-12-23T15:15:11Z | sn51 commit touches scoring: DAH-6394 - [P4] Validator: one helper-record read per check wave (#224 |
| `sn71:scoring_commit:2026-12-23T13:33:02Z` | 71 | SCORING_COMMIT | 2026-12-23T15:15:11Z | sn71 commit touches scoring: Continue five linked Haiku evaluations only from authenticated parent… |
| `sn81:scoring_commit:2026-12-23T07:33:41Z` | 81 | SCORING_COMMIT | 2026-12-23T15:15:11Z | sn81 commit touches scoring: fix(docker): keep the tasksets' OpenTelemetry out of the service image |
| `sn120:scoring_commit:2026-12-23T14:24:58Z` | 120 | SCORING_COMMIT | 2026-12-23T15:15:11Z | sn120 commit touches scoring: Document current king fetch, signed URL refresh and verified checkpoi… |
| `sn137:scoring_commit:2026-12-23T12:13:43Z` | 137 | SCORING_COMMIT | 2026-12-23T15:15:11Z | sn137 commit touches scoring: fix(evaluation): read a measurement's step cost in a way mypy can chec |
| `sn35:scoring_commit:2026-12-23T16:04:43Z` | 35 | SCORING_COMMIT | 2026-12-23T20:50:34Z | sn35 commit touches scoring: The dataset keeps the lectures a decision takes out of scoring (no ne… |
| `sn42:release:v0.6.67` | 42 | RELEASE | 2026-12-23T20:50:34Z | sn42 released v0.6.67 |
| `sn42:scoring_commit:2026-12-23T18:59:09Z` | 42 | SCORING_COMMIT | 2026-12-23T20:50:34Z | sn42 commit touches scoring: release 0.6.67: the validators judge with cadmind-judge/1.3g, which r… |
| `sn71:scoring_commit:2026-12-23T18:28:21Z` | 71 | SCORING_COMMIT | 2026-12-23T20:50:34Z | sn71 commit touches scoring: 1117: Verify four zero-send Sales 1000 Haiku replacements (#2192) |
| `sn116:scoring_commit:2026-12-23T19:55:51Z` | 116 | SCORING_COMMIT | 2026-12-23T20:50:34Z | sn116 commit touches scoring: Dashboard: no equal-share percentages (the feed has no per-challenge … |
| `sn120:scoring_commit:2026-12-23T17:23:46Z` | 120 | SCORING_COMMIT | 2026-12-23T20:50:34Z | sn120 commit touches scoring: Make small miner score differences visible with recent views, symmetr… |
| `sn135:scoring_commit:2026-12-23T16:26:02Z` | 135 | SCORING_COMMIT | 2026-12-23T20:50:34Z | sn135 commit touches scoring: Audit guide, ledger verify script and B300 node guide |
| `sn30:release:v0.1.5 — Treasury emission routing, prot` | 30 | RELEASE | 2026-12-24T01:23:17Z | sn30 released v0.1.5 — Treasury emission routing, protocol 2046 |
| `sn30:scoring_commit:2026-11-16T16:19:54Z` | 30 | SCORING_COMMIT | 2026-12-24T01:23:17Z | sn30 commit touches scoring: docs(mainnet): stop the old validator with no open vote at a key cuto… |
| `sn71:scoring_commit:2026-12-23T21:15:57Z` | 71 | SCORING_COMMIT | 2026-12-24T01:23:17Z | sn71 commit touches scoring: Merge pull request #2196 from leadpoet/codex/close-after-verified-bill |
| `sn120:scoring_commit:2026-12-23T22:24:33Z` | 120 | SCORING_COMMIT | 2026-12-24T01:23:17Z | sn120 commit touches scoring: Show cumulative miner earnings in TAO and USD using current Affine qu… |
| `sn132:scoring_commit:2026-12-23T21:49:16Z` | 132 | SCORING_COMMIT | 2026-12-24T01:23:17Z | sn132 commit touches scoring: Let verified operators opt individual hotkeys into Open-only paid ros… |
| `sn51:release:executor-v1.228` | 51 | RELEASE | 2026-12-24T07:41:51Z | sn51 released executor-v1.228 |
| `sn51:scoring_commit:2026-12-24T07:33:18Z` | 51 | SCORING_COMMIT | 2026-12-24T07:41:51Z | sn51 commit touches scoring: Revert "DAH-8642 - Name a pod the validator holds stopped" (#2882) (#… |
| `sn70:scoring_commit:2026-12-24T04:15:32Z` | 70 | SCORING_COMMIT | 2026-12-24T07:41:51Z | sn70 commit touches scoring: Merge pull request #273 from fugal-ai/docs/miner-promo-bonus |
| `sn71:scoring_commit:2026-12-24T02:00:24Z` | 71 | SCORING_COMMIT | 2026-12-24T07:41:51Z | sn71 commit touches scoring: Merge pull request #2201 from leadpoet/codex/verified-supply24 |
| `sn91:scoring_commit:2026-12-24T06:05:16Z` | 91 | SCORING_COMMIT | 2026-12-24T07:41:51Z | sn91 commit touches scoring: feat(miner): say why each lane B architecture entry passed or failed … |
| `sn25:release:v2026.12.24-1133129840` | 25 | RELEASE | 2026-12-24T15:08:53Z | sn25 released v2026.12.24-1133129840 |
| `sn51:release:executor-v1.229` | 51 | RELEASE | 2026-12-24T15:08:53Z | sn51 released executor-v1.229 |
| `sn51:scoring_commit:2026-12-24T13:32:22Z` | 51 | SCORING_COMMIT | 2026-12-24T15:08:53Z | sn51 commit touches scoring: DAH-8578 - Validator: a hung Docker cannot hold the port check, and G… |
| `sn120:scoring_commit:2026-12-24T13:04:35Z` | 120 | SCORING_COMMIT | 2026-12-24T15:08:53Z | sn120 commit touches scoring: Add official SN120 FLOP checker matching the validator's admission che |
| `sn142:scoring_commit:2026-12-24T15:00:02Z` | 142 | SCORING_COMMIT | 2026-12-24T15:08:53Z | sn142 commit touches scoring: fix(scoring,datahive): harden anchor pool, auditor eligibility, decay… |
| `sn2:scoring_commit:2026-12-24T16:20:52Z` | 2 | SCORING_COMMIT | 2026-12-24T20:46:34Z | sn2 commit touches scoring: Score verified video at 500 work units per second across models |
| `sn28:release:v0.6.22-dev` | 28 | RELEASE | 2026-12-24T20:46:34Z | sn28 released v0.6.22-dev |
| `sn81:scoring_commit:2026-12-24T16:45:32Z` | 81 | SCORING_COMMIT | 2026-12-24T20:46:34Z | sn81 commit touches scoring: Merge pull request #811 from reliquadotai/fix/miner-usd-offer |
| `sn91:scoring_commit:2026-12-24T18:32:27Z` | 91 | SCORING_COMMIT | 2026-12-24T20:46:34Z | sn91 commit touches scoring: laned: guard-score held candidates on their re-gate (#1115) |
| `sn28:release:v0.6.23-dev` | 28 | RELEASE | 2026-12-25T00:55:08Z | sn28 released v0.6.23-dev |
| `sn51:scoring_commit:2026-12-24T23:52:27Z` | 51 | SCORING_COMMIT | 2026-12-25T00:55:08Z | sn51 commit touches scoring: DAH-8672 - [P1] The validator deploy waits only for protocol changes … |
| `sn71:scoring_commit:2026-12-25T00:14:21Z` | 71 | SCORING_COMMIT | 2026-12-25T00:55:08Z | sn71 commit touches scoring: 750 | Verify both blind-reviewed controls before releasing their exac… |
| `sn116:scoring_commit:2026-12-24T22:33:13Z` | 116 | SCORING_COMMIT | 2026-12-25T00:55:08Z | sn116 commit touches scoring: Add the high-speed centrifugal refrigerant impeller challenge (1.0) i… |
| `sn127:release:Release bae4e3a` | 127 | RELEASE | 2026-12-25T00:55:08Z | sn127 released Release bae4e3a |
| `sn28:release:v0.6.23` | 28 | RELEASE | 2026-12-25T07:37:34Z | sn28 released v0.6.23 |
| `sn51:release:executor-v1.230` | 51 | RELEASE | 2026-12-25T07:37:34Z | sn51 released executor-v1.230 |
| `sn51:scoring_commit:2026-12-25T06:17:22Z` | 51 | SCORING_COMMIT | 2026-12-25T07:37:34Z | sn51 commit touches scoring: DAH-7604 - [P2] Validator: a host-wide OOM stops a storage helper bef… |
| `sn71:scoring_commit:2026-12-25T06:21:43Z` | 71 | SCORING_COMMIT | 2026-12-25T07:37:34Z | sn71 commit touches scoring: 756 and 757 | Admit two separately verified windows after the origina… |
| `sn81:scoring_commit:2026-12-25T01:40:46Z` | 81 | SCORING_COMMIT | 2026-12-25T07:37:34Z | sn81 commit touches scoring: Merge pull request #827 from reliquadotai/fix/gpqa-reward |
| `sn132:scoring_commit:2026-12-25T05:14:51Z` | 132 | SCORING_COMMIT | 2026-12-25T07:37:34Z | sn132 commit touches scoring: Rotate verifier owners and audit repeated disagreements with independ… |
| `sn51:release:executor-v1.231` | 51 | RELEASE | 2026-12-25T15:15:16Z | sn51 released executor-v1.231 |
| `sn51:scoring_commit:2026-12-25T13:24:00Z` | 51 | SCORING_COMMIT | 2026-12-25T15:15:16Z | sn51 commit touches scoring: VerifyX: run once per node and cycle (DAH-8878) (#2976) |
| `sn71:scoring_commit:2026-12-25T14:17:43Z` | 71 | SCORING_COMMIT | 2026-12-25T15:15:16Z | sn71 commit touches scoring: Let the gateway approve evaluation models with no zero-retention prov… |
| `sn78:scoring_commit:2026-12-25T08:16:13Z` | 78 | SCORING_COMMIT | 2026-12-25T15:15:16Z | sn78 commit touches scoring: Approved lists: add sentinel-chat-v8 (chat and miner on one machine, … |
| `sn81:scoring_commit:2026-12-25T14:12:57Z` | 81 | SCORING_COMMIT | 2026-12-25T15:15:16Z | sn81 commit touches scoring: test(market): the first miners' work is counted beside the window wel… |
| `sn51:release:executor-v1.232` | 51 | RELEASE | 2026-12-25T20:45:08Z | sn51 released executor-v1.232 |
| `sn71:scoring_commit:2026-12-25T16:58:12Z` | 71 | SCORING_COMMIT | 2026-12-25T20:45:08Z | sn71 commit touches scoring: Activate vault build 189bade7 and pin its verified boot |
| `sn81:scoring_commit:2026-12-25T19:42:06Z` | 81 | SCORING_COMMIT | 2026-12-25T20:45:08Z | sn81 commit touches scoring: docs(market): complete what the guide says of a miner's delivery recor |
| `sn132:scoring_commit:2026-12-25T18:56:12Z` | 132 | SCORING_COMMIT | 2026-12-25T20:45:08Z | sn132 commit touches scoring: Allow verified recovery after one transient hardware failure and bala… |
| `sn137:scoring_commit:2026-12-25T16:22:54Z` | 137 | SCORING_COMMIT | 2026-12-25T20:45:08Z | sn137 commit touches scoring: fix(validator): count a head's hour from the pod's first report, not … |
| `sn25:release:v2026.12.25-1134364690` | 25 | RELEASE | 2026-12-26T00:40:33Z | sn25 released v2026.12.25-1134364690 |
| `sn51:release:executor-v1.234` | 51 | RELEASE | 2026-12-26T00:40:33Z | sn51 released executor-v1.234 |
| `sn51:scoring_commit:2026-12-25T23:47:04Z` | 51 | SCORING_COMMIT | 2026-12-26T00:40:33Z | sn51 commit touches scoring: NO-TICKET - [P4] Miner README: update step for your own compose file … |
| `sn81:scoring_commit:2026-12-25T22:04:42Z` | 81 | SCORING_COMMIT | 2026-12-26T00:40:33Z | sn81 commit touches scoring: Merge pull request #837 from reliquadotai/fix/first-job-for-a-new-mine |
| `sn71:scoring_commit:2026-12-26T05:56:30Z` | 71 | SCORING_COMMIT | 2026-12-26T06:46:10Z | sn71 commit touches scoring: Verify 120 pilot receipts and bind the first 30 EO main probes |
| `sn78:scoring_commit:2026-12-26T03:23:30Z` | 78 | SCORING_COMMIT | 2026-12-26T06:46:10Z | sn78 commit touches scoring: Validator guide: add the random probe setting for sentinel-chat |
| `sn81:scoring_commit:2026-12-26T02:39:37Z` | 81 | SCORING_COMMIT | 2026-12-26T06:46:10Z | sn81 commit touches scoring: Merge pull request #841 from reliquadotai/fix/wait-for-miners-after-a… |
| `sn91:scoring_commit:2026-12-26T04:37:41Z` | 91 | SCORING_COMMIT | 2026-12-26T06:46:10Z | sn91 commit touches scoring: feat(lane B): publish crowned lane B kings on Hippius + miner `lane-b… |
| `sn132:scoring_commit:2026-12-26T01:16:11Z` | 132 | SCORING_COMMIT | 2026-12-26T06:46:10Z | sn132 commit touches scoring: Limit incoming seat protection to vested, live miners using only roll… |
| `sn22:scoring_commit:2026-12-26T13:37:04Z` | 22 | SCORING_COMMIT | 2026-12-26T13:49:33Z | sn22 commit touches scoring: sandbox: pin a vetted S3 image by digest; docs say crawling rewards a… |
| `sn25:release:v2026.12.25-1134702700` | 25 | RELEASE | 2026-12-26T13:49:33Z | sn25 released v2026.12.25-1134702700 |
| `sn42:release:v0.6.68` | 42 | RELEASE | 2026-12-26T13:49:33Z | sn42 released v0.6.68 |
| `sn71:scoring_commit:2026-12-26T13:02:52Z` | 71 | SCORING_COMMIT | 2026-12-26T13:49:33Z | sn71 commit touches scoring: 908 | Verify 312 signed originals before opening remaining PC windows |
| `sn91:scoring_commit:2026-12-26T11:31:55Z` | 91 | SCORING_COMMIT | 2026-12-26T13:49:33Z | sn91 commit touches scoring: laneb: refuse entries derived from another miner's private entry (lin… |
| `sn3:scoring_commit:2026-12-26T18:38:41Z` | 3 | SCORING_COMMIT | 2026-12-26T18:48:03Z | sn3 commit touches scoring: Add head reset (type=reset), reset_block filtering, miner auto-resync… |
| `sn76:scoring_commit:2026-12-26T18:29:44Z` | 76 | SCORING_COMMIT | 2026-12-26T18:48:03Z | sn76 commit touches scoring: docs: align CONTRACT.md and FAQ.md reward rate to 1x (earned-bid-1x-v2 |
| `sn78:scoring_commit:2026-12-26T16:38:34Z` | 78 | SCORING_COMMIT | 2026-12-26T18:48:03Z | sn78 commit touches scoring: Validator guide: add sentinel-chat-v9 to the random probe setting |
| `sn81:scoring_commit:2026-12-26T11:30:23Z` | 81 | SCORING_COMMIT | 2026-12-26T18:48:03Z | sn81 commit touches scoring: feat(market): a miner holds what it delivers, a job counts for its re… |
| `sn116:scoring_commit:2026-12-26T15:05:10Z` | 116 | SCORING_COMMIT | 2026-12-26T18:48:03Z | sn116 commit touches scoring: Dashboard: Updates page names the two new challenges; tests: size bud… |
| `sn3:scoring_commit:2026-12-26T22:16:25Z` | 3 | SCORING_COMMIT | 2026-12-26T22:45:03Z | sn3 commit touches scoring: SN3: raise scorer patch cache to 64 GiB so dense fragment undo patche… |
| `sn71:scoring_commit:2026-12-26T18:06:26Z` | 71 | SCORING_COMMIT | 2026-12-26T22:45:03Z | sn71 commit touches scoring: Clarify the ranked evaluation grant rules for collection miners |
| `sn91:scoring_commit:2026-12-26T20:39:10Z` | 91 | SCORING_COMMIT | 2026-12-26T22:45:03Z | sn91 commit touches scoring: lane B + lane D: encrypt private uploads to the validator's entry key… |
| `sn116:scoring_commit:2026-12-26T19:57:42Z` | 116 | SCORING_COMMIT | 2026-12-26T22:45:03Z | sn116 commit touches scoring: Dashboard: closed challenges leave the System position bar; Known iss… |
| `sn3:scoring_commit:2026-12-27T01:43:31Z` | 3 | SCORING_COMMIT | 2026-12-27T01:59:47Z | sn3 commit touches scoring: SN3: bound scorer host-RAM undo patches to 32 GiB and stop building p… |
| `sn61:release:4.12.5` | 61 | RELEASE | 2026-12-27T01:59:47Z | sn61 released 4.12.5 |
| `sn61:scoring_commit:2026-12-26T23:45:21Z` | 61 | SCORING_COMMIT | 2026-12-27T01:59:47Z | sn61 commit touches scoring: fix: move bot_virus challenge to inactive challenges section |
| `sn70:release:mech0-routerarena-v5.5` | 70 | RELEASE | 2026-12-27T01:59:47Z | sn70 released mech0-routerarena-v5.5 |
| `sn71:scoring_commit:2026-12-27T01:10:59Z` | 71 | SCORING_COMMIT | 2026-12-27T01:59:47Z | sn71 commit touches scoring: Index frozen sales offers once per verified study |
| `sn3:scoring_commit:2026-12-27T02:27:26Z` | 3 | SCORING_COMMIT | 2026-12-27T08:43:00Z | sn3 commit touches scoring: SN3: scorer slots only take unscored heads whose predecessor has a cr… |
| `sn25:release:v2026.12.26-1135523790` | 25 | RELEASE | 2026-12-27T08:43:00Z | sn25 released v2026.12.26-1135523790 |
| `sn71:scoring_commit:2026-12-27T07:41:58Z` | 71 | SCORING_COMMIT | 2026-12-27T08:43:00Z | sn71 commit touches scoring: Merge pull request #2368 from leadpoet/codex/sn71-miner-journey-6349 |
| `sn132:scoring_commit:2026-12-27T04:19:13Z` | 132 | SCORING_COMMIT | 2026-12-27T08:43:00Z | sn132 commit touches scoring: Route ZDR overflow to approved same-model miners within shared seat l… |
| `sn42:release:v0.6.69` | 42 | RELEASE | 2026-12-27T15:43:22Z | sn42 released v0.6.69 |
| `sn42:scoring_commit:2026-12-27T13:01:35Z` | 42 | SCORING_COMMIT | 2026-12-27T15:43:22Z | sn42 commit touches scoring: release 0.6.69: the validator's own spot check on a random share of s… |
| `sn71:scoring_commit:2026-12-27T12:23:10Z` | 71 | SCORING_COMMIT | 2026-12-27T15:43:22Z | sn71 commit touches scoring: Require blinded Chat controls before grading miner improvements |
| `sn91:scoring_commit:2026-12-27T11:59:51Z` | 91 | SCORING_COMMIT | 2026-12-27T15:43:22Z | sn91 commit touches scoring: ops(entry-key): pin the validator's entry public key in chain.toml (#… |
| `sn3:scoring_commit:2026-12-27T19:41:20Z` | 3 | SCORING_COMMIT | 2026-12-27T20:08:47Z | sn3 commit touches scoring: SN3 Run 6: restore full validator.py with STREAM_RUNS_INDEX_KEY consta |
| `sn71:scoring_commit:2026-12-27T18:00:48Z` | 71 | SCORING_COMMIT | 2026-12-27T20:08:47Z | sn71 commit touches scoring: Verify every Arena participant at the challenger cap |
| `sn76:release:ormas-subnet v0.0.8` | 76 | RELEASE | 2026-12-27T20:08:47Z | sn76 released ormas-subnet v0.0.8 |
| `sn76:scoring_commit:2026-12-27T19:01:18Z` | 76 | SCORING_COMMIT | 2026-12-27T20:08:47Z | sn76 commit touches scoring: release: v0.0.8 — sync 2026-12-27.1 (sha256:7148cdbb) Go 302 verifier… |
| `sn81:scoring_commit:2026-12-27T17:49:40Z` | 81 | SCORING_COMMIT | 2026-12-27T20:08:47Z | sn81 commit touches scoring: feat(market): the cheapest miners that finish on time come first |
| `sn120:scoring_commit:2026-12-27T17:26:56Z` | 120 | SCORING_COMMIT | 2026-12-27T20:08:47Z | sn120 commit touches scoring: Show projected training rewards per day and settled earnings this run |
| `sn3:scoring_commit:2026-12-27T20:21:08Z` | 3 | SCORING_COMMIT | 2026-12-28T00:07:04Z | sn3 commit touches scoring: SN3 Run 6: resume epochs stuck in evaluating status after error/restar |
| `sn25:release:v2026.12.27-1136121590` | 25 | RELEASE | 2026-12-28T00:07:04Z | sn25 released v2026.12.27-1136121590 |
| `sn71:scoring_commit:2026-12-27T22:19:36Z` | 71 | SCORING_COMMIT | 2026-12-28T00:07:04Z | sn71 commit touches scoring: Merge pull request #2389 from leadpoet/codex/sn71-verify-before-compl… |
| `sn90:scoring_commit:2026-12-27T22:27:14Z` | 90 | SCORING_COMMIT | 2026-12-28T00:07:04Z | sn90 commit touches scoring: docs(subnet): shorten the tokenomics page and the validator README (#9 |
| `sn132:scoring_commit:2026-12-27T21:56:37Z` | 132 | SCORING_COMMIT | 2026-12-28T00:07:04Z | sn132 commit touches scoring: Diversify Qwen3.8 verifier pairs and require blind controls for narro… |
| `sn142:scoring_commit:2026-12-27T19:22:33Z` | 142 | SCORING_COMMIT | 2026-12-28T00:07:04Z | sn142 commit touches scoring: fix(scoring): enforce clinical_overtake_quality_only inside overtake_… |
| `sn51:scoring_commit:2026-12-28T05:01:12Z` | 51 | SCORING_COMMIT | 2026-12-28T06:19:58Z | sn51 commit touches scoring: NO-TICKET - [P2] Validator: a file open on an encrypted volume no lon… |
| `sn56:scoring_commit:2026-12-28T04:51:14Z` | 56 | SCORING_COMMIT | 2026-12-28T06:19:58Z | sn56 commit touches scoring: Roadmap: drop the text-task sentences from more archs (#1587) |
| `sn70:release:validator-v0.17.2` | 70 | RELEASE | 2026-12-28T06:19:58Z | sn70 released validator-v0.17.2 |
| `sn70:scoring_commit:2026-12-28T01:32:58Z` | 70 | SCORING_COMMIT | 2026-12-28T06:19:58Z | sn70 commit touches scoring: 0.17.2: v6 miners and followers read the public reveal bucket (image-… |
| `sn71:scoring_commit:2026-12-28T04:03:51Z` | 71 | SCORING_COMMIT | 2026-12-28T06:19:58Z | sn71 commit touches scoring: Validate each captured exchange before advancing the expected slot |
| `sn116:scoring_commit:2026-12-28T00:39:41Z` | 116 | SCORING_COMMIT | 2026-12-28T06:19:58Z | sn116 commit touches scoring: brand: consolidate scientific ML & physics validation ownership under… |
| `sn132:scoring_commit:2026-12-28T01:15:57Z` | 132 | SCORING_COMMIT | 2026-12-28T06:19:58Z | sn132 commit touches scoring: Recognize reviewed confirmed verifier failures for temporary vacancy … |
| `sn91:readme_task_diff:5797517eb10827bf` | 91 | README_TASK_DIFF | 2026-12-21T17:51:27Z | sn91 README task/scoring sections changed |
| `sn91:readme_task_diff:c67a385728f55cff` | 91 | README_TASK_DIFF | 2026-12-22T14:56:30Z | sn91 README task/scoring sections changed |
| `sn41:readme_task_diff:6cab0f82b58b241b` | 41 | README_TASK_DIFF | 2026-12-22T20:49:27Z | sn41 README task/scoring sections changed |
| `sn137:readme_task_diff:3e1cb8d833a83156` | 137 | README_TASK_DIFF | 2026-12-23T15:15:11Z | sn137 README task/scoring sections changed |
| `sn142:readme_task_diff:d91ea4563034e7a9` | 142 | README_TASK_DIFF | 2026-12-23T15:15:11Z | sn142 README task/scoring sections changed |
| `sn116:readme_task_diff:9886c09d8751901e` | 116 | README_TASK_DIFF | 2026-12-23T20:50:34Z | sn116 README task/scoring sections changed |
| `sn120:readme_task_diff:9dadde2ef5dbb209` | 120 | README_TASK_DIFF | 2026-12-24T01:23:17Z | sn120 README task/scoring sections changed |
| `sn37:readme_task_diff:25f17938460ebc0a` | 37 | README_TASK_DIFF | 2026-12-24T15:08:53Z | sn37 README task/scoring sections changed |
| `sn89:readme_task_diff:3c31d875807418c6` | 89 | README_TASK_DIFF | 2026-12-24T20:46:34Z | sn89 README task/scoring sections changed |
| `sn116:readme_task_diff:2ebbe39bd1ffb40c` | 116 | README_TASK_DIFF | 2026-12-25T00:55:08Z | sn116 README task/scoring sections changed |
| `sn36:readme_task_diff:e130d6755a3a3a9e` | 36 | README_TASK_DIFF | 2026-12-25T15:15:16Z | sn36 README task/scoring sections changed |
| `sn76:readme_task_diff:f9f2ed4d4a184b4f` | 76 | README_TASK_DIFF | 2026-12-25T20:45:08Z | sn76 README task/scoring sections changed |
| `sn116:readme_task_diff:3ad8bf210652e8ad` | 116 | README_TASK_DIFF | 2026-12-26T18:48:03Z | sn116 README task/scoring sections changed |
| `sn116:readme_task_diff:d137bb0fa6455224` | 116 | README_TASK_DIFF | 2026-12-26T22:45:03Z | sn116 README task/scoring sections changed |
| `sn71:readme_task_diff:1d3a3d145b81eeb4` | 71 | README_TASK_DIFF | 2026-12-27T08:43:00Z | sn71 README task/scoring sections changed |
| `sn120:readme_task_diff:6bc9d9cc4385c9f4` | 120 | README_TASK_DIFF | 2026-12-27T20:08:47Z | sn120 README task/scoring sections changed |
| `sn71:readme_task_diff:1de945264990e30f` | 71 | README_TASK_DIFF | 2026-12-28T00:07:04Z | sn71 README task/scoring sections changed |
| `sn90:readme_task_diff:ab453bc453538ce5` | 90 | README_TASK_DIFF | 2026-12-28T00:07:04Z | sn90 README task/scoring sections changed |

## RESOLVED IN THIS WINDOW

_none_
