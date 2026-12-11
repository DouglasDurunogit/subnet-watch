# Subnet watch — dashboard

_snapshot 2026-12-11T11:48:55Z · block 9698793 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 67 of 136

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 136 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **67** | income beats machine cost |
| New events this window | 14 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 87 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 7 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 17 | `█████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 77.9 | 92.31 | 184 | cpu-small | 8 | 22% |
| 2 | sn116 Carbon | 72.8 | 1,725 | 3,459 | rtx4090* | 3 | 50% |
| 3 | sn120 Affine | 72.4 | 1,541 | 1,541 = | rtx4090* | 10 | 10% |
| 4 | sn53 engy | 68.1 | 425 | 3,045 | rtx4090 | 12 | 29% |
| 5 | sn102 ConnitoAI | 66 | 223 | 223 | rtx4090* | 4 | 25% |
| 6 | sn107 Minos | 62.7 | 79.35 | 6,798 | cpu-small | 20 | 80% |
| 7 | sn67 Harnyx | 62.6 | 0.99 | 321 | cpu-small | 99 | 34% |
| 8 | sn56 Gradients | 61.4 | 378 | 2,075 | a100-80 | 8 | 37% |
| 9 | sn121 sundae_bar | 61 | 671 | 671 = | cpu-small | 2 | 50% |
| 10 | sn15 ORO | 60.9 | 1.64 | 5,407 | cpu-small | 55 | 98% |
| 11 | sn7 Tensorader | 60.5 | 44.33 | 113 | rtx4090* | 21 | 10% |
| 12 | sn82 Noah | 57.2 | 42.18 | 171 | rtx4090* | 79 | 3% |
| 13 | sn127 Zils | 56.8 | 13.34 | 27.73 | rtx4090 | 8 | 81% |
| 14 | sn4 Targon | 56.6 | 15,379 | 15,379 = | rtx4090* | 4 | 69% |
| 15 | sn28 SayGM | 56.1 | 13.12 | 942 | rtx4090* | 125 | 24% |
| 16 | sn1 Apex | 56 | 394 | 394 | rtx4090* | 4 | 54% |
| 17 | sn71 Leadpoet | 56 | 10.39 | 244 | rtx4090* | 4 | 68% |
| 18 | sn23 Trishool | 55.2 | 1,716 | 1,716 = | cpu-small | 1 | 100% |
| 19 | sn135 Layer 1 | 54.9 | 7,501 | 13,505 | rtx4090* | 2 | 90% |
| 20 | sn11 TrajectoryRL | 53.9 | 212 | 652 | rtx4090* | 15 | 16% |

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
| wide (<30%) | 33 |
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 24 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 102 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-11T11:49 | sn2 | BURN_DROP | sn2 burn fell 1.000 -> 0.757 - miners can earn again |
| 2026-12-11T11:49 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: 15-days window performance scoring |
| 2026-12-11T11:49 | sn7 | README_TASK_DIFF | sn7 README task/scoring sections changed |
| 2026-12-11T11:49 | sn25 | RELEASE | sn25 released v2026.12.10-1121560310 |
| 2026-12-11T11:49 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Merge pull request #6 from Komms-protocol |
| 2026-12-11T11:49 | sn42 | RELEASE | sn42 released v0.6.46 |
| 2026-12-11T11:49 | sn51 | RELEASE | sn51 released lium-protocol-v2.21.0 |
| 2026-12-11T11:49 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8124 - Validator: idle pay limit for  |
| 2026-12-11T11:49 | sn70 | RELEASE | sn70 released Miner image image-v2026.12.11 (archive fallback) |
| 2026-12-11T11:49 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: Merge pull request #251 from fugal-ai/fix |
| 2026-12-11T11:49 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(contracts): a contract order contract |
| 2026-12-11T11:49 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: lane C: stream the miner generator at >=  |
| 2026-12-11T11:49 | sn94 | SCORING_COMMIT | sn94 commit touches scoring: Key handover 2: challenge, decision and h |
| 2026-12-11T11:49 | sn111 | SCORING_COMMIT | sn111 commit touches scoring: Reuse immutable packet hashes during sci |
| 2026-12-10T22:28 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: miners can get closed positions with signe |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

