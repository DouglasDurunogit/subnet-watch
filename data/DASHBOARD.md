# Subnet watch — dashboard

_snapshot 2026-12-04T18:58:58Z · block 9650546 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 55 of 133

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 133 | everything on chain |
| Pays miners at all | 113 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **55** | income beats machine cost |
| New events this window | 9 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 77 | `████████████████████████████` |
| 0–0.2 | 8 | `███` |
| 0.2–0.4 | 7 | `███` |
| 0.4–0.6 | 7 | `███` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 20 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 82.9 | 331 | 948 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 79.8 | 151 | 187 | cpu-small | 7 | 19% |
| 3 | sn35 TTedu | 76.7 | 2,136 | 2,449 | cpu-small | 3 | 71% |
| 4 | sn107 Minos | 76.3 | 73.01 | 6,260 | cpu-small | 20 | 80% |
| 5 | sn116 Carbon | 75.3 | 3,541 | 3,541 = | rtx4090* | 3 | 50% |
| 6 | sn14 Cacheon | 73 | 1,831 | 2,008 | rtx4090* | 3 | 50% |
| 7 | sn3 Teutonic | 72.2 | 1,451 | 2,910 | rtx4090* | 4 | 40% |
| 8 | sn1 Apex | 68.6 | 481 | 483 | rtx4090* | 4 | 51% |
| 9 | sn11 TrajectoryRL | 67.8 | 385 | 1,772 | rtx4090* | 7 | 38% |
| 10 | sn102 ConnitoAI | 67.4 | 343 | 343 = | rtx4090* | 4 | 25% |
| 11 | sn111 Claims | 65.1 | 170 | 615 | rtx4090* | 4 | 43% |
| 12 | sn39 Kokoah | 64.4 | 140 | 861 | rtx4090* | 15 | 29% |
| 13 | sn15 ORO | 64.4 | 3.54 | 6,639 | cpu-small | 76 | 95% |
| 14 | sn67 Harnyx | 64.1 | 1.81 | 197 | cpu-small | 109 | 19% |
| 15 | sn56 Gradients | 62 | 460 | 2,313 | a100-80 | 8 | 37% |
| 16 | sn121 sundae_bar | 61.3 | 740 | 740 = | cpu-small | 2 | 50% |
| 17 | sn61 RedTeam | 60.2 | 41.24 | 410 | rtx4090* | 28 | 21% |
| 18 | sn28 SayGM | 58.8 | 27.88 | 364 | rtx4090* | 134 | 27% |
| 19 | sn53 engy | 58.6 | 864 | 3,377 | rtx4090 | 8 | 39% |
| 20 | sn127 Zils | 57.3 | 16.12 | 32.34 | rtx4090 | 6 | 86% |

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
| concentrated (30–60%) | 30 |
| dominated (60–90%) | 21 |
| captured (>90%) | 32 |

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
| 2026-12-04T18:59 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Keep Horizon scoring during MiMo checkpoin |
| 2026-12-04T18:59 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Support Finney runtime 498 and verify min |
| 2026-12-04T18:59 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-04T18:59 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Image eval: unguided L2 at sigma 0.70-0.9 |
| 2026-12-04T18:59 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Gate finite evaluation draws on measured  |
| 2026-12-04T18:59 | sn102 | RELEASE | sn102 released v0.7.5 |
| 2026-12-04T18:59 | sn131 | README_TASK_DIFF | sn131 README task/scoring sections changed |
| 2026-12-04T18:59 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Merge pull request #1 from kitani-inc/fi |
| 2026-12-04T18:59 | sn133 | NEW_SUBNET | NEW SUBNET sn133 "signet" first seen |
| 2026-12-04T10:00 | sn28 | RELEASE | sn28 released v0.6.3 |
| 2026-12-04T10:00 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Review Finney 498 for public miner Axon s |
| 2026-12-04T10:00 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-04T10:00 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: Validator: full check scheduling for fill |
| 2026-12-04T10:00 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-04T10:00 | sn70 | BURN_DROP | sn70 burn fell 1.000 -> 0.750 - miners can earn again |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

