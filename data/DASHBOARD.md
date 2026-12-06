# Subnet watch — dashboard

_snapshot 2026-12-06T00:38:02Z · block 9659441 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 58 of 133

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 133 | everything on chain |
| Pays miners at all | 113 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **58** | income beats machine cost |
| New events this window | 8 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 80 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 7 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 20 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 80.3 | 170 | 319 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 79 | 123 | 150 | cpu-small | 8 | 17% |
| 3 | sn133 signet | 77.3 | 2,553 | 2,553 = | cpu-small | 1 | 100% |
| 4 | sn35 TTedu | 75.9 | 1,683 | 2,336 | cpu-small | 5 | 53% |
| 5 | sn107 Minos | 75.9 | 66.35 | 5,698 | cpu-small | 20 | 80% |
| 6 | sn3 Teutonic | 71.9 | 1,311 | 2,631 | rtx4090* | 4 | 40% |
| 7 | sn14 Cacheon | 69.9 | 709 | 997 | rtx4090* | 5 | 28% |
| 8 | sn1 Apex | 68.1 | 424 | 429 | rtx4090* | 4 | 51% |
| 9 | sn11 TrajectoryRL | 67.7 | 370 | 1,501 | rtx4090* | 8 | 38% |
| 10 | sn102 ConnitoAI | 67.6 | 366 | 366 = | rtx4090* | 4 | 25% |
| 11 | sn111 Claims | 64.7 | 152 | 553 | rtx4090* | 4 | 43% |
| 12 | sn39 Kokoah | 64.7 | 151 | 693 | rtx4090* | 12 | 36% |
| 13 | sn67 Harnyx | 62.9 | 1.11 | 267 | cpu-small | 129 | 29% |
| 14 | sn56 Gradients | 61.7 | 415 | 2,096 | a100-80 | 8 | 37% |
| 15 | sn53 engy | 58.3 | 781 | 3,092 | rtx4090 | 8 | 39% |
| 16 | sn71 Leadpoet | 57.4 | 16.29 | 347 | rtx4090* | 4 | 59% |
| 17 | sn28 SayGM | 56.9 | 16.28 | 355 | rtx4090* | 133 | 35% |
| 18 | sn127 Zils | 56.8 | 13.59 | 28.14 | rtx4090 | 7 | 84% |
| 19 | sn120 Affine | 56.7 | 15,863 | 15,863 = | rtx4090* | 1 | 100% |
| 20 | sn4 Targon | 55.8 | 11,070 | 15,109 | rtx4090* | 2 | 68% |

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
| wide (<30%) | 28 |
| concentrated (30–60%) | 32 |
| dominated (60–90%) | 22 |
| captured (>90%) | 30 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 99 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-06T00:38 | sn4 | RELEASE | sn4 released v3.0.0 |
| 2026-12-06T00:38 | sn42 | RELEASE | sn42 released v0.6.35 |
| 2026-12-06T00:38 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1692 from leadpoet/fi |
| 2026-12-06T00:38 | sn76 | RELEASE | sn76 released Ormas subnet SDK 0.0.6 |
| 2026-12-06T00:38 | sn111 | SCORING_COMMIT | sn111 commit touches scoring: Validate explicit owner-scoped source pr |
| 2026-12-06T00:38 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: v2 miner Params: SPRT running score fiel |
| 2026-12-06T00:38 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Fix the reported billing, spot-check, po |
| 2026-12-06T00:38 | sn133 | BURN_DROP | sn133 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-05T18:45 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: 10% max DD miners will be eliminated from  |
| 2026-12-05T18:45 | sn7 | README_TASK_DIFF | sn7 README task/scoring sections changed |
| 2026-12-05T18:45 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge docs/verify-draw-removed-1203: VALI |
| 2026-12-05T18:45 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Add a miner-side Qwen eligibility preflig |
| 2026-12-05T18:45 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-05T18:45 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1687 from leadpoet/fi |
| 2026-12-05T18:45 | sn76 | BURN_DROP | sn76 burn fell 1.000 -> 0.433 - miners can earn again |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

