# ALARMS - generated 2026-12-17T21:09:45Z, block 9744778

window: first_seen in [2026-12-17T19:55:11Z, 2026-12-17T21:10:11Z)  (60 min interval + 15 min overlap)

Report ONLY the rows under NEW SINCE LAST RUN. Rows under STILL OPEN were
already reported in an earlier window and must not be re-alarmed.

## NEW SINCE LAST RUN

| event_id | netuid | class | severity | first_seen_utc | one_line |
|---|---|---|---|---|---|
| `sn33:burn_drop:0.000` | 33 | BURN_DROP | P0 | 2026-12-17T21:10:11Z | sn33 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn76:burn_drop:0.640` | 76 | BURN_DROP | P0 | 2026-12-17T21:10:11Z | sn76 burn fell 0.992 -> 0.640 - miners can earn again |
| `sn2:scoring_commit:2026-12-17T19:36:20Z` | 2 | SCORING_COMMIT | P1 | 2026-12-17T21:10:11Z | sn2 commit touches scoring: Merge pull request #12 from DaniLabsAI/fix/verify-pruned-epochs |
| `sn37:scoring_commit:2026-12-17T17:28:37Z` | 37 | SCORING_COMMIT | P1 | 2026-12-17T21:10:11Z | sn37 commit touches scoring: Raise the miner's catalog bounds to 4,096 admissions in 4 MiB (#56) |
| `sn71:scoring_commit:2026-12-17T19:24:51Z` | 71 | SCORING_COMMIT | P1 | 2026-12-17T21:10:11Z | sn71 commit touches scoring: Register 20 bounded workflow repair batches on existing SN71 evaluati… |
| `sn82:scoring_commit:2026-12-17T19:18:19Z` | 82 | SCORING_COMMIT | P1 | 2026-12-17T21:10:11Z | sn82 commit touches scoring: Keep forecast polling independent of scoring and maintenance |
| `sn120:scoring_commit:2026-12-17T19:44:41Z` | 120 | SCORING_COMMIT | P1 | 2026-12-17T21:10:11Z | sn120 commit touches scoring: cleanup: remove legacy pre-v2 eval, bench, priors, miner and dashboar… |
| `sn137:scoring_commit:2026-12-17T21:01:31Z` | 137 | SCORING_COMMIT | P1 | 2026-12-17T21:10:11Z | sn137 commit touches scoring: feat(validator): keep a failed job's logs in private storage |
| `sn82:readme_task_diff:4ec7f57de54c8777` | 82 | README_TASK_DIFF | P2 | 2026-12-17T21:10:11Z | sn82 README task/scoring sections changed |
| `sn137:readme_task_diff:7264bd21d94b9d3f` | 137 | README_TASK_DIFF | P2 | 2026-12-17T21:10:11Z | sn137 README task/scoring sections changed |

### detail

- **`sn33:burn_drop:0.000`** - sn33 burn fell 1.000 -> 0.000 - miners can earn again
  - This subnet paid miners nothing and now pays. Worth a look before the field fills up.
- **`sn76:burn_drop:0.640`** - sn76 burn fell 0.992 -> 0.640 - miners can earn again
  - This subnet paid miners nothing and now pays. Worth a look before the field fills up.
- **`sn2:scoring_commit:2026-12-17T19:36:20Z`** - sn2 commit touches scoring: Merge pull request #12 from DaniLabsAI/fix/verify-pruned-epochs
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn37:scoring_commit:2026-12-17T17:28:37Z`** - sn37 commit touches scoring: Raise the miner's catalog bounds to 4,096 admissions in 4 MiB (#56)
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn71:scoring_commit:2026-12-17T19:24:51Z`** - sn71 commit touches scoring: Register 20 bounded workflow repair batches on existing SN71 evaluati…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn82:scoring_commit:2026-12-17T19:18:19Z`** - sn82 commit touches scoring: Keep forecast polling independent of scoring and maintenance
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn120:scoring_commit:2026-12-17T19:44:41Z`** - sn120 commit touches scoring: cleanup: remove legacy pre-v2 eval, bench, priors, miner and dashboar…
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn137:scoring_commit:2026-12-17T21:01:31Z`** - sn137 commit touches scoring: feat(validator): keep a failed job's logs in private storage
  - Matched on the commit MESSAGE, not a file diff - weaker evidence than a release; confirm before acting.
