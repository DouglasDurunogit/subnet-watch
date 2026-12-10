# ALARMS - generated 2026-12-10T05:58:28Z, block 9689841

window: first_seen in [2026-12-10T04:43:56Z, 2026-12-10T05:58:56Z)  (60 min interval + 15 min overlap)

Report ONLY the rows under NEW SINCE LAST RUN. Rows under STILL OPEN were
already reported in an earlier window and must not be re-alarmed.

## NEW SINCE LAST RUN

| event_id | netuid | class | severity | first_seen_utc | one_line |
|---|---|---|---|---|---|
| `sn72:burn_drop:0.825` | 72 | BURN_DROP | P0 | 2026-12-10T05:58:56Z | sn72 burn fell 1.000 -> 0.825 - miners can earn again |
| `sn136:new_subnet:b9689841` | 136 | NEW_SUBNET | P0 | 2026-12-10T05:58:56Z | NEW SUBNET sn136 "glagolitic_vede" first seen |
| `sn15:release:v3.0.11` | 15 | RELEASE | P1 | 2026-12-10T05:58:56Z | sn15 released v3.0.11 |
| `sn15:scoring_commit:2026-12-09T21:18:36Z` | 15 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn15 commit touches scoring: feat(validator): count run model spend at the proxy; cost cutoff behi… |
| `sn25:scoring_commit:2026-12-09T17:55:20Z` | 25 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn25 commit touches scoring: Merge fix/server-fixture-inert-validator-grants-1207: the portable Se… |
| `sn34:scoring_commit:2026-12-10T05:16:47Z` | 34 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn34 commit touches scoring: Merge pull request #67 from BitMind-AI/docs/verified-router-admission |
| `sn37:scoring_commit:2026-12-09T22:07:00Z` | 37 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn37 commit touches scoring: Keep finalized miner reads working across reviewed runtime upgrades (… |
| `sn42:release:v0.6.45` | 42 | RELEASE | P1 | 2026-12-10T05:58:56Z | sn42 released v0.6.45 |
| `sn42:scoring_commit:2026-12-09T14:30:21Z` | 42 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn42 commit touches scoring: validator: every job has 360 minutes, and the guard run's most and th… |
| `sn51:scoring_commit:2026-12-10T04:07:23Z` | 51 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn51 commit touches scoring: DAH-7852 - [P2] Validator port probes stay on time under the post-res… |
| `sn55:scoring_commit:2026-12-09T18:28:04Z` | 55 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn55 commit touches scoring: feat(rd): public example panel and catalogue for miners |
| `sn67:scoring_commit:2026-12-09T13:28:38Z` | 67 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261209.post3 |
| `sn70:release:validator-v0.14.0 (Protocol v5.3)` | 70 | RELEASE | P1 | 2026-12-10T05:58:56Z | sn70 released validator-v0.14.0 (Protocol v5.3) |
| `sn71:scoring_commit:2026-12-10T02:47:21Z` | 71 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn71 commit touches scoring: Cache verified content-addressed objects across export proofs |
| `sn111:scoring_commit:2026-12-09T09:08:04Z` | 111 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn111 commit touches scoring: Apply keyed response envelopes consistently before DeepSeek validation |
| `sn117:release:everycli v1.4.0` | 117 | RELEASE | P1 | 2026-12-10T05:58:56Z | sn117 released everycli v1.4.0 |
| `sn127:release:Release 96a9bc2` | 127 | RELEASE | P1 | 2026-12-10T05:58:56Z | sn127 released Release 96a9bc2 |
| `sn131:scoring_commit:2026-12-10T03:59:02Z` | 131 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn131 commit touches scoring: Validator posts the evaluator's per-axis breakdown as results.axes |
| `sn132:scoring_commit:2026-12-10T02:57:50Z` | 132 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn132 commit touches scoring: Record provider verification activity and add a reviewer timeline |
| `sn133:scoring_commit:2026-12-09T23:15:40Z` | 133 | SCORING_COMMIT | P1 | 2026-12-10T05:58:56Z | sn133 commit touches scoring: Remove the winning-score ceiling (#9) |
| `sn37:readme_task_diff:1270690ee6136948` | 37 | README_TASK_DIFF | P2 | 2026-12-10T05:58:56Z | sn37 README task/scoring sections changed |
| `sn131:readme_task_diff:d5016d8acc619482` | 131 | README_TASK_DIFF | P2 | 2026-12-10T05:58:56Z | sn131 README task/scoring sections changed |

### detail

- **`sn72:burn_drop:0.825`** - sn72 burn fell 1.000 -> 0.825 - miners can earn again
  - This subnet paid miners nothing and now pays. Worth a look before the field fills up.
- **`sn136:new_subnet:b9689841`** - NEW SUBNET sn136 "glagolitic_vede" first seen
  - burn=0.0 reg=0.043237694 TAO repo=NONE
- **`sn15:release:v3.0.11`** - sn15 released v3.0.11
  - published 2026-12-09T21:18:36Z (was v3.0.10)
- **`sn15:scoring_commit:2026-12-09T21:18:36Z`** - sn15 commit touches scoring: feat(validator): count run model spend at the proxy; cost cutoff behi…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn25:scoring_commit:2026-12-09T17:55:20Z`** - sn25 commit touches scoring: Merge fix/server-fixture-inert-validator-grants-1207: the portable Se…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn34:scoring_commit:2026-12-10T05:16:47Z`** - sn34 commit touches scoring: Merge pull request #67 from BitMind-AI/docs/verified-router-admission
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn37:scoring_commit:2026-12-09T22:07:00Z`** - sn37 commit touches scoring: Keep finalized miner reads working across reviewed runtime upgrades (…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn42:release:v0.6.45`** - sn42 released v0.6.45
  - published 2026-12-09T19:53:11Z (was v0.6.44)
- **`sn42:scoring_commit:2026-12-09T14:30:21Z`** - sn42 commit touches scoring: validator: every job has 360 minutes, and the guard run's most and th…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn51:scoring_commit:2026-12-10T04:07:23Z`** - sn51 commit touches scoring: DAH-7852 - [P2] Validator port probes stay on time under the post-res…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn55:scoring_commit:2026-12-09T18:28:04Z`** - sn55 commit touches scoring: feat(rd): public example panel and catalogue for miners
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn67:scoring_commit:2026-12-09T13:28:38Z`** - sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261209.post3
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn70:release:validator-v0.14.0 (Protocol v5.3)`** - sn70 released validator-v0.14.0 (Protocol v5.3)
  - published 2026-12-10T01:46:25Z (was validator-v0.13.0)
- **`sn71:scoring_commit:2026-12-10T02:47:21Z`** - sn71 commit touches scoring: Cache verified content-addressed objects across export proofs
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn111:scoring_commit:2026-12-09T09:08:04Z`** - sn111 commit touches scoring: Apply keyed response envelopes consistently before DeepSeek validation
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn117:release:everycli v1.4.0`** - sn117 released everycli v1.4.0
  - published 2026-12-10T05:42:53Z (was everycli v1.3.8)
- **`sn127:release:Release 96a9bc2`** - sn127 released Release 96a9bc2
  - published 2026-12-10T00:46:47Z (was Release 50ba755)
- **`sn131:scoring_commit:2026-12-10T03:59:02Z`** - sn131 commit touches scoring: Validator posts the evaluator's per-axis breakdown as results.axes
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn132:scoring_commit:2026-12-10T02:57:50Z`** - sn132 commit touches scoring: Record provider verification activity and add a reviewer timeline
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn133:scoring_commit:2026-12-09T23:15:40Z`** - sn133 commit touches scoring: Remove the winning-score ceiling (#9)
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn37:readme_task_diff:1270690ee6136948`** - sn37 README task/scoring sections changed
  - Only the task-describing headings are hashed, so badge and typo edits do not trigger this.
- **`sn131:readme_task_diff:d5016d8acc619482`** - sn131 README task/scoring sections changed
  - Only the task-describing headings are hashed, so badge and typo edits do not trigger this.

## STILL OPEN (already reported - do not re-alarm)

| event_id | netuid | class | first_seen_utc | one_line |
|---|---|---|---|---|
| `sn70:burn_drop:0.750` | 70 | BURN_DROP | 2026-12-04T10:00:37Z | sn70 burn fell 1.000 -> 0.750 - miners can earn again |
| `sn81:burn_drop:0.955` | 81 | BURN_DROP | 2026-12-04T10:00:37Z | sn81 burn fell 0.992 -> 0.955 - miners can earn again |
| `sn129:burn_drop:0.000` | 129 | BURN_DROP | 2026-12-04T10:00:37Z | sn129 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn131:burn_drop:0.400` | 131 | BURN_DROP | 2026-12-04T10:00:37Z | sn131 burn fell 1.000 -> 0.400 - miners can earn again |
| `sn133:new_subnet:b9650546` | 133 | NEW_SUBNET | 2026-12-04T18:59:32Z | NEW SUBNET sn133 "signet" first seen |
| `sn76:burn_drop:0.433` | 76 | BURN_DROP | 2026-12-05T18:45:40Z | sn76 burn fell 1.000 -> 0.433 - miners can earn again |
| `sn133:burn_drop:0.000` | 133 | BURN_DROP | 2026-12-06T00:38:24Z | sn133 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn134:new_subnet:b9661734` | 134 | NEW_SUBNET | 2026-12-06T08:17:08Z | NEW SUBNET sn134 "glagolitic_az" first seen |
| `sn70:burn_drop:0.787` | 70 | BURN_DROP | 2026-12-06T17:21:56Z | sn70 burn fell 1.000 -> 0.787 - miners can earn again |
| `sn71:burn_drop:0.705` | 71 | BURN_DROP | 2026-12-06T23:31:49Z | sn71 burn fell 1.000 -> 0.705 - miners can earn again |
| `sn46:burn_drop:0.000` | 46 | BURN_DROP | 2026-12-07T04:42:00Z | sn46 burn fell 0.998 -> 0.000 - miners can earn again |
| `sn97:burn_drop:0.333` | 97 | BURN_DROP | 2026-12-08T05:19:40Z | sn97 burn fell 1.000 -> 0.333 - miners can earn again |
| `sn135:new_subnet:b9675245` | 135 | NEW_SUBNET | 2026-12-08T05:19:40Z | NEW SUBNET sn135 "Layer 1" first seen |
| `sn91:burn_drop:0.525` | 91 | BURN_DROP | 2026-12-08T17:00:21Z | sn91 burn fell 1.000 -> 0.525 - miners can earn again |
| `sn23:burn_drop:0.000` | 23 | BURN_DROP | 2026-12-09T15:35:01Z | sn23 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn130:burn_drop:0.000` | 130 | BURN_DROP | 2026-12-09T15:35:01Z | sn130 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn12:release:miner-staging-2026-12-03-47161709294-472` | 12 | RELEASE | 2026-12-03T19:28:27Z | sn12 released miner-staging-2026-12-03-47161709294-472-1: fix: miner axon announcement (#892) |
| `sn12:scoring_commit:2026-12-03T17:22:21Z` | 12 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn12 commit touches scoring: fix: miner axon announcement (#892) |
| `sn14:scoring_commit:2026-12-03T10:55:44Z` | 14 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn14 commit touches scoring: Tell miners the audit's first forward runs under the scheduler watchdo |
| `sn24:release:v0.4.1` | 24 | RELEASE | 2026-12-03T19:28:27Z | sn24 released v0.4.1 |
| `sn25:release:v2026.12.3-1115054630` | 25 | RELEASE | 2026-12-03T19:28:27Z | sn25 released v2026.12.3-1115054630 |
| `sn28:release:v0.6.3-dev` | 28 | RELEASE | 2026-12-03T19:28:27Z | sn28 released v0.6.3-dev |
| `sn36:scoring_commit:2026-12-03T04:38:50Z` | 36 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn36 commit touches scoring: weir-node status: live view of GPUs, challenges, rentals and rent |
| `sn39:scoring_commit:2026-12-03T14:14:03Z` | 39 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn39 commit touches scoring: Merge pull request #40 from kokoahdotcom/kokoah-dev/miner-limits |
| `sn51:release:executor-v1.210` | 51 | RELEASE | 2026-12-03T19:28:27Z | sn51 released executor-v1.210 |
| `sn51:scoring_commit:2026-12-03T15:33:06Z` | 51 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn51 commit touches scoring: DAH-6740 - [P2] Executor returns its SSH key binding result; validato… |
| `sn56:scoring_commit:2026-12-03T08:06:32Z` | 56 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn56 commit touches scoring: Cache sibling checkpoints for image tasks (#1487) |
| `sn67:scoring_commit:2026-12-03T07:17:33Z` | 67 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261203.post3 |
| `sn70:release:validator-v0.12.3` | 70 | RELEASE | 2026-12-03T19:28:27Z | sn70 released validator-v0.12.3 |
| `sn70:scoring_commit:2026-12-03T17:57:54Z` | 70 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn70 commit touches scoring: validators: the auto-updater supports pm2 |
| `sn71:scoring_commit:2026-12-03T19:21:35Z` | 71 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn71 commit touches scoring: Merge pull request #1634 from leadpoet/perf/verify-repeated-standing-… |
| `sn91:scoring_commit:2026-12-03T05:05:58Z` | 91 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn91 commit touches scoring: fix(lane D intake): close entries the validator judged final (verdict… |
| `sn92:scoring_commit:2026-12-02T15:38:47Z` | 92 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn92 commit touches scoring: Require scored item coverage and record empty responses as unscorable… |
| `sn102:release:v0.7.4` | 102 | RELEASE | 2026-12-03T19:28:27Z | sn102 released v0.7.4 |
| `sn102:scoring_commit:2026-12-03T18:23:19Z` | 102 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn102 commit touches scoring: Merge pull request #303 from Connito-AI/feat/validator-no-model |
| `sn108:scoring_commit:2026-12-03T10:05:52Z` | 108 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn108 commit touches scoring: Pen test fixes (neuron 1.0.12): the validator reports only evaluation… |
| `sn111:scoring_commit:2026-12-03T01:09:33Z` | 111 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn111 commit touches scoring: Score incumbent rounds without a mandatory reference helper |
| `sn127:release:Release d50d56f` | 127 | RELEASE | 2026-12-03T19:28:27Z | sn127 released Release d50d56f |
| `sn129:scoring_commit:2026-12-03T07:01:32Z` | 129 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn129 commit touches scoring: Sign transcript reads with the validator hotkey (#251) |
| `sn131:scoring_commit:2026-12-03T15:47:33Z` | 131 | SCORING_COMMIT | 2026-12-03T19:28:27Z | sn131 commit touches scoring: Update Discord invite link |
| `sn28:release:v0.6.3` | 28 | RELEASE | 2026-12-04T10:00:37Z | sn28 released v0.6.3 |
| `sn37:scoring_commit:2026-12-04T03:43:11Z` | 37 | SCORING_COMMIT | 2026-12-04T10:00:37Z | sn37 commit touches scoring: Review Finney 498 for public miner Axon serving (#47) |
| `sn51:scoring_commit:2026-12-04T08:07:43Z` | 51 | SCORING_COMMIT | 2026-12-04T10:00:37Z | sn51 commit touches scoring: Validator: full check scheduling for filler nodes (#2598) |
| `sn67:scoring_commit:2026-12-03T14:11:44Z` | 67 | SCORING_COMMIT | 2026-12-04T10:00:37Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261203.post6 |
| `sn70:release:validator-v0.12.5` | 70 | RELEASE | 2026-12-04T10:00:37Z | sn70 released validator-v0.12.5 |
| `sn71:scoring_commit:2026-12-04T08:27:57Z` | 71 | SCORING_COMMIT | 2026-12-04T10:00:37Z | sn71 commit touches scoring: Bound standing vault traffic and batch independently verified Base rea |
| `sn82:scoring_commit:2026-12-04T06:51:55Z` | 82 | SCORING_COMMIT | 2026-12-04T10:00:37Z | sn82 commit touches scoring: Merge pull request #17 from Vora-Inc/cursor/finney-runtime-498-miner-… |
| `sn127:release:Release 32bbe28` | 127 | RELEASE | 2026-12-04T10:00:37Z | sn127 released Release 32bbe28 |
| `sn132:scoring_commit:2026-12-04T05:02:07Z` | 132 | SCORING_COMMIT | 2026-12-04T10:00:37Z | sn132 commit touches scoring: Show and search miner UIDs on the subnet leaderboard |
| `sn3:scoring_commit:2026-12-04T14:19:06Z` | 3 | SCORING_COMMIT | 2026-12-04T18:59:32Z | sn3 commit touches scoring: Keep Horizon scoring during MiMo checkpoint downloads |
| `sn37:scoring_commit:2026-12-04T10:49:39Z` | 37 | SCORING_COMMIT | 2026-12-04T18:59:32Z | sn37 commit touches scoring: Support Finney runtime 498 and verify miner readiness (#48) |
| `sn56:scoring_commit:2026-12-04T14:04:51Z` | 56 | SCORING_COMMIT | 2026-12-04T18:59:32Z | sn56 commit touches scoring: Image eval: unguided L2 at sigma 0.70-0.95, harder synthetic tasks (#… |
| `sn71:scoring_commit:2026-12-04T18:23:58Z` | 71 | SCORING_COMMIT | 2026-12-04T18:59:32Z | sn71 commit touches scoring: Gate finite evaluation draws on measured case progress |
| `sn102:release:v0.7.5` | 102 | RELEASE | 2026-12-04T18:59:32Z | sn102 released v0.7.5 |
| `sn132:scoring_commit:2026-12-04T16:57:25Z` | 132 | SCORING_COMMIT | 2026-12-04T18:59:32Z | sn132 commit touches scoring: Merge pull request #1 from kitani-inc/fix/miner-reasoning-effort |
| `sn25:scoring_commit:2026-12-04T22:56:35Z` | 25 | SCORING_COMMIT | 2026-12-05T01:44:53Z | sn25 commit touches scoring: Merge harden/update-sigs-1204: the miner's updater checks release sig… |
| `sn37:scoring_commit:2026-12-04T23:14:41Z` | 37 | SCORING_COMMIT | 2026-12-05T01:44:53Z | sn37 commit touches scoring: Show verified managed SAE feedback in status accounting (#49) |
| `sn70:release:build-v2026.12.04: Merge pull request #2` | 70 | RELEASE | 2026-12-05T01:44:53Z | sn70 released build-v2026.12.04: Merge pull request #238 from fugal-ai/release/v0.13.0 |
| `sn71:scoring_commit:2026-12-05T00:44:59Z` | 71 | SCORING_COMMIT | 2026-12-05T01:44:53Z | sn71 commit touches scoring: Promote the verified vault boot pin |
| `sn82:scoring_commit:2026-12-04T06:09:10Z` | 82 | SCORING_COMMIT | 2026-12-05T01:44:53Z | sn82 commit touches scoring: Refresh signed runtime approvals and verify the audit inventory |
| `sn127:release:Release c481780` | 127 | RELEASE | 2026-12-05T01:44:53Z | sn127 released Release c481780 |
| `sn129:scoring_commit:2026-12-04T19:15:44Z` | 129 | SCORING_COMMIT | 2026-12-05T01:44:53Z | sn129 commit touches scoring: Validators refuse submissions that break the slm rules |
| `sn132:scoring_commit:2026-12-05T01:43:30Z` | 132 | SCORING_COMMIT | 2026-12-05T01:44:53Z | sn132 commit touches scoring: Show miner UID and software status on the public leaderboard |
| `sn8:scoring_commit:2026-12-05T04:35:06Z` | 8 | SCORING_COMMIT | 2026-12-05T09:51:31Z | sn8 commit touches scoring: override validation for loaded orders |
| `sn25:scoring_commit:2026-12-05T08:21:55Z` | 25 | SCORING_COMMIT | 2026-12-05T09:51:31Z | sn25 commit touches scoring: Merge docs/validator-ledger-caps-1205: the validator guide's attempt … |
| `sn51:scoring_commit:2026-12-05T02:55:28Z` | 51 | SCORING_COMMIT | 2026-12-05T09:51:31Z | sn51 commit touches scoring: DAH-7649 - Validator: pay rule for a FLEX node (#2609) |
| `sn70:release:validator-v0.13.0` | 70 | RELEASE | 2026-12-05T09:51:31Z | sn70 released validator-v0.13.0 |
| `sn71:scoring_commit:2026-12-05T05:18:13Z` | 71 | SCORING_COMMIT | 2026-12-05T09:51:31Z | sn71 commit touches scoring: Keep frozen evaluation offers out of training slot reconciliation |
| `sn132:scoring_commit:2026-12-05T07:47:51Z` | 132 | SCORING_COMMIT | 2026-12-05T09:51:31Z | sn132 commit touches scoring: Observe open-ZDR GPU challenges without gating miner admission |
| `sn7:scoring_commit:2026-12-05T10:17:29Z` | 7 | SCORING_COMMIT | 2026-12-05T18:45:40Z | sn7 commit touches scoring: 10% max DD miners will be eliminated from weighting |
| `sn25:scoring_commit:2026-12-05T16:01:23Z` | 25 | SCORING_COMMIT | 2026-12-05T18:45:40Z | sn25 commit touches scoring: Merge docs/verify-draw-removed-1203: VALIDATOR.md section 5.1 says wh… |
| `sn37:scoring_commit:2026-12-05T13:35:58Z` | 37 | SCORING_COMMIT | 2026-12-05T18:45:40Z | sn37 commit touches scoring: Add a miner-side Qwen eligibility preflight (#50) |
| `sn71:scoring_commit:2026-12-05T18:26:36Z` | 71 | SCORING_COMMIT | 2026-12-05T18:45:40Z | sn71 commit touches scoring: Merge pull request #1687 from leadpoet/fix/retain-verified-collection… |
| `sn111:scoring_commit:2026-12-05T15:51:57Z` | 111 | SCORING_COMMIT | 2026-12-05T18:45:40Z | sn111 commit touches scoring: Drain active evaluations before Python executor shutdown |
| `sn4:release:v3.0.0` | 4 | RELEASE | 2026-12-06T00:38:24Z | sn4 released v3.0.0 |
| `sn42:release:v0.6.35` | 42 | RELEASE | 2026-12-06T00:38:24Z | sn42 released v0.6.35 |
| `sn71:scoring_commit:2026-12-05T21:07:04Z` | 71 | SCORING_COMMIT | 2026-12-06T00:38:24Z | sn71 commit touches scoring: Merge pull request #1692 from leadpoet/fix/verified-export-read-pool-2 |
| `sn76:release:Ormas subnet SDK 0.0.6` | 76 | RELEASE | 2026-12-06T00:38:24Z | sn76 released Ormas subnet SDK 0.0.6 |
| `sn111:scoring_commit:2026-12-05T20:50:31Z` | 111 | SCORING_COMMIT | 2026-12-06T00:38:24Z | sn111 commit touches scoring: Validate explicit owner-scoped source preparation dispositions |
| `sn120:scoring_commit:2026-12-05T20:09:52Z` | 120 | SCORING_COMMIT | 2026-12-06T00:38:24Z | sn120 commit touches scoring: v2 miner Params: SPRT running score fields |
| `sn132:scoring_commit:2026-12-05T23:30:48Z` | 132 | SCORING_COMMIT | 2026-12-06T00:38:24Z | sn132 commit touches scoring: Fix the reported billing, spot-check, portal and scoring vulnerabiliti |
| `sn25:release:v2026.12.5-1117331940` | 25 | RELEASE | 2026-12-06T08:17:08Z | sn25 released v2026.12.5-1117331940 |
| `sn82:scoring_commit:2026-12-05T21:18:43Z` | 82 | SCORING_COMMIT | 2026-12-06T08:17:08Z | sn82 commit touches scoring: Keep validator score evidence under the configured runtime root |
| `sn92:scoring_commit:2026-12-06T05:27:29Z` | 92 | SCORING_COMMIT | 2026-12-06T08:17:08Z | sn92 commit touches scoring: Document benchmark-family fidelity in the Miner Kit (#19) |
| `sn120:scoring_commit:2026-12-06T01:30:22Z` | 120 | SCORING_COMMIT | 2026-12-06T08:17:08Z | sn120 commit touches scoring: Mark v1 miner docs outdated; label the z bar history on the site (SPRT |
| `sn132:scoring_commit:2026-12-06T07:34:52Z` | 132 | SCORING_COMMIT | 2026-12-06T08:17:08Z | sn132 commit touches scoring: Normalize Qwen4 reasoning effort before miner dispatch |
| `sn25:release:v2026.12.6-1117746850` | 25 | RELEASE | 2026-12-06T17:21:56Z | sn25 released v2026.12.6-1117746850 |
| `sn42:release:v0.6.37` | 42 | RELEASE | 2026-12-06T17:21:56Z | sn42 released v0.6.37 |
| `sn42:scoring_commit:2026-12-06T01:29:09Z` | 42 | SCORING_COMMIT | 2026-12-06T17:21:56Z | sn42 commit touches scoring: miner: a final pass before the submit, and research_sources for the b… |
| `sn78:scoring_commit:2026-12-06T13:38:59Z` | 78 | SCORING_COMMIT | 2026-12-06T17:21:56Z | sn78 commit touches scoring: Validator: --no-reward-hotkey keeps a miner scored but unpaid |
| `sn81:scoring_commit:2026-12-06T15:49:51Z` | 81 | SCORING_COMMIT | 2026-12-06T17:21:56Z | sn81 commit touches scoring: fix(contracts): a task with nobody under contract tops up instead of … |
| `sn92:scoring_commit:2026-12-06T14:14:06Z` | 92 | SCORING_COMMIT | 2026-12-06T17:21:56Z | sn92 commit touches scoring: Verify D1 recipe and source pins in Forecast reader |
| `sn93:scoring_commit:2026-12-06T15:35:06Z` | 93 | SCORING_COMMIT | 2026-12-06T17:21:56Z | sn93 commit touches scoring: feat(validator): run the prompt-injection audit on Decider v1.2 inste… |
| `sn129:scoring_commit:2026-12-06T11:19:15Z` | 129 | SCORING_COMMIT | 2026-12-06T17:21:56Z | sn129 commit touches scoring: Grade without the probe, scale uncapped scores, hold the second call … |
| `sn25:release:v2026.12.6-1117866130` | 25 | RELEASE | 2026-12-06T23:31:49Z | sn25 released v2026.12.6-1117866130 |
| `sn42:release:v0.6.38` | 42 | RELEASE | 2026-12-06T23:31:49Z | sn42 released v0.6.38 |
| `sn42:scoring_commit:2026-12-06T20:43:53Z` | 42 | SCORING_COMMIT | 2026-12-06T23:31:49Z | sn42 commit touches scoring: validator: a review bundle in state failed counts as a try, so a dead… |
| `sn63:scoring_commit:2026-12-06T22:53:37Z` | 63 | SCORING_COMMIT | 2026-12-06T23:31:49Z | sn63 commit touches scoring: Added Breaking BTC Challenge |
| `sn76:release:Ormas subnet SDK 0.0.7` | 76 | RELEASE | 2026-12-06T23:31:49Z | sn76 released Ormas subnet SDK 0.0.7 |
| `sn92:release:Yardstick near-top ranking Kit` | 92 | RELEASE | 2026-12-06T23:31:49Z | sn92 released Yardstick near-top ranking Kit |
| `sn132:scoring_commit:2026-12-06T23:14:56Z` | 132 | SCORING_COMMIT | 2026-12-06T23:31:49Z | sn132 commit touches scoring: Count independent registered owners when ramping GPU rewards |
| `sn133:scoring_commit:2026-12-06T18:47:08Z` | 133 | SCORING_COMMIT | 2026-12-06T23:31:49Z | sn133 commit touches scoring: Exclude over-ceiling scores from winning (private max_winning_score) … |
| `sn25:release:v2026.12.6-1118133970` | 25 | RELEASE | 2026-12-07T04:42:00Z | sn25 released v2026.12.6-1118133970 |
| `sn51:scoring_commit:2026-12-07T04:22:16Z` | 51 | SCORING_COMMIT | 2026-12-07T04:42:00Z | sn51 commit touches scoring: HOLD DAH-6812 - [P4] Validator port probes in their own process, with… |
| `sn67:scoring_commit:2026-12-07T02:41:00Z` | 67 | SCORING_COMMIT | 2026-12-07T04:42:00Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261207.post1 |
| `sn71:scoring_commit:2026-12-07T00:22:49Z` | 71 | SCORING_COMMIT | 2026-12-07T04:42:00Z | sn71 commit touches scoring: Verify the full standing charge before training reservation and dispat |
| `sn117:scoring_commit:2026-12-02T15:13:29Z` | 117 | SCORING_COMMIT | 2026-12-07T04:42:00Z | sn117 commit touches scoring: Verify Vivix credential discovery includes the three HD contracts |
| `sn120:scoring_commit:2026-12-07T03:12:28Z` | 120 | SCORING_COMMIT | 2026-12-07T04:42:00Z | sn120 commit touches scoring: Miner Params: queue drop-at-turn field |
| `sn132:scoring_commit:2026-12-07T04:37:06Z` | 132 | SCORING_COMMIT | 2026-12-07T04:42:00Z | sn132 commit touches scoring: Stage wallet-neutral open routing and rewards on matched serving evid… |
| `sn3:scoring_commit:2026-12-07T10:01:04Z` | 3 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn3 commit touches scoring: Add support for coldkeys in evaluation display and improve audit quer… |
| `sn7:scoring_commit:2026-12-07T12:23:39Z` | 7 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn7 commit touches scoring: validators burn mining emission for mining stop period |
| `sn25:scoring_commit:2026-12-07T07:26:03Z` | 25 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn25 commit touches scoring: Notice of December 7: the epoch 8 late-binding window's validator rel… |
| `sn42:release:v0.6.42` | 42 | RELEASE | 2026-12-07T16:25:04Z | sn42 released v0.6.42 |
| `sn42:scoring_commit:2026-12-07T11:18:41Z` | 42 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn42 commit touches scoring: release 0.6.41: a miner asks for the verdict on its own attempt with … |
| `sn51:release:validator-v2026.12.07` | 51 | RELEASE | 2026-12-07T16:25:04Z | sn51 released validator-v2026.12.07 |
| `sn51:scoring_commit:2026-12-07T16:01:52Z` | 51 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn51 commit touches scoring: Validator: unattended Sysbox upgrade on hosts with no rental, spread … |
| `sn56:scoring_commit:2026-12-07T06:46:19Z` | 56 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn56 commit touches scoring: Add preference and distillation tasks to the roadmap (#1501) |
| `sn67:scoring_commit:2026-12-07T11:01:29Z` | 67 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261207.post15 |
| `sn71:scoring_commit:2026-12-07T03:46:59Z` | 71 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn71 commit touches scoring: Backfill verified Inkling correction archives within the existing exp… |
| `sn81:scoring_commit:2026-12-07T11:14:39Z` | 81 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn81 commit touches scoring: Merge pull request #705 from reliquadotai/feat/audit-capacity-per-task |
| `sn92:release:Yardstick near-top ranking Kit (7 Decemb` | 92 | RELEASE | 2026-12-07T16:25:04Z | sn92 released Yardstick near-top ranking Kit (7 December reporting update) |
| `sn94:scoring_commit:2026-12-07T13:55:42Z` | 94 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn94 commit touches scoring: Fail closed in CVM hardware attestation verifier (F-07) (#1020) |
| `sn132:scoring_commit:2026-12-07T16:04:11Z` | 132 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn132 commit touches scoring: Exclude delayed self-traffic rewards and load bans before serving |
| `sn133:scoring_commit:2026-12-07T15:09:01Z` | 133 | SCORING_COMMIT | 2026-12-07T16:25:04Z | sn133 commit touches scoring: Validator sync and limits update (#8) |
| `sn7:scoring_commit:2026-12-07T19:14:40Z` | 7 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn7 commit touches scoring: emission to top 21 miners |
| `sn8:scoring_commit:2026-12-07T21:33:16Z` | 8 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn8 commit touches scoring: Validate order UUID format (#1001) |
| `sn13:release:fix p2p size inflation exploit. Minor mi` | 13 | RELEASE | 2026-12-08T05:19:40Z | sn13 released fix p2p size inflation exploit. Minor miner release |
| `sn13:scoring_commit:2026-12-07T17:36:23Z` | 13 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn13 commit touches scoring: fix(scoring): reset P2P credibility after the padded Reddit body fix … |
| `sn15:release:v3.0.10` | 15 | RELEASE | 2026-12-08T05:19:40Z | sn15 released v3.0.10 |
| `sn15:scoring_commit:2026-12-07T18:55:03Z` | 15 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn15 commit touches scoring: feat(validator): run composite race deliveries (pack format 2, runtim… |
| `sn21:release:SN21 training data v8 (windows 2026-10-0` | 21 | RELEASE | 2026-12-08T05:19:40Z | sn21 released SN21 training data v8 (windows 2026-10-05 to 2026-10-18) |
| `sn21:scoring_commit:2026-12-07T16:22:43Z` | 21 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn21 commit touches scoring: fix(mirror sync): a receipt whose per-miner slices did not all arrive… |
| `sn25:release:v2026.12.7-1119064510` | 25 | RELEASE | 2026-12-08T05:19:40Z | sn25 released v2026.12.7-1119064510 |
| `sn28:release:v0.6.6-dev` | 28 | RELEASE | 2026-12-08T05:19:40Z | sn28 released v0.6.6-dev |
| `sn34:scoring_commit:2026-12-07T20:25:02Z` | 34 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn34 commit touches scoring: Merge pull request #63 from BitMind-AI/docs/miner-worker-environment |
| `sn41:scoring_commit:2026-12-08T02:55:18Z` | 41 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn41 commit touches scoring: Merge pull request #71 from corvxai/trace-checks-v2-validator |
| `sn51:scoring_commit:2026-12-07T21:08:56Z` | 51 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn51 commit touches scoring: Validator: rented throughput verdict fix (#2636) |
| `sn56:scoring_commit:2026-12-07T22:26:26Z` | 56 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn56 commit touches scoring: Roadmap: mixed augmentation for text tasks (#1506) |
| `sn61:release:4.12.1` | 61 | RELEASE | 2026-12-08T05:19:40Z | sn61 released 4.12.1 |
| `sn61:scoring_commit:2026-12-07T23:58:14Z` | 61 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn61 commit touches scoring: refactor: remove bex_tracer challenge and update active challenges co… |
| `sn71:scoring_commit:2026-12-08T01:45:27Z` | 71 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn71 commit touches scoring: Release miner holds for provider refusals that were never billed |
| `sn81:scoring_commit:2026-12-07T14:12:53Z` | 81 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn81 commit touches scoring: perf(order-control): a lease's ban check reads the miners document at… |
| `sn90:scoring_commit:2026-12-08T03:47:36Z` | 90 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn90 commit touches scoring: fix(validator): price the miner pool from the live emission vector (#3 |
| `sn91:scoring_commit:2026-12-07T20:15:36Z` | 91 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn91 commit touches scoring: lane D: old-window guard in the gate; fresh-only score via overlay ke… |
| `sn92:release:Yardstick near-top ranking Kit (8 Decemb` | 92 | RELEASE | 2026-12-08T05:19:40Z | sn92 released Yardstick near-top ranking Kit (8 December gap guidance) |
| `sn94:scoring_commit:2026-12-07T17:21:39Z` | 94 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn94 commit touches scoring: Room-kit verifier: hardening for the AMD chain check and KDS cache (#… |
| `sn117:scoring_commit:2026-12-07T23:04:00Z` | 117 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn117 commit touches scoring: Negotiate ten worker slots and expose miner fal concurrency |
| `sn132:scoring_commit:2026-12-08T05:09:48Z` | 132 | SCORING_COMMIT | 2026-12-08T05:19:40Z | sn132 commit touches scoring: Roll unused miner rewards into verified capacity |
| `sn17:scoring_commit:2026-12-08T08:03:21Z` | 17 | SCORING_COMMIT | 2026-12-08T17:00:21Z | sn17 commit touches scoring: Use retained R2 archives for validator source (#119) |
| `sn25:release:v2026.12.8-1119217940` | 25 | RELEASE | 2026-12-08T17:00:21Z | sn25 released v2026.12.8-1119217940 |
| `sn28:release:v0.6.6` | 28 | RELEASE | 2026-12-08T17:00:21Z | sn28 released v0.6.6 |
| `sn42:release:v0.6.43` | 42 | RELEASE | 2026-12-08T17:00:21Z | sn42 released v0.6.43 |
| `sn42:scoring_commit:2026-12-08T07:57:59Z` | 42 | SCORING_COMMIT | 2026-12-08T17:00:21Z | sn42 commit touches scoring: release 0.6.43: the reference miner takes up each thing the brief ask… |
| `sn51:release:executor-v1.214` | 51 | RELEASE | 2026-12-08T17:00:21Z | sn51 released executor-v1.214 |
| `sn51:scoring_commit:2026-12-08T13:57:14Z` | 51 | SCORING_COMMIT | 2026-12-08T17:00:21Z | sn51 commit touches scoring: Validator: no Sysbox upgrade on a host that runs an Engy container (#… |
| `sn67:scoring_commit:2026-12-08T05:35:09Z` | 67 | SCORING_COMMIT | 2026-12-08T17:00:21Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261208.post5 |
| `sn71:scoring_commit:2026-12-08T08:08:20Z` | 71 | SCORING_COMMIT | 2026-12-08T17:00:21Z | sn71 commit touches scoring: Measure the reviewed two-payer collection validation rule |
| `sn81:scoring_commit:2026-12-08T14:08:41Z` | 81 | SCORING_COMMIT | 2026-12-08T17:00:21Z | sn81 commit touches scoring: fix(base): a prompt every miner hands back is exhausted, so the base … |
| `sn90:scoring_commit:2026-12-08T16:44:46Z` | 90 | SCORING_COMMIT | 2026-12-08T17:00:21Z | sn90 commit touches scoring: fix(validator): pyproject version matches version.py (1.4.6) (#38) |
| `sn97:scoring_commit:2026-12-08T13:49:28Z` | 97 | SCORING_COMMIT | 2026-12-08T17:00:21Z | sn97 commit touches scoring: fix(validation): every tensor keeps genesis's type |
| `sn117:release:everycli v1.3.8` | 117 | RELEASE | 2026-12-08T17:00:21Z | sn117 released everycli v1.3.8 |
| `sn127:release:Release 50ba755` | 127 | RELEASE | 2026-12-08T17:00:21Z | sn127 released Release 50ba755 |
| `sn9:release:v4.14.2` | 9 | RELEASE | 2026-12-09T02:31:37Z | sn9 released v4.14.2 |
| `sn25:release:v2026.12.8-1119783590` | 25 | RELEASE | 2026-12-09T02:31:37Z | sn25 released v2026.12.8-1119783590 |
| `sn53:scoring_commit:2026-12-09T00:55:38Z` | 53 | SCORING_COMMIT | 2026-12-09T02:31:37Z | sn53 commit touches scoring: Merge pull request #74 from hanlinai/feat/tee-miner-dp-rank |
| `sn71:scoring_commit:2026-12-09T00:39:50Z` | 71 | SCORING_COMMIT | 2026-12-09T02:31:37Z | sn71 commit touches scoring: Add SN71 GTM workflow evaluation rosters and approve 888/889 queue sc… |
| `sn78:scoring_commit:2026-12-08T18:25:42Z` | 78 | SCORING_COMMIT | 2026-12-09T02:31:37Z | sn78 commit touches scoring: README: subnet 78 on mainnet, outside miners live since 2026-12-08 |
| `sn82:scoring_commit:2026-12-08T09:13:07Z` | 82 | SCORING_COMMIT | 2026-12-09T02:31:37Z | sn82 commit touches scoring: Validate real owner attribution and preserve published journal identi… |
| `sn90:release:v1.5.0` | 90 | RELEASE | 2026-12-09T02:31:37Z | sn90 released v1.5.0 |
| `sn90:scoring_commit:2026-12-08T19:33:50Z` | 90 | SCORING_COMMIT | 2026-12-09T02:31:37Z | sn90 commit touches scoring: feat(validator): v1.5.0 — SDK 11.3.8, digest-pinned base, emission an… |
| `sn117:scoring_commit:2026-12-08T22:09:46Z` | 117 | SCORING_COMMIT | 2026-12-09T02:31:37Z | sn117 commit touches scoring: Include the Pika contract in worker images and verify coordinator cat… |
| `sn25:release:v2026.12.8-1119934620` | 25 | RELEASE | 2026-12-09T15:35:01Z | sn25 released v2026.12.8-1119934620 |
| `sn25:scoring_commit:2026-12-09T03:47:43Z` | 25 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn25 commit touches scoring: Add cli/operatorlist: the owner's tool to sign and verify the operato… |
| `sn42:release:v0.6.44` | 42 | RELEASE | 2026-12-09T15:35:01Z | sn42 released v0.6.44 |
| `sn42:scoring_commit:2026-12-08T15:42:33Z` | 42 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn42 commit touches scoring: miner: a model provider's error is never submitted as the builder's s… |
| `sn51:release:lium-protocol-v2.20.0` | 51 | RELEASE | 2026-12-09T15:35:01Z | sn51 released lium-protocol-v2.20.0 |
| `sn51:scoring_commit:2026-12-09T13:32:28Z` | 51 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn51 commit touches scoring: DAH-7308 - [P1] Validator: a gone pod container is read as absent on … |
| `sn67:scoring_commit:2026-12-09T02:31:46Z` | 67 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261209.post1 |
| `sn71:scoring_commit:2026-12-09T13:08:01Z` | 71 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn71 commit touches scoring: Exempt evaluation route sets from P8 correction_pair check (#1759) |
| `sn78:scoring_commit:2026-12-09T10:40:17Z` | 78 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn78 commit touches scoring: Docs: subnet 78 on mainnet, testnet 554 kept current, validator TDX f… |
| `sn81:scoring_commit:2026-12-09T14:16:03Z` | 81 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn81 commit touches scoring: Retry validated payout extrinsics after archive BadProof |
| `sn111:scoring_commit:2026-12-09T06:12:06Z` | 111 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn111 commit touches scoring: Use parallel verification with the standard duplicate-appeal backend |
| `sn116:scoring_commit:2026-12-09T13:32:23Z` | 116 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn116 commit touches scoring: Enable SN116 Carbon-JAX v3 challenges in Control Center, published_ex… |
| `sn132:scoring_commit:2026-12-09T06:03:14Z` | 132 | SCORING_COMMIT | 2026-12-09T15:35:01Z | sn132 commit touches scoring: Merge pull request #16 from kitani-inc/codex/miner-pages |
| `sn7:readme_task_diff:63e99e88d982ebb3` | 7 | README_TASK_DIFF | 2026-12-03T19:28:27Z | sn7 README task/scoring sections changed |
| `sn36:readme_task_diff:438b568c2824086b` | 36 | README_TASK_DIFF | 2026-12-03T19:28:27Z | sn36 README task/scoring sections changed |
| `sn70:readme_task_diff:8c824d175eeefd42` | 70 | README_TASK_DIFF | 2026-12-03T19:28:27Z | sn70 README task/scoring sections changed |
| `sn37:readme_task_diff:cbd05a56a96453d3` | 37 | README_TASK_DIFF | 2026-12-04T10:00:37Z | sn37 README task/scoring sections changed |
| `sn91:readme_task_diff:46e17e242550e320` | 91 | README_TASK_DIFF | 2026-12-04T10:00:37Z | sn91 README task/scoring sections changed |
| `sn131:readme_task_diff:a0ab0ba455cc47fb` | 131 | README_TASK_DIFF | 2026-12-04T10:00:37Z | sn131 README task/scoring sections changed |
| `sn37:readme_task_diff:df75d9b85e9d3466` | 37 | README_TASK_DIFF | 2026-12-04T18:59:32Z | sn37 README task/scoring sections changed |
| `sn131:readme_task_diff:f1794008c420190b` | 131 | README_TASK_DIFF | 2026-12-04T18:59:32Z | sn131 README task/scoring sections changed |
| `sn7:readme_task_diff:bcbb553825648c3f` | 7 | README_TASK_DIFF | 2026-12-05T18:45:40Z | sn7 README task/scoring sections changed |
| `sn37:readme_task_diff:02d95bca55ac25f5` | 37 | README_TASK_DIFF | 2026-12-05T18:45:40Z | sn37 README task/scoring sections changed |
| `sn42:readme_task_diff:106ec939d801bbfe` | 42 | README_TASK_DIFF | 2026-12-06T17:21:56Z | sn42 README task/scoring sections changed |
| `sn63:readme_task_diff:a34a553df0c88735` | 63 | README_TASK_DIFF | 2026-12-07T04:42:00Z | sn63 README task/scoring sections changed |
| `sn42:readme_task_diff:a045a21f2f6f4f2b` | 42 | README_TASK_DIFF | 2026-12-07T16:25:04Z | sn42 README task/scoring sections changed |
| `sn7:readme_task_diff:9168461e88d38b3e` | 7 | README_TASK_DIFF | 2026-12-08T05:19:40Z | sn7 README task/scoring sections changed |
| `sn132:readme_task_diff:766908996db79678` | 132 | README_TASK_DIFF | 2026-12-08T05:19:40Z | sn132 README task/scoring sections changed |
| `sn90:readme_task_diff:72c646c5559e786b` | 90 | README_TASK_DIFF | 2026-12-08T17:00:21Z | sn90 README task/scoring sections changed |
| `sn82:readme_task_diff:d7da46d01fff320c` | 82 | README_TASK_DIFF | 2026-12-09T02:31:37Z | sn82 README task/scoring sections changed |
| `sn90:readme_task_diff:713bced31bafb970` | 90 | README_TASK_DIFF | 2026-12-09T02:31:37Z | sn90 README task/scoring sections changed |

## RESOLVED IN THIS WINDOW

_none_
