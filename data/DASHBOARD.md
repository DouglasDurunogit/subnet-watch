# Subnet watch — dashboard

_snapshot 2026-12-22T20:48:44Z · block 9780673 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 54 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 120 | `miner_burn` < 0.99 |
| Ranked | 120 | passed every gate |
| **Positive margin** | **54** | income beats machine cost |
| New events this window | 9 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 11 | `███` |
| ≥0.99 dead | 22 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.8 | 117 | 208 | cpu-small | 7 | 22% |
| 2 | sn121 sundae_bar | 73.1 | 713 | 713 = | cpu-small | 2 | 50% |
| 3 | sn97 Ingot | 72 | 1,338 | 1,430 | rtx4090* | 4 | 34% |
| 4 | sn116 Carbon | 69.1 | 568 | 2,097 | rtx4090* | 8 | 32% |
| 5 | sn53 engy | 67.3 | 333 | 3,197 | rtx4090 | 9 | 57% |
| 6 | sn137 Prexon AI | 66.3 | 248 | 358 | rtx4090* | 4 | 70% |
| 7 | sn67 Harnyx | 64.2 | 1.97 | 138 | cpu-small | 127 | 12% |
| 8 | sn91 cascade | 63.7 | 114 | 425 | rtx4090* | 5 | 40% |
| 9 | sn107 Minos | 63.4 | 94.48 | 8,077 | cpu-small | 20 | 80% |
| 10 | sn39 Kokoah | 62.5 | 79.07 | 893 | rtx4090* | 14 | 23% |
| 11 | sn3 Teutonic | 62.1 | 68.99 | 639 | rtx4090* | 18 | 18% |
| 12 | sn56 Gradients | 61.4 | 386 | 2,709 | a100-80 | 10 | 38% |
| 13 | sn2 DaniLabs | 60.1 | 37.46 | 45.97 | rtx4090* | 7 | 82% |
| 14 | sn111 Claims | 57.9 | 19.79 | 89.86 | rtx4090* | 4 | 89% |
| 15 | sn114 bitts.io | 56.8 | 217 | 4,522 | cpu-small | 10 | 54% |
| 16 | sn1 Apex | 56.4 | 451 | 471 | rtx4090* | 4 | 53% |
| 17 | sn28 SayGM | 56 | 13.18 | 622 | rtx4090* | 133 | 7% |
| 18 | sn82 Noah | 55.2 | 55.91 | 233 | rtx4090* | 79 | 5% |
| 19 | sn23 Trishool | 54.7 | 1,492 | 1,492 = | cpu-small | 1 | 100% |
| 20 | sn141 TensorArx | 54.3 | 5,956 | 7,384 | rtx4090* | 2 | 62% |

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
| wide (<30%) | 27 |
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 22 |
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
| 2026-12-22T20:49 | sn28 | RELEASE | sn28 released v0.6.21 |
| 2026-12-22T20:49 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Render Phala's managed init script into t |
| 2026-12-22T20:49 | sn41 | SCORING_COMMIT | sn41 commit touches scoring: Merge pull request #75 from corvxai/marke |
| 2026-12-22T20:49 | sn41 | README_TASK_DIFF | sn41 README task/scoring sections changed |
| 2026-12-22T20:49 | sn51 | RELEASE | sn51 released watchtower-v1.2.6 |
| 2026-12-22T20:49 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-6590 release builds check validator m |
| 2026-12-22T20:49 | sn76 | RELEASE | sn76 released External Nitro host kit 0.0.19.4 (b604c8740b00) |
| 2026-12-22T20:49 | sn76 | SCORING_COMMIT | sn76 commit touches scoring: Add Nitro idle autoscaler.py alongside 0. |
| 2026-12-22T20:49 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: feat(scoring): score acceptance divided  |
| 2026-12-22T14:56 | sn46 | BURN_DROP | sn46 burn fell 0.999 -> 0.593 - miners can earn again |
| 2026-12-22T14:56 | sn51 | RELEASE | sn51 released executor-v1.223 |
| 2026-12-22T14:56 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8556 - [P4] Validator: idle disk writ |
| 2026-12-22T14:56 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Release tournament task data once the win |
| 2026-12-22T14:56 | sn61 | RELEASE | sn61 released 4.12.4 |
| 2026-12-22T14:56 | sn61 | SCORING_COMMIT | sn61 commit touches scoring: fix: update volume path for ag_detection_ |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