- **`sn82:readme_task_diff:4ec7f57de54c8777`** - sn82 README task/scoring sections changed
  - Only the task-describing headings are hashed, so badge and typo edits do not trigger this.
- **`sn137:readme_task_diff:7264bd21d94b9d3f`** - sn137 README task/scoring sections changed
  - Only the task-describing headings are hashed, so badge and typo edits do not trigger this.

## STILL OPEN (already reported - do not re-alarm)

| event_id | netuid | class | first_seen_utc | one_line |
|---|---|---|---|---|
| `sn136:weights_version_bump:7` | 136 | WEIGHTS_VERSION_BUMP | 2026-12-10T22:28:23Z | sn136 weights_version 0 -> 7 |
| `sn2:burn_drop:0.757` | 2 | BURN_DROP | 2026-12-11T11:49:23Z | sn2 burn fell 1.000 -> 0.757 - miners can earn again |
| `sn137:new_subnet:b9704178` | 137 | NEW_SUBNET | 2026-12-12T05:47:08Z | NEW SUBNET sn137 "Prexon" first seen |
| `sn138:new_subnet:b9717083` | 138 | NEW_SUBNET | 2026-12-14T00:48:51Z | NEW SUBNET sn138 "glagolitic_dobro" first seen |
| `sn139:new_subnet:b9733054` | 139 | NEW_SUBNET | 2026-12-16T06:03:29Z | NEW SUBNET sn139 "Tisney" first seen |
| `sn43:burn_drop:0.000` | 43 | BURN_DROP | 2026-12-16T17:04:58Z | sn43 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn46:burn_drop:0.428` | 46 | BURN_DROP | 2026-12-16T17:04:58Z | sn46 burn fell 0.998 -> 0.428 - miners can earn again |
| `sn86:burn_drop:0.000` | 86 | BURN_DROP | 2026-12-16T17:04:58Z | sn86 burn fell 1.000 -> 0.000 - miners can earn again |
| `sn137:burn_drop:0.850` | 137 | BURN_DROP | 2026-12-16T23:25:41Z | sn137 burn fell 1.000 -> 0.850 - miners can earn again |
| `sn71:burn_drop:0.611` | 71 | BURN_DROP | 2026-12-17T03:26:54Z | sn71 burn fell 1.000 -> 0.611 - miners can earn again |
| `sn76:burn_drop:0.971` | 76 | BURN_DROP | 2026-12-17T03:26:54Z | sn76 burn fell 0.996 -> 0.971 - miners can earn again |
| `sn7:scoring_commit:2026-12-10T15:18:30Z` | 7 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn7 commit touches scoring: miners can get closed positions with signed request |
| `sn9:release:v4.14.3` | 9 | RELEASE | 2026-12-10T22:28:23Z | sn9 released v4.14.3 |
| `sn25:scoring_commit:2026-12-10T09:13:39Z` | 25 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn25 commit touches scoring: Merge fix/miner-self-register-1210: a signed-in device that never sen… |
| `sn28:release:v0.6.11-dev` | 28 | RELEASE | 2026-12-10T22:28:23Z | sn28 released v0.6.11-dev |
| `sn28:scoring_commit:2026-12-10T20:02:25Z` | 28 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn28 commit touches scoring: Validate container environment values at startup (#475) |
| `sn41:scoring_commit:2026-12-10T19:35:34Z` | 41 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn41 commit touches scoring: Merge pull request #72 from corvxai/validator-epoch-scores-api |
| `sn51:release:executor-v1.215` | 51 | RELEASE | 2026-12-10T22:28:23Z | sn51 released executor-v1.215 |
| `sn51:scoring_commit:2026-12-10T18:52:32Z` | 51 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn51 commit touches scoring: DAH-7623 - [P2] Validator: map the new host readings and test the ven… |
| `sn53:scoring_commit:2026-12-10T09:56:41Z` | 53 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn53 commit touches scoring: Merge pull request #75 from hanlinai/fix/tee-miner-attn-dp-size |
| `sn67:scoring_commit:2026-12-10T06:38:12Z` | 67 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261210.post0 |
| `sn70:release:validator-v0.15.0 (Protocol v5.4)` | 70 | RELEASE | 2026-12-10T22:28:23Z | sn70 released validator-v0.15.0 (Protocol v5.4) |
| `sn71:scoring_commit:2026-12-10T21:57:30Z` | 71 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn71 commit touches scoring: Sign and verify SN71 weights on Finney runtime 501 |
| `sn78:scoring_commit:2026-12-10T19:17:36Z` | 78 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn78 commit touches scoring: Move the TAO Gateway code to an archive branch, 11 outside miners |
| `sn81:scoring_commit:2026-12-10T08:48:55Z` | 81 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn81 commit touches scoring: Merge pull request #738 from reliquadotai/fix/miner-bridged-state-pre… |
| `sn92:release:REAX Yardstick — corrected Window 3 guid` | 92 | RELEASE | 2026-12-10T22:28:23Z | sn92 released REAX Yardstick — corrected Window 3 guide |
| `sn111:release:v2.2.0` | 111 | RELEASE | 2026-12-10T22:28:23Z | sn111 released v2.2.0 |
| `sn117:release:everycli v1.4.1` | 117 | RELEASE | 2026-12-10T22:28:23Z | sn117 released everycli v1.4.1 |
| `sn117:scoring_commit:2026-12-10T13:55:55Z` | 117 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn117 commit touches scoring: Prepare everycli v1.4.1 and verify the default Omni video budget |
| `sn132:scoring_commit:2026-12-10T21:06:30Z` | 132 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn132 commit touches scoring: Resume load-test comparisons on a shared verified prefix |
| `sn133:scoring_commit:2026-12-10T16:02:48Z` | 133 | SCORING_COMMIT | 2026-12-10T22:28:23Z | sn133 commit touches scoring: Add signet miner winner (#10) |
| `sn7:scoring_commit:2026-12-11T00:10:00Z` | 7 | SCORING_COMMIT | 2026-12-11T11:49:23Z | sn7 commit touches scoring: 15-days window performance scoring |
| `sn25:release:v2026.12.10-1121560310` | 25 | RELEASE | 2026-12-11T11:49:23Z | sn25 released v2026.12.10-1121560310 |
| `sn27:scoring_commit:2026-12-11T05:38:40Z` | 27 | SCORING_COMMIT | 2026-12-11T11:49:23Z | sn27 commit touches scoring: Merge pull request #6 from Komms-protocol/task/burn-and-terms |
| `sn42:release:v0.6.46` | 42 | RELEASE | 2026-12-11T11:49:23Z | sn42 released v0.6.46 |
| `sn51:release:lium-protocol-v2.21.0` | 51 | RELEASE | 2026-12-11T11:49:23Z | sn51 released lium-protocol-v2.21.0 |
| `sn51:scoring_commit:2026-12-11T10:01:30Z` | 51 | SCORING_COMMIT | 2026-12-11T11:49:23Z | sn51 commit touches scoring: DAH-8124 - Validator: idle pay limit for B300, B200 and H200 is 2 sin… |
| `sn70:release:Miner image image-v2026.12.11 (archive f` | 70 | RELEASE | 2026-12-11T11:49:23Z | sn70 released Miner image image-v2026.12.11 (archive fallback) |
| `sn70:scoring_commit:2026-12-11T06:44:53Z` | 70 | SCORING_COMMIT | 2026-12-11T11:49:23Z | sn70 commit touches scoring: Merge pull request #251 from fugal-ai/fix/validator-format2-collection |
| `sn81:scoring_commit:2026-12-11T09:40:49Z` | 81 | SCORING_COMMIT | 2026-12-11T11:49:23Z | sn81 commit touches scoring: fix(contracts): a contract order contracts only the miners that bid o… |
| `sn91:scoring_commit:2026-12-10T23:35:58Z` | 91 | SCORING_COMMIT | 2026-12-11T11:49:23Z | sn91 commit touches scoring: lane C: stream the miner generator at >= 2x the recipe context (32k c… |
| `sn94:scoring_commit:2026-12-11T02:47:03Z` | 94 | SCORING_COMMIT | 2026-12-11T11:49:23Z | sn94 commit touches scoring: Key handover 2: challenge, decision and handover route (flag off, wra… |
| `sn111:scoring_commit:2026-12-11T11:27:48Z` | 111 | SCORING_COMMIT | 2026-12-11T11:49:23Z | sn111 commit touches scoring: Reuse immutable packet hashes during scientific verification |
| `sn1:release:v4.8.2` | 1 | RELEASE | 2026-12-12T05:47:08Z | sn1 released v4.8.2 |
| `sn15:release:v3.0.12: feat(validator): cost cutoff on` | 15 | RELEASE | 2026-12-12T05:47:08Z | sn15 released v3.0.12: feat(validator): cost cutoff on by default (COST_CUTOFF_MODE=on) (#431) |
| `sn15:scoring_commit:2026-12-11T16:28:59Z` | 15 | SCORING_COMMIT | 2026-12-12T05:47:08Z | sn15 commit touches scoring: feat(validator): cost cutoff on by default (COST_CUTOFF_MODE=on) (#431 |
| `sn25:release:v2026.12.11-1122102120` | 25 | RELEASE | 2026-12-12T05:47:08Z | sn25 released v2026.12.11-1122102120 |
| `sn27:scoring_commit:2026-12-11T17:11:16Z` | 27 | SCORING_COMMIT | 2026-12-12T05:47:08Z | sn27 commit touches scoring: Merge pull request #7 from Komms-protocol/task/automatic-admission-tex |
| `sn28:release:v0.6.12-dev` | 28 | RELEASE | 2026-12-12T05:47:08Z | sn28 released v0.6.12-dev |
| `sn32:scoring_commit:2026-12-12T03:15:51Z` | 32 | SCORING_COMMIT | 2026-12-12T05:47:08Z | sn32 commit touches scoring: humanizer/: sync with the evaluator (ChervovNikita/humanizer_eval@16f… |
| `sn39:scoring_commit:2026-12-11T17:11:43Z` | 39 | SCORING_COMMIT | 2026-12-12T05:47:08Z | sn39 commit touches scoring: document modify and trading from a miner's own bot |
| `sn42:release:v0.6.47` | 42 | RELEASE | 2026-12-12T05:47:08Z | sn42 released v0.6.47 |
| `sn51:scoring_commit:2026-12-11T12:12:54Z` | 51 | SCORING_COMMIT | 2026-12-12T05:47:08Z | sn51 commit touches scoring: DAH-7998 - Validator: a reboot goes on when the parked layer is unrea… |
| `sn81:scoring_commit:2026-12-12T02:38:51Z` | 81 | SCORING_COMMIT | 2026-12-12T05:47:08Z | sn81 commit touches scoring: fix(orders): one engine dtype per miner; count the allocator cache as… |
| `sn82:scoring_commit:2026-12-11T22:42:14Z` | 82 | SCORING_COMMIT | 2026-12-12T05:47:08Z | sn82 commit touches scoring: Preserve applied weights after miner registration changes (#26) |
| `sn92:release:REAX Yardstick — unresolved paired rank-` | 92 | RELEASE | 2026-12-12T05:47:08Z | sn92 released REAX Yardstick — unresolved paired rank-direction summary |
| `sn94:scoring_commit:2026-12-11T16:17:48Z` | 94 | SCORING_COMMIT | 2026-12-12T05:47:08Z | sn94 commit touches scoring: Move remaining Go pins to 1.26.12 (measured builds, verifier release)… |
| `sn111:scoring_commit:2026-12-11T12:28:40Z` | 111 | SCORING_COMMIT | 2026-12-12T05:47:08Z | sn111 commit touches scoring: Retain split task metadata and recover exact saved definitions |
| `sn25:release:v2026.12.12-1123002430` | 25 | RELEASE | 2026-12-12T21:06:20Z | sn25 released v2026.12.12-1123002430 |
| `sn27:scoring_commit:2026-12-12T20:32:12Z` | 27 | SCORING_COMMIT | 2026-12-12T21:06:20Z | sn27 commit touches scoring: Clarify the permanent HTTPS step for new miners |
| `sn37:scoring_commit:2026-12-12T20:56:12Z` | 37 | SCORING_COMMIT | 2026-12-12T21:06:20Z | sn37 commit touches scoring: Show SAE crown scorecards and compare completed attempts (#55) |
| `sn51:scoring_commit:2026-12-12T06:29:51Z` | 51 | SCORING_COMMIT | 2026-12-12T21:06:20Z | sn51 commit touches scoring: DAH-8156 Speed up validator fixtures and pin machine spec publication… |
| `sn56:scoring_commit:2026-12-12T20:35:26Z` | 56 | SCORING_COMMIT | 2026-12-12T21:06:20Z | sn56 commit touches scoring: Point Grafana link and trainer Loki default at new validator host (#1… |
| `sn71:scoring_commit:2026-12-12T17:52:17Z` | 71 | SCORING_COMMIT | 2026-12-12T21:06:20Z | sn71 commit touches scoring: Merge pull request #1877 from leadpoet/fix/report-verified-c1-task-qu… |
| `sn81:scoring_commit:2026-12-12T14:40:46Z` | 81 | SCORING_COMMIT | 2026-12-12T21:06:20Z | sn81 commit touches scoring: feat(orders): serve bridged eval jobs' prompts so miners need no env … |
| `sn116:scoring_commit:2026-12-12T12:11:50Z` | 116 | SCORING_COMMIT | 2026-12-12T21:06:20Z | sn116 commit touches scoring: Release SN116 Carbon-JAX v3.2 Wave 3A challenges, starter kits, and 8… |
| `sn129:scoring_commit:2026-12-12T15:18:20Z` | 129 | SCORING_COMMIT | 2026-12-12T21:06:20Z | sn129 commit touches scoring: Pin the 0.13.0 validator image in compose files and docs (#266) |
| `sn25:release:v2026.12.12-1123250460` | 25 | RELEASE | 2026-12-13T09:05:49Z | sn25 released v2026.12.12-1123250460 |
| `sn42:release:v0.6.48` | 42 | RELEASE | 2026-12-13T09:05:49Z | sn42 released v0.6.48 |
| `sn42:scoring_commit:2026-12-12T22:34:26Z` | 42 | SCORING_COMMIT | 2026-12-13T09:05:49Z | sn42 commit touches scoring: release 0.6.48: the miner loads only the built-in tool it names, and … |
| `sn71:scoring_commit:2026-12-13T07:34:20Z` | 71 | SCORING_COMMIT | 2026-12-13T09:05:49Z | sn71 commit touches scoring: Merge pull request #1896 from leadpoet/codex/panel-verification |
| `sn81:scoring_commit:2026-12-13T09:02:24Z` | 81 | SCORING_COMMIT | 2026-12-13T09:05:49Z | sn81 commit touches scoring: fix(sandbox): a customer task's CPU budget is its wall time on every … |
| `sn90:release:v1.6.2` | 90 | RELEASE | 2026-12-13T09:05:49Z | sn90 released v1.6.2 |
| `sn90:scoring_commit:2026-12-13T05:30:56Z` | 90 | SCORING_COMMIT | 2026-12-13T09:05:49Z | sn90 commit touches scoring: docs: validator v1.6.0 to v1.6.2 (Hopper not rewarded, Targon Target … |
| `sn91:release:laneb-v0.1.0-rc1` | 91 | RELEASE | 2026-12-13T09:05:49Z | sn91 released laneb-v0.1.0-rc1 |
| `sn116:scoring_commit:2026-12-13T08:10:36Z` | 116 | SCORING_COMMIT | 2026-12-13T09:05:49Z | sn116 commit touches scoring: dashboard: refine miner UX, frontier climb, burn labels, and self-con… |
| `sn132:scoring_commit:2026-12-13T01:08:21Z` | 132 | SCORING_COMMIT | 2026-12-13T09:05:49Z | sn132 commit touches scoring: Merge pull request #36 from kitani-inc/codex/idle-spot-verifier-retry |
| `sn21:scoring_commit:2026-12-13T14:22:06Z` | 21 | SCORING_COMMIT | 2026-12-14T00:48:51Z | sn21 commit touches scoring: test(miner stop): a stop committed in the notice week is not honoured… |
| `sn25:release:v2026.12.13-1123900360` | 25 | RELEASE | 2026-12-14T00:48:51Z | sn25 released v2026.12.13-1123900360 |
| `sn42:release:v0.6.49` | 42 | RELEASE | 2026-12-14T00:48:51Z | sn42 released v0.6.49 |
| `sn51:scoring_commit:2026-12-14T00:40:39Z` | 51 | SCORING_COMMIT | 2026-12-14T00:48:51Z | sn51 commit touches scoring: DAH-8203 - [P4] Validator pays USD targets at the chain's real miner … |
| `sn56:scoring_commit:2026-12-13T11:28:21Z` | 56 | SCORING_COMMIT | 2026-12-14T00:48:51Z | sn56 commit touches scoring: Add verifiable GRPO roadmap entries (#1524) |
| `sn71:scoring_commit:2026-12-13T23:25:25Z` | 71 | SCORING_COMMIT | 2026-12-14T00:48:51Z | sn71 commit touches scoring: Verify recovered research exports against frozen jobs and report only… |
| `sn116:scoring_commit:2026-12-13T09:12:42Z` | 116 | SCORING_COMMIT | 2026-12-14T00:48:51Z | sn116 commit touches scoring: fix(miner-bonus): auto-sync live SN116 stakes, sold/forfeited status,… |
| `sn120:scoring_commit:2026-12-13T21:30:14Z` | 120 | SCORING_COMMIT | 2026-12-14T00:48:51Z | sn120 commit touches scoring: Merge live score feed and Python client setup while preserving green … |
| `sn127:release:Release bacb835` | 127 | RELEASE | 2026-12-14T00:48:51Z | sn127 released Release bacb835 |
| `sn129:scoring_commit:2026-12-13T22:13:38Z` | 129 | SCORING_COMMIT | 2026-12-14T00:48:51Z | sn129 commit touches scoring: Pin the 0.13.2 validator image in compose files and docs (#272) |
| `sn3:scoring_commit:2026-12-14T15:00:50Z` | 3 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn3 commit touches scoring: Show scored documents during dynamic MINI sampling and support token … |
| `sn27:scoring_commit:2026-12-14T03:57:20Z` | 27 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn27 commit touches scoring: Merge pull request #9 from Komms-protocol/task/fider-23-verification-… |
| `sn51:scoring_commit:2026-12-14T13:19:29Z` | 51 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn51 commit touches scoring: DAH-8288, replay validator incentives from captured inputs (#2786) |
| `sn56:scoring_commit:2026-12-14T13:19:36Z` | 56 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn56 commit touches scoring: docs: miner policy forbids reversing task modifications instead of tr… |
| `sn61:scoring_commit:2026-12-09T07:42:35Z` | 61 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn61 commit touches scoring: docs: correct challenge status and remove stale content |
| `sn67:scoring_commit:2026-12-14T04:01:14Z` | 67 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn67 commit touches scoring: chore(validator): bump repo-owned validator version to 20261214.post1 |
| `sn70:release:validator-v0.16.0` | 70 | RELEASE | 2026-12-14T15:32:47Z | sn70 released validator-v0.16.0 |
| `sn75:scoring_commit:2026-12-09T20:11:16Z` | 75 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn75 commit touches scoring: fix(fees): refund validator-gated calls only for trusted validators |
| `sn81:scoring_commit:2026-12-14T07:20:25Z` | 81 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn81 commit touches scoring: fix(control): exhaust an episode order's prompts no miner can complet… |
| `sn116:scoring_commit:2026-12-14T01:28:42Z` | 116 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn116 commit touches scoring: dashboard: split two hardware systems into hero tabs with Challenge L… |
| `sn132:scoring_commit:2026-12-14T14:28:00Z` | 132 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn132 commit touches scoring: Recognize parallel vLLM workers and direct miners, log bounded foreig… |
| `sn137:scoring_commit:2026-12-14T15:10:49Z` | 137 | SCORING_COMMIT | 2026-12-14T15:32:47Z | sn137 commit touches scoring: feat: score Qwen4 heads on speed alone and keep compiles out of timing |
| `sn3:scoring_commit:2026-12-15T08:34:17Z` | 3 | SCORING_COMMIT | 2026-12-15T12:15:09Z | sn3 commit touches scoring: Default evaluation history to All Current |
| `sn12:release:validator-staging-2026-12-14-49401172859` | 12 | RELEASE | 2026-12-15T12:15:09Z | sn12 released validator-staging-2026-12-14-49401172859-638-1: chore: bump lib and sdk (#897) |
| `sn25:release:validator-v2026.12.15` | 25 | RELEASE | 2026-12-15T12:15:09Z | sn25 released validator-v2026.12.15 |
| `sn25:scoring_commit:2026-12-15T00:27:47Z` | 25 | SCORING_COMMIT | 2026-12-15T12:15:09Z | sn25 commit touches scoring: Merge feat/root-window-onchain-1214: validators accept a root commit … |
| `sn45:scoring_commit:2026-12-15T03:13:57Z` | 45 | SCORING_COMMIT | 2026-12-15T12:15:09Z | sn45 commit touches scoring: Foreign scoops: re-verify matches the confirm record, tighter sentenc… |
| `sn51:scoring_commit:2026-12-15T11:57:49Z` | 51 | SCORING_COMMIT | 2026-12-15T12:15:09Z | sn51 commit touches scoring: DAH-8341, price USD targets from miner allocation and alpha issuance … |
| `sn117:release:everycli v1.4.2` | 117 | RELEASE | 2026-12-15T12:15:09Z | sn117 released everycli v1.4.2 |
| `sn120:scoring_commit:2026-12-15T03:47:56Z` | 120 | SCORING_COMMIT | 2026-12-15T12:15:09Z | sn120 commit touches scoring: docs: simplify miner contract guide |
| `sn131:scoring_commit:2026-12-14T23:44:38Z` | 131 | SCORING_COMMIT | 2026-12-15T12:15:09Z | sn131 commit touches scoring: Remove the reward-period dataset reserve note from the README. |
| `sn132:scoring_commit:2026-12-15T01:46:23Z` | 132 | SCORING_COMMIT | 2026-12-15T12:15:09Z | sn132 commit touches scoring: Bound group load test launch skew and allow verified lower-level tria… |
| `sn137:scoring_commit:2026-12-14T20:27:57Z` | 137 | SCORING_COMMIT | 2026-12-15T12:15:09Z | sn137 commit touches scoring: feat(evaluate): compare a head with the winner, and smaller developme… |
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
| `sn7:readme_task_diff:e398c6d075beba29` | 7 | README_TASK_DIFF | 2026-12-10T22:28:23Z | sn7 README task/scoring sections changed |
| `sn70:readme_task_diff:1f1230cdaf6e3244` | 70 | README_TASK_DIFF | 2026-12-10T22:28:23Z | sn70 README task/scoring sections changed |
| `sn90:readme_task_diff:b2d6d0ea0cf30d9c` | 90 | README_TASK_DIFF | 2026-12-10T22:28:23Z | sn90 README task/scoring sections changed |
| `sn7:readme_task_diff:62948aa849ac2af5` | 7 | README_TASK_DIFF | 2026-12-11T11:49:23Z | sn7 README task/scoring sections changed |
| `sn37:readme_task_diff:af0ba4290e55ca64` | 37 | README_TASK_DIFF | 2026-12-12T05:47:08Z | sn37 README task/scoring sections changed |
| `sn82:readme_task_diff:5ff6e0b806dfee14` | 82 | README_TASK_DIFF | 2026-12-12T05:47:08Z | sn82 README task/scoring sections changed |
| `sn37:readme_task_diff:60becfaa3e69f6d8` | 37 | README_TASK_DIFF | 2026-12-12T21:06:20Z | sn37 README task/scoring sections changed |
| `sn42:readme_task_diff:3fa8672c3041ba53` | 42 | README_TASK_DIFF | 2026-12-13T09:05:49Z | sn42 README task/scoring sections changed |
| `sn90:readme_task_diff:e769ec31a74be0d6` | 90 | README_TASK_DIFF | 2026-12-13T09:05:49Z | sn90 README task/scoring sections changed |
| `sn91:readme_task_diff:150f1243999c2536` | 91 | README_TASK_DIFF | 2026-12-13T09:05:49Z | sn91 README task/scoring sections changed |
| `sn116:readme_task_diff:1f981b07f86ba5bf` | 116 | README_TASK_DIFF | 2026-12-14T00:48:51Z | sn116 README task/scoring sections changed |
| `sn67:readme_task_diff:ffc557b061d405b7` | 67 | README_TASK_DIFF | 2026-12-14T15:32:47Z | sn67 README task/scoring sections changed |
| `sn137:readme_task_diff:aa097160646d8e75` | 137 | README_TASK_DIFF | 2026-12-14T15:32:47Z | sn137 README task/scoring sections changed |
| `sn76:readme_task_diff:6ff9abc205a63a0c` | 76 | README_TASK_DIFF | 2026-12-15T12:15:09Z | sn76 README task/scoring sections changed |
| `sn116:readme_task_diff:da87bdd98ee1ff83` | 116 | README_TASK_DIFF | 2026-12-15T12:15:09Z | sn116 README task/scoring sections changed |
| `sn137:readme_task_diff:93882e6c68bc6740` | 137 | README_TASK_DIFF | 2026-12-15T12:15:09Z | sn137 README task/scoring sections changed |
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

## RESOLVED IN THIS WINDOW

_none_
