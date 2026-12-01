# ALARMS - generated 2026-12-01T04:04:10Z, block 9624482

window: first_seen in [2026-12-01T02:49:44Z, 2026-12-01T04:04:44Z)  (60 min interval + 15 min overlap)

Report ONLY the rows under NEW SINCE LAST RUN. Rows under STILL OPEN were
already reported in an earlier window and must not be re-alarmed.

## NEW SINCE LAST RUN

| event_id | netuid | class | severity | first_seen_utc | one_line |
|---|---|---|---|---|---|
| `sn55:burn_drop:0.000` | 55 | BURN_DROP | P0 | 2026-12-01T04:04:44Z | sn55 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn102:burn_drop:0.250` | 102 | BURN_DROP | P0 | 2026-12-01T04:04:44Z | sn102 burn fell 1.000 -> 0.250 - miners can earn again |
| `sn1:release:v4.8.0` | 1 | RELEASE | P1 | 2026-12-01T04:04:44Z | sn1 released v4.8.0 |
| `sn7:scoring_commit:2026-11-30T22:38:38Z` | 7 | SCORING_COMMIT | P1 | 2026-12-01T04:04:44Z | sn7 commit touches scoring: miners can track orders & updated scoring; IDR (Idle Decay Rate) impl… |
| `sn12:release:miner-staging-2026-11-30-46514291669-468` | 12 | RELEASE | P1 | 2026-12-01T04:04:44Z | sn12 released miner-staging-2026-11-30-46514291669-468-1: feat: miner download cache (#890) |
| `sn12:scoring_commit:2026-11-30T21:12:38Z` | 12 | SCORING_COMMIT | P1 | 2026-12-01T04:04:44Z | sn12 commit touches scoring: feat: miner download cache (#890) |
| `sn27:scoring_commit:2026-11-30T16:43:15Z` | 27 | SCORING_COMMIT | P1 | 2026-12-01T04:04:44Z | sn27 commit touches scoring: Merge pull request #4 from Komms-protocol/task/miner-operators |
| `sn32:scoring_commit:2026-11-30T05:15:10Z` | 32 | SCORING_COMMIT | P1 | 2026-12-01T04:04:44Z | sn32 commit touches scoring: humanizer/: sync with the evaluator (ChervovNikita/humanizer_eval@c0c… |
| `sn35:release:TTedu 0.5.0` | 35 | RELEASE | P1 | 2026-12-01T04:04:44Z | sn35 released TTedu 0.5.0 |
| `sn35:scoring_commit:2026-11-30T19:29:04Z` | 35 | SCORING_COMMIT | P1 | 2026-12-01T04:04:44Z | sn35 commit touches scoring: The agency guide: a hold can cover all rewards of an agency (#9) |
| `sn42:release:v0.6.31` | 42 | RELEASE | P1 | 2026-12-01T04:04:44Z | sn42 released v0.6.31 |
| `sn51:scoring_commit:2026-12-01T03:52:28Z` | 51 | SCORING_COMMIT | P1 | 2026-12-01T04:04:44Z | sn51 commit touches scoring: DAH-7419 - [P2] Validator: no unrented incentive for nodes whose fill… |
| `sn70:scoring_commit:2026-11-30T16:49:31Z` | 70 | SCORING_COMMIT | P1 | 2026-12-01T04:04:44Z | sn70 commit touches scoring: v0.10.1: tests run the unpaused validator; package version 0.10.1 |
| `sn71:scoring_commit:2026-11-30T22:56:07Z` | 71 | SCORING_COMMIT | P1 | 2026-12-01T04:04:44Z | sn71 commit touches scoring: Merge remote-tracking branch 'origin/main' into verify/dec1-scale-both |
| `sn76:release:Ormas subnet SDK 0.0.5` | 76 | RELEASE | P1 | 2026-12-01T04:04:44Z | sn76 released Ormas subnet SDK 0.0.5 |
| `sn81:scoring_commit:2026-12-01T00:42:45Z` | 81 | SCORING_COMMIT | P1 | 2026-12-01T04:04:44Z | sn81 commit touches scoring: Merge pull request #616 from reliquadotai/feat/base-task-integration |
| `sn7:readme_task_diff:505181cfe907e7ad` | 7 | README_TASK_DIFF | P2 | 2026-12-01T04:04:44Z | sn7 README task/scoring sections changed |

### detail

- **`sn55:burn_drop:0.000`** - sn55 burn fell 1.000 -> 0.000 - miners can earn again
  - This subnet paid miners nothing and now pays. Worth a look before the field fills up.
- **`sn102:burn_drop:0.250`** - sn102 burn fell 1.000 -> 0.250 - miners can earn again
  - This subnet paid miners nothing and now pays. Worth a look before the field fills up.
- **`sn1:release:v4.8.0`** - sn1 released v4.8.0
  - published 2026-11-30T14:45:06Z (was v4.7.0)
- **`sn7:scoring_commit:2026-11-30T22:38:38Z`** - sn7 commit touches scoring: miners can track orders & updated scoring; IDR (Idle Decay Rate) impl…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn12:release:miner-staging-2026-11-30-46514291669-468`** - sn12 released miner-staging-2026-11-30-46514291669-468-1: feat: miner download cache (#890)
  - published 2026-11-30T21:12:38Z (was miner-staging-2026-11-26-45857591810-467-1: fix: stop the executor's job containers in kill_executor (#884))
- **`sn12:scoring_commit:2026-11-30T21:12:38Z`** - sn12 commit touches scoring: feat: miner download cache (#890)
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn27:scoring_commit:2026-11-30T16:43:15Z`** - sn27 commit touches scoring: Merge pull request #4 from Komms-protocol/task/miner-operators
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn32:scoring_commit:2026-11-30T05:15:10Z`** - sn32 commit touches scoring: humanizer/: sync with the evaluator (ChervovNikita/humanizer_eval@c0c…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn35:release:TTedu 0.5.0`** - sn35 released TTedu 0.5.0
  - published 2026-11-30T15:45:46Z (was TTedu 0.4.0)
- **`sn35:scoring_commit:2026-11-30T19:29:04Z`** - sn35 commit touches scoring: The agency guide: a hold can cover all rewards of an agency (#9)
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn42:release:v0.6.31`** - sn42 released v0.6.31
  - published 2026-11-30T21:10:34Z (was v0.6.30)
- **`sn51:scoring_commit:2026-12-01T03:52:28Z`** - sn51 commit touches scoring: DAH-7419 - [P2] Validator: no unrented incentive for nodes whose fill…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn70:scoring_commit:2026-11-30T16:49:31Z`** - sn70 commit touches scoring: v0.10.1: tests run the unpaused validator; package version 0.10.1
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn71:scoring_commit:2026-11-30T22:56:07Z`** - sn71 commit touches scoring: Merge remote-tracking branch 'origin/main' into verify/dec1-scale-both
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn76:release:Ormas subnet SDK 0.0.5`** - sn76 released Ormas subnet SDK 0.0.5
  - published 2026-12-01T01:35:06Z (was Ormas subnet SDK 0.0.4)
- **`sn81:scoring_commit:2026-12-01T00:42:45Z`** - sn81 commit touches scoring: Merge pull request #616 from reliquadotai/feat/base-task-integration
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn7:readme_task_diff:505181cfe907e7ad`** - sn7 README task/scoring sections changed
  - Only the task-describing headings are hashed, so badge and typo edits do not trigger this.

## STILL OPEN (already reported - do not re-alarm)

| event_id | netuid | class | first_seen_utc | one_line |
|---|---|---|---|---|
| `sn2:burn_drop:0.881` | 2 | BURN_DROP | 2026-11-24T10:13:41Z | sn2 burn fell 1.000 -> 0.881 - miners can earn again |
| `sn40:burn_drop:0.000` | 40 | BURN_DROP | 2026-11-25T23:12:10Z | sn40 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn121:burn_drop:0.500` | 121 | BURN_DROP | 2026-11-25T23:12:10Z | sn121 burn fell 1.000 -> 0.500 - miners can earn again |
| `sn129:new_subnet:b9588847` | 129 | NEW_SUBNET | 2026-11-26T05:17:33Z | NEW SUBNET sn129 "va" first seen |
| `sn70:burn_drop:0.500` | 70 | BURN_DROP | 2026-11-26T15:34:43Z | sn70 burn fell 1.000 -> 0.500 - miners can earn again |
| `sn71:burn_drop:0.989` | 71 | BURN_DROP | 2026-11-27T18:22:48Z | sn71 burn fell 1.000 -> 0.989 - miners can earn again |
| `sn91:burn_drop:0.955` | 91 | BURN_DROP | 2026-11-27T18:22:48Z | sn91 burn fell 1.000 -> 0.955 - miners can earn again |
| `sn35:burn_drop:0.700` | 35 | BURN_DROP | 2026-11-28T09:29:51Z | sn35 burn fell 1.000 -> 0.700 - miners can earn again |
| `sn76:burn_drop:0.950` | 76 | BURN_DROP | 2026-11-28T09:29:51Z | sn76 burn fell 0.999 -> 0.950 - miners can earn again |
| `sn130:new_subnet:b9604508` | 130 | NEW_SUBNET | 2026-11-28T09:29:51Z | NEW SUBNET sn130 "sha" first seen |
| `sn71:burn_drop:0.959` | 71 | BURN_DROP | 2026-11-28T17:50:23Z | sn71 burn fell 0.999 -> 0.959 - miners can earn again |
| `sn91:burn_drop:0.950` | 91 | BURN_DROP | 2026-11-28T17:50:23Z | sn91 burn fell 1.000 -> 0.950 - miners can earn again |
| `sn2:burn_drop:0.268` | 2 | BURN_DROP | 2026-11-28T23:37:57Z | sn2 burn fell 1.000 -> 0.268 - miners can earn again |
| `sn91:burn_drop:0.959` | 91 | BURN_DROP | 2026-11-29T03:58:57Z | sn91 burn fell 1.000 -> 0.959 - miners can earn again |
| `sn107:mechanism_added:1to2` | 107 | MECHANISM_ADDED | 2026-11-29T13:15:07Z | sn107 now runs 2 incentive mechanisms (was 1) |
| `sn131:new_subnet:b9620081` | 131 | NEW_SUBNET | 2026-11-30T13:24:34Z | NEW SUBNET sn131 "ssa" first seen |
| `sn51:release:executor-v1.196` | 51 | RELEASE | 2026-11-24T10:13:41Z | sn51 released executor-v1.196 |
| `sn51:scoring_commit:2026-11-24T09:17:23Z` | 51 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn51 commit touches scoring: DAH-6847 - [P4] Validator: a GPU whose clock reset fails before a cre… |
| `sn56:scoring_commit:2026-11-24T02:50:01Z` | 56 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn56 commit touches scoring: Bound the database use of the per-miner boss comparisons (#1464) |
| `sn61:release:4.11.1` | 61 | RELEASE | 2026-11-24T10:13:41Z | sn61 released 4.11.1 |
| `sn61:scoring_commit:2026-11-24T08:10:44Z` | 61 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn61 commit touches scoring: feat: update bot virus challenge configuration and incentives |
| `sn70:scoring_commit:2026-11-24T03:24:26Z` | 70 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn70 commit touches scoring: Merge pull request #211 from fugal-ai/docs/miner-guide-missing-row |
| `sn71:scoring_commit:2026-11-24T09:29:58Z` | 71 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn71 commit touches scoring: Authorize bounded fixed correction quotes after ordinary reward cutove |
| `sn82:scoring_commit:2026-11-24T06:05:34Z` | 82 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn82 commit touches scoring: Document live Mainnet V2.1 scoring |
| `sn91:scoring_commit:2026-11-24T09:25:44Z` | 91 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn91 commit touches scoring: feat(laned): WB27 lane B miner levers, 12 h legs, token/hour limits, … |
| `sn98:scoring_commit:2026-11-24T04:57:47Z` | 98 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn98 commit touches scoring: feat: add light validator mode that copies the main validator's weigh… |
| `sn99:scoring_commit:2026-11-23T18:56:12Z` | 99 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn99 commit touches scoring: Board: the champion's match row shows its scores on benchmarks added … |
| `sn116:scoring_commit:2026-11-24T09:00:58Z` | 116 | SCORING_COMMIT | 2026-11-24T10:13:41Z | sn116 commit touches scoring: miner_lookup re-run charged: release LINT_DIFF_2dd8f459.diff (sha256 … |
| `sn117:release:everycli v1.3.0` | 117 | RELEASE | 2026-11-24T10:13:41Z | sn117 released everycli v1.3.0 |
| `sn12:release:validator-staging-2026-11-24-45412581463` | 12 | RELEASE | 2026-11-24T20:45:14Z | sn12 released validator-staging-2026-11-24-45412581463-636-1: feat: added always_on__cpu__2c__4gb executor class (#865) (#881) |
| `sn39:scoring_commit:2026-11-24T16:04:31Z` | 39 | SCORING_COMMIT | 2026-11-24T20:45:14Z | sn39 commit touches scoring: Merge pull request #34 from kokoahdotcom/kokoah-dev/validator-setup |
| `sn42:scoring_commit:2026-11-24T15:24:55Z` | 42 | SCORING_COMMIT | 2026-11-24T20:45:14Z | sn42 commit touches scoring: miner prompt: a community model comes from a site whose terms allow a… |
| `sn50:release:1.16.0` | 50 | RELEASE | 2026-11-24T20:45:14Z | sn50 released 1.16.0 |
| `sn50:scoring_commit:2026-11-24T17:12:09Z` | 50 | SCORING_COMMIT | 2026-11-24T20:45:14Z | sn50 commit touches scoring: Add a synth-miner Claude Code skill and a one-go GCP miner deploy (#35 |
| `sn51:scoring_commit:2026-11-24T15:29:13Z` | 51 | SCORING_COMMIT | 2026-11-24T20:45:14Z | sn51 commit touches scoring: DAH-7069 - Validator: log VerifyX per-test times, wave duration and C… |
| `sn61:scoring_commit:2026-11-24T11:24:25Z` | 61 | SCORING_COMMIT | 2026-11-24T20:45:14Z | sn61 commit touches scoring: docs: update Bot Virus challenge documentation and navigation for v2 |
| `sn71:scoring_commit:2026-11-24T18:53:32Z` | 71 | SCORING_COMMIT | 2026-11-24T20:45:14Z | sn71 commit touches scoring: Verify retired champion weights before collection payouts start |
| `sn91:scoring_commit:2026-11-24T13:36:13Z` | 91 | SCORING_COMMIT | 2026-11-24T20:45:14Z | sn91 commit touches scoring: feat(miner): lane-b test previews with the validators' judge_expert_s… |
| `sn92:release:v1.2.0-rc11.post8.19` | 92 | RELEASE | 2026-11-24T20:45:14Z | sn92 released v1.2.0-rc11.post8.19 |
| `sn99:scoring_commit:2026-11-24T15:15:25Z` | 99 | SCORING_COMMIT | 2026-11-24T20:45:14Z | sn99 commit touches scoring: Evaluation-host transfers resume a cut file instead of starting over;… |
| `sn116:scoring_commit:2026-11-24T17:30:47Z` | 116 | SCORING_COMMIT | 2026-11-24T20:45:14Z | sn116 commit touches scoring: King hand-over: the previous king's miner starts a fresh decay clock … |
| `sn117:release:everycli v1.3.2` | 117 | RELEASE | 2026-11-24T20:45:14Z | sn117 released everycli v1.3.2 |
| `sn25:scoring_commit:2026-11-24T21:59:07Z` | 25 | SCORING_COMMIT | 2026-11-25T03:48:50Z | sn25 commit touches scoring: Merge docs/validator-rate-class-1125: the operator guide says how the… |
| `sn51:scoring_commit:2026-11-24T23:35:30Z` | 51 | SCORING_COMMIT | 2026-11-25T03:48:50Z | sn51 commit touches scoring: DAH-6876 - [P4] Validator: our own s3fs volume plugin on current s3fs… |
| `sn53:scoring_commit:2026-11-25T01:18:15Z` | 53 | SCORING_COMMIT | 2026-11-25T03:48:50Z | sn53 commit touches scoring: Merge pull request #68 from hanlinai/feat/miner-health-load-urls |
| `sn56:scoring_commit:2026-11-24T22:52:06Z` | 56 | SCORING_COMMIT | 2026-11-25T03:48:50Z | sn56 commit touches scoring: Remove organic task endpoints and unused validator routes (#1467) |
| `sn66:release:v2026.11.25` | 66 | RELEASE | 2026-11-25T03:48:50Z | sn66 released v2026.11.25 |
| `sn70:release:image-v2026.11.24 (SUPERSEDED by image-v` | 70 | RELEASE | 2026-11-25T03:48:50Z | sn70 released image-v2026.11.24 (SUPERSEDED by image-v2026.11.24b, do not use) |
| `sn70:scoring_commit:2026-11-25T02:32:34Z` | 70 | SCORING_COMMIT | 2026-11-25T03:48:50Z | sn70 commit touches scoring: v5: pay miners half the miner emission; the other half burns every epo |
| `sn71:scoring_commit:2026-11-24T23:36:29Z` | 71 | SCORING_COMMIT | 2026-11-25T03:48:50Z | sn71 commit touches scoring: Advance a verified settled pilot into one bounded reference cohort |
| `sn91:scoring_commit:2026-11-25T02:21:59Z` | 91 | SCORING_COMMIT | 2026-11-25T03:48:50Z | sn91 commit touches scoring: fix(validator): offloaded bench sweeps resolve uv on the host (#903) … |
| `sn111:scoring_commit:2026-11-25T02:02:53Z` | 111 | SCORING_COMMIT | 2026-11-25T03:48:50Z | sn111 commit touches scoring: Include replay driver used by scientific launch verification |
| `sn116:scoring_commit:2026-11-24T22:36:14Z` | 116 | SCORING_COMMIT | 2026-11-25T03:48:50Z | sn116 commit touches scoring: Motor 1.8 switch: the miner texts that state the score (MINING.md, th… |
| `sn12:release:validator-staging-2026-11-25-45557483497` | 12 | RELEASE | 2026-11-25T14:12:53Z | sn12 released validator-staging-2026-11-25-45557483497-637-1: feat: allow commitments up to 512 bytes (#880) |
| `sn22:scoring_commit:2026-11-25T09:37:24Z` | 22 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn22 commit touches scoring: fix(task-api): the signed log, anchors, verdicts, final verdicts, vot… |
| `sn25:scoring_commit:2026-11-25T06:15:46Z` | 25 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn25 commit touches scoring: Merge docs/validator-data-grant-1125: the operator guide says an admi… |
| `sn26:scoring_commit:2026-11-25T13:27:38Z` | 26 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn26 commit touches scoring: Report: round the displayed score |
| `sn28:release:v0.6.1` | 28 | RELEASE | 2026-11-25T14:12:53Z | sn28 released v0.6.1 |
| `sn40:scoring_commit:2026-11-25T13:58:42Z` | 40 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn40 commit touches scoring: Merge pull request #20 from RalphLabsAI/feat/reward-allocation |
| `sn51:release:executor-v1.198` | 51 | RELEASE | 2026-11-25T14:12:53Z | sn51 released executor-v1.198 |
| `sn51:scoring_commit:2026-11-25T11:35:09Z` | 51 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn51 commit touches scoring: DAH-6967 - [P3] Validator: a rented pod read while its files go back … |
| `sn56:scoring_commit:2026-11-25T12:39:19Z` | 56 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn56 commit touches scoring: Update roadmap: reward split and GRPO task revamp (#1471) |
| `sn67:scoring_commit:2026-11-24T11:14:02Z` | 67 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261124.post0 |
| `sn71:scoring_commit:2026-11-25T07:29:04Z` | 71 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn71 commit touches scoring: Merge pull request #1374 from leadpoet/docs/miner-collection-price-ru… |
| `sn94:scoring_commit:2026-11-25T11:51:05Z` | 94 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn94 commit touches scoring: Check the signed approved list in verify_receipts.py (AB#968, plan PR… |
| `sn99:scoring_commit:2026-11-24T16:43:07Z` | 99 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn99 commit touches scoring: Evaluation machines hold the benchmarks of every rules version of the… |
| `sn116:scoring_commit:2026-11-25T04:10:17Z` | 116 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn116 commit touches scoring: The published reader reads an absent tasks_per_epoch as every task, a… |
| `sn120:scoring_commit:2026-11-25T04:00:06Z` | 120 | SCORING_COMMIT | 2026-11-25T14:12:53Z | sn120 commit touches scoring: Merge pull request #322 from AffineFoundation/bb/miner-kl-local |
| `sn39:scoring_commit:2026-11-25T14:35:44Z` | 39 | SCORING_COMMIT | 2026-11-25T23:12:10Z | sn39 commit touches scoring: state that spot fills count for the volume reward from 2026-11-27 |
| `sn51:scoring_commit:2026-11-25T15:01:23Z` | 51 | SCORING_COMMIT | 2026-11-25T23:12:10Z | sn51 commit touches scoring: DAH-6683 - [P0] Validator backup, restore and login check run only it… |
| `sn53:scoring_commit:2026-11-25T14:51:22Z` | 53 | SCORING_COMMIT | 2026-11-25T23:12:10Z | sn53 commit touches scoring: Merge pull request #69 from hanlinai/feat/miner-first-chunk-usage |
| `sn111:scoring_commit:2026-11-25T14:30:50Z` | 111 | SCORING_COMMIT | 2026-11-25T23:12:10Z | sn111 commit touches scoring: Activate staged experimental scientific scoring with shared concurrenc |
| `sn117:release:everycli v1.3.3` | 117 | RELEASE | 2026-11-25T23:12:10Z | sn117 released everycli v1.3.3 |
| `sn127:release:Release eb41ab3` | 127 | RELEASE | 2026-11-25T23:12:10Z | sn127 released Release eb41ab3 |
| `sn25:scoring_commit:2026-11-26T00:03:59Z` | 25 | SCORING_COMMIT | 2026-11-26T05:17:33Z | sn25 commit touches scoring: Merge miner-update-sn-feed: miner self-updates from urfoundation/sn r… |
| `sn30:scoring_commit:2026-11-11T11:39:54Z` | 30 | SCORING_COMMIT | 2026-11-26T05:17:33Z | sn30 commit touches scoring: feat(scoring): weight 30d EMAs by maturity in the blended score (2045… |
| `sn51:release:executor-v1.199` | 51 | RELEASE | 2026-11-26T05:17:33Z | sn51 released executor-v1.199 |
| `sn51:scoring_commit:2026-11-26T04:19:12Z` | 51 | SCORING_COMMIT | 2026-11-26T05:17:33Z | sn51 commit touches scoring: DAH-7109 - [P4] Validator stale-container cleanup: one SSH call per w… |
| `sn67:scoring_commit:2026-11-25T11:19:12Z` | 67 | SCORING_COMMIT | 2026-11-26T05:17:33Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261125.post4 |
| `sn70:scoring_commit:2026-11-26T00:53:59Z` | 70 | SCORING_COMMIT | 2026-11-26T05:17:33Z | sn70 commit touches scoring: Merge pull request #218 from fugal-ai/ops/validator-autoupdate |
| `sn71:scoring_commit:2026-11-26T02:52:24Z` | 71 | SCORING_COMMIT | 2026-11-26T05:17:33Z | sn71 commit touches scoring: Merge pull request #1378 from leadpoet/feat/pay-verified-collection |
| `sn82:scoring_commit:2026-11-26T01:05:42Z` | 82 | SCORING_COMMIT | 2026-11-26T05:17:33Z | sn82 commit touches scoring: Use live runtime metadata for miner report submissions |
| `sn91:scoring_commit:2026-11-25T23:31:05Z` | 91 | SCORING_COMMIT | 2026-11-26T05:17:33Z | sn91 commit touches scoring: feat(pool): pool_d takes lane A's selection from the sha-verified sna… |
| `sn14:scoring_commit:2026-11-24T10:33:33Z` | 14 | SCORING_COMMIT | 2026-11-26T15:34:43Z | sn14 commit touches scoring: Start the scored span at the cold-round release and grade every load'… |
| `sn42:release:v0.6.27` | 42 | RELEASE | 2026-11-26T15:34:43Z | sn42 released v0.6.27 |
| `sn42:scoring_commit:2026-11-26T10:18:12Z` | 42 | SCORING_COMMIT | 2026-11-26T15:34:43Z | sn42 commit touches scoring: miners: work an improvement job; the practice command and the second … |
| `sn51:release:executor-v1.201` | 51 | RELEASE | 2026-11-26T15:34:43Z | sn51 released executor-v1.201 |
| `sn51:scoring_commit:2026-11-26T10:12:10Z` | 51 | SCORING_COMMIT | 2026-11-26T15:34:43Z | sn51 commit touches scoring: DAH-7044 - [P4] Validation: a node is listed only after a rental prob… |
| `sn67:scoring_commit:2026-11-26T08:41:17Z` | 67 | SCORING_COMMIT | 2026-11-26T15:34:43Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261126.post0 |
| `sn81:scoring_commit:2026-11-26T14:21:56Z` | 81 | SCORING_COMMIT | 2026-11-26T15:34:43Z | sn81 commit touches scoring: Merge pull request #583 from reliquadotai/fix/restart-keeps-miners |
| `sn91:scoring_commit:2026-11-26T08:47:43Z` | 91 | SCORING_COMMIT | 2026-11-26T15:34:43Z | sn91 commit touches scoring: fix(trainer): lane B judge + merge scores on the eval pod (WB27, stac… |
| `sn116:scoring_commit:2026-11-26T08:59:32Z` | 116 | SCORING_COMMIT | 2026-11-26T15:34:43Z | sn116 commit touches scoring: An overlay dispatch for a Challenge the image registry declares, with… |
| `sn12:release:miner-staging-2026-11-26-45857591810-467` | 12 | RELEASE | 2026-11-27T00:03:58Z | sn12 released miner-staging-2026-11-26-45857591810-467-1: fix: stop the executor's job containers in kill_executor (#884) |
| `sn51:release:watchtower-v1.2.5` | 51 | RELEASE | 2026-11-27T00:03:58Z | sn51 released watchtower-v1.2.5 |
| `sn51:scoring_commit:2026-11-26T22:03:47Z` | 51 | SCORING_COMMIT | 2026-11-27T00:03:58Z | sn51 commit touches scoring: DAH-5238 - [P4] Validator reads liumd's containerd-store disk fields … |
| `sn71:scoring_commit:2026-11-26T22:01:56Z` | 71 | SCORING_COMMIT | 2026-11-27T00:03:58Z | sn71 commit touches scoring: Explain consensus-based payouts before a miner signs a funding offer |
| `sn90:scoring_commit:2026-11-26T17:29:48Z` | 90 | SCORING_COMMIT | 2026-11-27T00:03:58Z | sn90 commit touches scoring: docs(attestation): registry-lookup verification + current+previous re… |
| `sn94:scoring_commit:2026-11-26T20:14:02Z` | 94 | SCORING_COMMIT | 2026-11-27T00:03:58Z | sn94 commit touches scoring: Roll guest-TLS and miner-mode sealed hotels (chi-ur-2) (#768) |
| `sn116:scoring_commit:2026-11-26T23:47:03Z` | 116 | SCORING_COMMIT | 2026-11-27T00:03:58Z | sn116 commit touches scoring: Merge miner error rows 630c36c4 onto the docs restack 2272a51a (owner… |
| `sn117:release:everycli v1.3.4` | 117 | RELEASE | 2026-11-27T00:03:58Z | sn117 released everycli v1.3.4 |
| `sn30:release:v0.1.4 — Archive resilience and horizon-` | 30 | RELEASE | 2026-11-27T08:16:24Z | sn30 released v0.1.4 — Archive resilience and horizon-maturity blend, protocol 2045 |
| `sn51:release:executor-v1.202` | 51 | RELEASE | 2026-11-27T08:16:24Z | sn51 released executor-v1.202 |
| `sn51:scoring_commit:2026-11-27T07:53:24Z` | 51 | SCORING_COMMIT | 2026-11-27T08:16:24Z | sn51 commit touches scoring: DAH-7201 - [P4] Validator: report a restarting rented container in it… |
| `sn61:release:4.12.0` | 61 | RELEASE | 2026-11-27T08:16:24Z | sn61 released 4.12.0 |
| `sn61:scoring_commit:2026-11-27T06:01:39Z` | 61 | SCORING_COMMIT | 2026-11-27T08:16:24Z | sn61 commit touches scoring: refactor: update bot virus challenge version and increase incentive w… |
| `sn71:scoring_commit:2026-11-27T07:29:52Z` | 71 | SCORING_COMMIT | 2026-11-27T08:16:24Z | sn71 commit touches scoring: Run standing funded experiments and verify completed work separately … |
| `sn91:scoring_commit:2026-11-27T01:40:59Z` | 91 | SCORING_COMMIT | 2026-11-27T08:16:24Z | sn91 commit touches scoring: fix(lane-d): public half throughput: warm sweep, parallel reads, scor… |
| `sn116:scoring_commit:2026-11-27T01:56:58Z` | 116 | SCORING_COMMIT | 2026-11-27T08:16:24Z | sn116 commit touches scoring: fix(rewards): fix SN116 Subtensor chain reads and commit-reveal tempo… |
| `sn127:release:Release d92abe3` | 127 | RELEASE | 2026-11-27T08:16:24Z | sn127 released Release d92abe3 |
| `sn25:release:v2026.11.27-1110314090` | 25 | RELEASE | 2026-11-28T09:29:51Z | sn25 released v2026.11.27-1110314090 |
| `sn25:scoring_commit:2026-11-28T01:57:12Z` | 25 | SCORING_COMMIT | 2026-11-28T09:29:51Z | sn25 commit touches scoring: Merge feat/pkg-managed-update-1128: a package-managed miner is update… |
| `sn35:scoring_commit:2026-11-28T04:12:36Z` | 35 | SCORING_COMMIT | 2026-11-28T09:29:51Z | sn35 commit touches scoring: The validator guide says how to publish the Google app, so the YouTub… |
| `sn37:scoring_commit:2026-11-28T03:05:52Z` | 37 | SCORING_COMMIT | 2026-11-28T09:29:51Z | sn37 commit touches scoring: docs: record the runtime 497 serving and funding client verification |
| `sn56:scoring_commit:2026-11-28T07:30:58Z` | 56 | SCORING_COMMIT | 2026-11-28T09:29:51Z | sn56 commit touches scoring: Incoming change: image eval update and harder synthetic image tasks (… |
| `sn61:scoring_commit:2026-11-28T03:01:20Z` | 61 | SCORING_COMMIT | 2026-11-28T09:29:51Z | sn61 commit touches scoring: docs: update the documentation of ada challenge |
| `sn71:scoring_commit:2026-11-28T06:33:22Z` | 71 | SCORING_COMMIT | 2026-11-28T09:29:51Z | sn71 commit touches scoring: Verify registered programs end to end and avoid starting unfunded lane |
| `sn81:scoring_commit:2026-11-28T04:59:39Z` | 81 | SCORING_COMMIT | 2026-11-28T09:29:51Z | sn81 commit touches scoring: Merge pull request #601 from reliquadotai/feat/rl-like-any-task |
| `sn91:release:worker-v2.1.0-mkt-rc3` | 91 | RELEASE | 2026-11-28T09:29:51Z | sn91 released worker-v2.1.0-mkt-rc3 |
| `sn91:scoring_commit:2026-11-28T05:25:21Z` | 91 | SCORING_COMMIT | 2026-11-28T09:29:51Z | sn91 commit touches scoring: feat(lanes): miner-visible queue reasons and settled verdicts (WB27) … |
| `sn111:release:v2.1.0` | 111 | RELEASE | 2026-11-28T09:29:51Z | sn111 released v2.1.0 |
| `sn117:release:everycli v1.3.5` | 117 | RELEASE | 2026-11-28T09:29:51Z | sn117 released everycli v1.3.5 |
| `sn25:release:v2026.11.28-1110821730` | 25 | RELEASE | 2026-11-28T17:50:23Z | sn25 released v2026.11.28-1110821730 |
| `sn91:scoring_commit:2026-11-28T16:13:48Z` | 91 | SCORING_COMMIT | 2026-11-28T17:50:23Z | sn91 commit touches scoring: fix(marketcast): the MarketCast pod runs the validator's shipped rele… |
| `sn120:scoring_commit:2026-11-28T13:30:30Z` | 120 | SCORING_COMMIT | 2026-11-28T17:50:23Z | sn120 commit touches scoring: Model merge_after_confirm in miner-facing Params |
| `sn129:scoring_commit:2026-11-28T13:53:13Z` | 129 | SCORING_COMMIT | 2026-11-28T17:50:23Z | sn129 commit touches scoring: Pin validator build 84 and give the one time move to 0.11.0 (#248) |
| `sn15:scoring_commit:2026-11-28T22:11:46Z` | 15 | SCORING_COMMIT | 2026-11-28T23:37:57Z | sn15 commit touches scoring: refactor: split validator main.py into cohesive modules and tighten s… |
| `sn25:release:v2026.11.28-1111074470` | 25 | RELEASE | 2026-11-28T23:37:57Z | sn25 released v2026.11.28-1111074470 |
| `sn82:scoring_commit:2026-11-28T18:51:11Z` | 82 | SCORING_COMMIT | 2026-11-28T23:37:57Z | sn82 commit touches scoring: Release faster miner reporting, proxy attribution, and daily assignmen |
| `sn91:scoring_commit:2026-11-28T22:42:54Z` | 91 | SCORING_COMMIT | 2026-11-28T23:37:57Z | sn91 commit touches scoring: feat(eval): scoring pad mask — short histories masked, not edge-padde… |
| `sn93:scoring_commit:2026-11-28T21:13:06Z` | 93 | SCORING_COMMIT | 2026-11-28T23:37:57Z | sn93 commit touches scoring: feat(validator)!: score briefs as separate requirements with complian… |
| `sn37:scoring_commit:2026-11-29T02:54:07Z` | 37 | SCORING_COMMIT | 2026-11-29T03:58:57Z | sn37 commit touches scoring: feat(miner): review the ServeAxon call at runtime 481 |
| `sn56:scoring_commit:2026-11-29T03:18:50Z` | 56 | SCORING_COMMIT | 2026-11-29T03:58:57Z | sn56 commit touches scoring: Incoming change: place shares that reward beating the boss (#1484) |
| `sn71:scoring_commit:2026-11-29T03:07:56Z` | 71 | SCORING_COMMIT | 2026-11-29T03:58:57Z | sn71 commit touches scoring: Merge pull request #1414 from leadpoet/audit/miner-costs-20261129 |
| `sn91:scoring_commit:2026-11-29T02:35:19Z` | 91 | SCORING_COMMIT | 2026-11-29T03:58:57Z | sn91 commit touches scoring: Lane C judge: progress in the validator log, no cut-off while it work… |
| `sn25:release:v2026.11.28-1111314070` | 25 | RELEASE | 2026-11-29T13:15:07Z | sn25 released v2026.11.28-1111314070 |
| `sn37:scoring_commit:2026-11-29T11:55:31Z` | 37 | SCORING_COMMIT | 2026-11-29T13:15:07Z | sn37 commit touches scoring: Support managed SAE submissions in the public miner (#40) |
| `sn42:release:v0.6.29` | 42 | RELEASE | 2026-11-29T13:15:07Z | sn42 released v0.6.29 |
| `sn42:scoring_commit:2026-11-29T12:56:36Z` | 42 | SCORING_COMMIT | 2026-11-29T13:15:07Z | sn42 commit touches scoring: release 0.6.29: one change request per part reaches the miners |
| `sn67:scoring_commit:2026-11-27T07:50:41Z` | 67 | SCORING_COMMIT | 2026-11-29T13:15:07Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261127.post2 |
| `sn71:scoring_commit:2026-11-29T06:51:20Z` | 71 | SCORING_COMMIT | 2026-11-29T13:15:07Z | sn71 commit touches scoring: Keep verified packs when only non-exportable siblings change |
| `sn81:scoring_commit:2026-11-29T06:44:00Z` | 81 | SCORING_COMMIT | 2026-11-29T13:15:07Z | sn81 commit touches scoring: feat(customer-env): agentic examples play on the reward host's local … |
| `sn91:scoring_commit:2026-11-29T11:47:00Z` | 91 | SCORING_COMMIT | 2026-11-29T13:15:07Z | sn91 commit touches scoring: Lane D T7: measure 32k–128k on the eval host that scores lane D (#1026 |
| `sn93:scoring_commit:2026-11-29T06:41:47Z` | 93 | SCORING_COMMIT | 2026-11-29T13:15:07Z | sn93 commit touches scoring: fix(validator): bound the unpaid cap baseline by max_count (#184) |
| `sn107:scoring_commit:2026-11-29T05:24:02Z` | 107 | SCORING_COMMIT | 2026-11-29T13:15:07Z | sn107 commit touches scoring: Merge pull request #44 from minos-protocol/feat/im2-app-miners-treasur |
| `sn27:scoring_commit:2026-11-29T16:37:24Z` | 27 | SCORING_COMMIT | 2026-11-29T21:24:59Z | sn27 commit touches scoring: Merge pull request #2 from Komms-protocol/task/light-validator |
| `sn42:release:v0.6.30` | 42 | RELEASE | 2026-11-29T21:24:59Z | sn42 released v0.6.30 |
| `sn51:scoring_commit:2026-11-29T13:35:39Z` | 51 | SCORING_COMMIT | 2026-11-29T21:24:59Z | sn51 commit touches scoring: DAH-7077 - [P2] Validator: never wipe a volume a backup or restore is… |
| `sn70:release:validator-v0.9.0` | 70 | RELEASE | 2026-11-29T21:24:59Z | sn70 released validator-v0.9.0 |
| `sn70:scoring_commit:2026-11-27T18:20:40Z` | 70 | SCORING_COMMIT | 2026-11-29T21:24:59Z | sn70 commit touches scoring: walk: miner guide as a new miner follows it; status shows provider ch… |
| `sn71:scoring_commit:2026-11-29T18:55:09Z` | 71 | SCORING_COMMIT | 2026-11-29T21:24:59Z | sn71 commit touches scoring: Merge pull request #1445 from leadpoet/fix/verify-exposed-node-reason… |
| `sn81:scoring_commit:2026-11-29T15:10:25Z` | 81 | SCORING_COMMIT | 2026-11-29T21:24:59Z | sn81 commit touches scoring: build(sandbox): pin reliquary-sandbox ab63f37, Harbor tasks of custom… |
| `sn90:scoring_commit:2026-11-29T14:11:27Z` | 90 | SCORING_COMMIT | 2026-11-29T21:24:59Z | sn90 commit touches scoring: docs(attestation): record verified Intel-PCK adapter (#22) |
| `sn120:release:v2-live-cac896e4` | 120 | RELEASE | 2026-11-29T21:24:59Z | sn120 released v2-live-cac896e4 |
| `sn11:release:v1.0.1` | 11 | RELEASE | 2026-11-30T02:52:47Z | sn11 released v1.0.1 |
| `sn11:scoring_commit:2026-11-30T01:50:56Z` | 11 | SCORING_COMMIT | 2026-11-30T02:52:47Z | sn11 commit touches scoring: Validator v1.0.1: one version everywhere (heartbeats report 1.0.1, no… |
| `sn39:scoring_commit:2026-11-30T02:12:53Z` | 39 | SCORING_COMMIT | 2026-11-30T02:52:47Z | sn39 commit touches scoring: say the volume reward counts a day's fees on that day from 2026-11-30 |
| `sn71:scoring_commit:2026-11-30T02:22:19Z` | 71 | SCORING_COMMIT | 2026-11-30T02:52:47Z | sn71 commit touches scoring: Hold undispatchable hosted student draws before miner reservations |
| `sn14:scoring_commit:2026-11-30T12:26:30Z` | 14 | SCORING_COMMIT | 2026-11-30T13:24:34Z | sn14 commit touches scoring: docs: verify the eval-cost wallet before paying |
| `sn27:scoring_commit:2026-11-30T06:20:17Z` | 27 | SCORING_COMMIT | 2026-11-30T13:24:34Z | sn27 commit touches scoring: Merge pull request #3 from Komms-protocol/task/release-key |
| `sn32:scoring_commit:2026-11-30T04:09:20Z` | 32 | SCORING_COMMIT | 2026-11-30T13:24:34Z | sn32 commit touches scoring: humanizer/: sync with the evaluator (ChervovNikita/humanizer_eval@72e… |
| `sn35:scoring_commit:2026-11-30T09:32:41Z` | 35 | SCORING_COMMIT | 2026-11-30T13:24:34Z | sn35 commit touches scoring: The changelog and the guides: a reward on hold, a change of hotkey, r… |
| `sn51:release:executor-v1.204` | 51 | RELEASE | 2026-11-30T13:24:34Z | sn51 released executor-v1.204 |
| `sn51:scoring_commit:2026-11-30T10:43:10Z` | 51 | SCORING_COMMIT | 2026-11-30T13:24:34Z | sn51 commit touches scoring: DAH-7229 - [P4] Validation: an unproven node stays held whatever stop… |
| `sn70:release:validator-v0.10.0` | 70 | RELEASE | 2026-11-30T13:24:34Z | sn70 released validator-v0.10.0 |
| `sn71:scoring_commit:2026-11-30T08:56:25Z` | 71 | SCORING_COMMIT | 2026-11-30T13:24:34Z | sn71 commit touches scoring: Merge pull request #1486 from leadpoet/perf/share-verified-refill-poll |
| `sn81:scoring_commit:2026-11-30T10:29:15Z` | 81 | SCORING_COMMIT | 2026-11-30T13:24:34Z | sn81 commit touches scoring: Merge pull request #614 from reliquadotai/fix/miner-emission-split |
| `sn91:scoring_commit:2026-11-30T10:18:52Z` | 91 | SCORING_COMMIT | 2026-11-30T13:24:34Z | sn91 commit touches scoring: feat(bench): joint multivariate scoring for GIFT-Eval/BOOM/TIME/FEV (… |
| `sn116:release:archive/pre-overhaul-2026-11-30` | 116 | RELEASE | 2026-11-30T13:24:34Z | sn116 released archive/pre-overhaul-2026-11-30 |
| `sn127:release:Release acb7f22` | 127 | RELEASE | 2026-11-30T13:24:34Z | sn127 released Release acb7f22 |
| `sn129:scoring_commit:2026-11-30T05:59:28Z` | 129 | SCORING_COMMIT | 2026-11-30T13:24:34Z | sn129 commit touches scoring: Pin validator build 85 (#249) |
| `sn39:readme_task_diff:5cdeac4cf1a1b4ef` | 39 | README_TASK_DIFF | 2026-11-24T10:13:41Z | sn39 README task/scoring sections changed |
| `sn82:readme_task_diff:123c16fec7afb63e` | 82 | README_TASK_DIFF | 2026-11-24T10:13:41Z | sn82 README task/scoring sections changed |
| `sn91:readme_task_diff:fd8a0ae169ba905a` | 91 | README_TASK_DIFF | 2026-11-24T10:13:41Z | sn91 README task/scoring sections changed |
| `sn91:readme_task_diff:412ce547772ecf5b` | 91 | README_TASK_DIFF | 2026-11-25T03:48:50Z | sn91 README task/scoring sections changed |
| `sn40:readme_task_diff:2cd1a56dd0799e4e` | 40 | README_TASK_DIFF | 2026-11-25T14:12:53Z | sn40 README task/scoring sections changed |
| `sn91:readme_task_diff:3ebcee68f1d40f73` | 91 | README_TASK_DIFF | 2026-11-25T14:12:53Z | sn91 README task/scoring sections changed |
| `sn121:readme_task_diff:818bbda8fbb171f3` | 121 | README_TASK_DIFF | 2026-11-25T23:12:10Z | sn121 README task/scoring sections changed |
| `sn42:readme_task_diff:62fb90a94c705fb4` | 42 | README_TASK_DIFF | 2026-11-26T15:34:43Z | sn42 README task/scoring sections changed |
| `sn6:readme_task_diff:a7d63b5e8f360b67` | 6 | README_TASK_DIFF | 2026-11-27T00:03:58Z | sn6 README task/scoring sections changed |
| `sn124:readme_task_diff:0e536c389e88ce2e` | 124 | README_TASK_DIFF | 2026-11-27T00:03:58Z | sn124 README task/scoring sections changed |
| `sn37:readme_task_diff:f65f6f7a75609304` | 37 | README_TASK_DIFF | 2026-11-28T09:29:51Z | sn37 README task/scoring sections changed |
| `sn42:readme_task_diff:852da1959359378d` | 42 | README_TASK_DIFF | 2026-11-29T13:15:07Z | sn42 README task/scoring sections changed |
| `sn42:readme_task_diff:bbc018b89979dd8f` | 42 | README_TASK_DIFF | 2026-11-29T21:24:59Z | sn42 README task/scoring sections changed |
| `sn39:readme_task_diff:be53f5c900ae8b04` | 39 | README_TASK_DIFF | 2026-11-30T02:52:47Z | sn39 README task/scoring sections changed |

## RESOLVED IN THIS WINDOW

_none_
