# Subnet watch — dashboard

_snapshot 2026-12-19T23:35:50Z · block 9759908 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 61 of 141

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 141 | everything on chain |
| Pays miners at all | 120 | `miner_burn` < 0.99 |
| Ranked | 120 | passed every gate |
| **Positive margin** | **61** | income beats machine cost |
| New events this window | 4 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 21 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 113 | 224 | cpu-small | 8 | 22% |
| 2 | sn35 TTedu | 74.7 | 1,442 | 3,115 | cpu-small | 10 | 23% |
| 3 | sn121 sundae_bar | 73.4 | 783 | 783 = | cpu-small | 2 | 50% |
| 4 | sn3 Teutonic | 70.9 | 963 | 963 = | rtx4090* | 5 | 50% |
| 5 | sn116 Carbon | 70.8 | 946 | 2,379 | rtx4090* | 6 | 32% |
| 6 | sn120 Affine | 69.1 | 221 | 2,292 | cpu-small | 107 | 9% |
| 7 | sn137 Prexon AI | 67.4 | 346 | 498 | rtx4090* | 4 | 70% |
| 8 | sn53 engy | 67.3 | 335 | 3,219 | rtx4090 | 9 | 57% |
| 9 | sn39 Kokoah | 65.1 | 172 | 1,461 | rtx4090* | 14 | 28% |
| 10 | sn67 Harnyx | 64.6 | 2.40 | 242 | cpu-small | 125 | 20% |
| 11 | sn91 cascade | 64 | 123 | 460 | rtx4090* | 5 | 40% |
| 12 | sn107 Minos | 63.7 | 102 | 8,748 | cpu-small | 20 | 80% |
| 13 | sn56 Gradients | 61.7 | 416 | 2,594 | a100-80 | 8 | 38% |
| 14 | sn98 NeverPlayAlone | 60.4 | 567 | 567 = | cpu-small | 1 | 100% |
| 15 | sn127 Zils | 59.6 | 32.30 | 40.40 | rtx4090 | 6 | 84% |
| 16 | sn82 Noah | 59.1 | 65.61 | 188 | rtx4090* | 79 | 4% |
| 17 | sn114 bitts.io | 58.7 | 355 | 542 | cpu-small | 9 | 34% |
| 18 | sn54 Yanez | 57.7 | 0.47 | 862 | a4000 | 164 | 50% |
| 19 | sn1 Apex | 56.5 | 461 | 490 | rtx4090* | 4 | 53% |
| 20 | sn135 Layer 1 | 55.2 | 8,546 | 13,971 | rtx4090* | 2 | 82% |

`=` after the ceiling means it equals the median exactly - either one competitive
miner exists, or they all earn the same. Both columns use identical precision;
if they ever disagree the data is wrong, since a median cannot exceed its own max.

`net $/day (median)` is what a newcomer should expect: the MEDIAN non-owner,
non-permitted miner, minus machine cost. `ceiling $/day` is the BEST competitive
miner - reachable only by beating everyone already there. Where the two diverge
wildly, the subnet is winner-take-all and the ceiling is not a plan.

`*` = machine is an assumed default; no hardware evidence was found for that subnet.

![top 20 by score](charts/top20.svg)

## Concentration — reported, never scored

A low top-1 share means many miners share the emission. A high one means a
single UID takes almost everything, so the headline income is not reachable.
**This is deliberately excluded from the score** — judge the shape yourself.

| top-1 share | subnets (of those that pay) |
|---|---:|
| wide (<30%) | 30 |
| concentrated (30–60%) | 31 |
| dominated (60–90%) | 22 |
| captured (>90%) | 33 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 106 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-19T23:36 | sn12 | RELEASE | sn12 released validator-staging-2026-12-19-50548791863-640-1: fix: acc |
| 2026-12-19T23:36 | sn12 | SCORING_COMMIT | sn12 commit touches scoring: fix: accept 2 MiB chain messages in valid |
| 2026-12-19T23:36 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-19T23:36 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Validate stop sequences and explain disp |
| 2026-12-19T20:36 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-19T20:36 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Show fully rolled out connector versions |
| 2026-12-19T20:36 | sn141 | NEW_SUBNET | NEW SUBNET sn141 "TensorArx" first seen |
| 2026-12-19T17:46 | sn25 | RELEASE | sn25 released v2026.12.19-1128867900 |
| 2026-12-19T17:46 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2104 from leadpoet/cl |
| 2026-12-19T17:46 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Qwen4-35B-A3B on its own software stack,  |
| 2026-12-19T13:08 | sn61 | RELEASE | sn61 released 4.12.3 |
| 2026-12-19T13:08 | sn61 | SCORING_COMMIT | sn61 commit touches scoring: Merge remote-tracking branch 'origin/dev' |
| 2026-12-19T13:08 | sn90 | README_TASK_DIFF | sn90 README task/scoring sections changed |
| 2026-12-19T13:08 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Hub: accept DeepSeek 1214 miners reporti |
| 2026-12-19T07:01 | sn25 | RELEASE | sn25 released v2026.12.18-1128571400 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

