# Subnet watch — dashboard

_snapshot 2026-12-22T14:56:04Z · block 9778909 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 59 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 121 | `miner_burn` < 0.99 |
| Ranked | 121 | passed every gate |
| **Positive margin** | **59** | income beats machine cost |
| New events this window | 16 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 7 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 10 | `███` |
| ≥0.99 dead | 21 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 114 | 172 | cpu-small | 8 | 19% |
| 2 | sn121 sundae_bar | 73 | 696 | 696 = | cpu-small | 2 | 50% |
| 3 | sn116 Carbon | 69.6 | 649 | 1,541 | rtx4090* | 8 | 25% |
| 4 | sn53 engy | 67 | 307 | 2,953 | rtx4090 | 9 | 57% |
| 5 | sn137 Prexon AI | 66.3 | 246 | 355 | rtx4090* | 4 | 70% |
| 6 | sn67 Harnyx | 64 | 1.90 | 135 | cpu-small | 127 | 12% |
| 7 | sn91 cascade | 63.7 | 115 | 400 | rtx4090* | 5 | 38% |
| 8 | sn107 Minos | 63.3 | 92.65 | 7,922 | cpu-small | 20 | 80% |
| 9 | sn3 Teutonic | 63.1 | 93.43 | 746 | rtx4090* | 17 | 21% |
| 10 | sn39 Kokoah | 62.5 | 78.70 | 889 | rtx4090* | 14 | 23% |
| 11 | sn56 Gradients | 61.4 | 379 | 2,658 | a100-80 | 10 | 38% |
| 12 | sn2 DaniLabs | 60.6 | 43.67 | 72.96 | rtx4090* | 6 | 83% |
| 13 | sn28 SayGM | 59.2 | 31.69 | 1,043 | rtx4090* | 111 | 12% |
| 14 | sn111 Claims | 57.9 | 20.18 | 91.20 | rtx4090* | 4 | 89% |
| 15 | sn114 bitts.io | 57.4 | 254 | 2,935 | cpu-small | 10 | 37% |
| 16 | sn1 Apex | 56.3 | 437 | 453 | rtx4090* | 4 | 53% |
| 17 | sn61 RedTeam | 55 | 8.26 | 10.83 | rtx4090* | 122 | 1% |
| 18 | sn82 Noah | 54.7 | 53.31 | 223 | rtx4090* | 79 | 5% |
| 19 | sn23 Trishool | 54.6 | 1,459 | 1,459 = | cpu-small | 1 | 100% |
| 20 | sn141 TensorArx | 54.3 | 5,839 | 8,524 | rtx4090* | 2 | 73% |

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
| wide (<30%) | 29 |
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 23 |
| captured (>90%) | 39 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 107 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-22T14:56 | sn46 | BURN_DROP | sn46 burn fell 0.999 -> 0.593 - miners can earn again |
| 2026-12-22T14:56 | sn51 | RELEASE | sn51 released executor-v1.223 |
| 2026-12-22T14:56 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8556 - [P4] Validator: idle disk writ |
| 2026-12-22T14:56 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Release tournament task data once the win |
| 2026-12-22T14:56 | sn61 | RELEASE | sn61 released 4.12.4 |
| 2026-12-22T14:56 | sn61 | SCORING_COMMIT | sn61 commit touches scoring: fix: update volume path for ag_detection_ |
| 2026-12-22T14:56 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-22T14:56 | sn71 | BURN_DROP | sn71 burn fell 0.998 -> 0.967 - miners can earn again |
| 2026-12-22T14:56 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify optional roster inventory, collect |
| 2026-12-22T14:56 | sn75 | SCORING_COMMIT | sn75 commit touches scoring: fix(runtime): compute-scoring authority f |
| 2026-12-22T14:56 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: perf(eval): score a customer env's replie |
| 2026-12-22T14:56 | sn91 | README_TASK_DIFF | sn91 README task/scoring sections changed |
| 2026-12-22T14:56 | sn103 | RELEASE | sn103 released Terza miner 0.2.0 |
| 2026-12-22T14:56 | sn103 | SCORING_COMMIT | sn103 commit touches scoring: Terza miner 0.2.0 |
| 2026-12-22T14:56 | sn140 | BURN_DROP | sn140 burn fell 1.000 -> 0.637 - miners can earn again |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

