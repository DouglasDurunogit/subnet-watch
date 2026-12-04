# Subnet watch — dashboard

_snapshot 2026-12-04T10:00:11Z · block 9647853 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 60 of 132

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 132 | everything on chain |
| Pays miners at all | 112 | `miner_burn` < 0.99 |
| Ranked | 112 | passed every gate |
| **Positive margin** | **60** | income beats machine cost |
| New events this window | 16 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 78 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 7 | `███` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 10 | `████` |
| ≥0.99 dead | 20 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 83.2 | 351 | 1,004 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 80 | 158 | 202 | cpu-small | 7 | 19% |
| 3 | sn35 TTedu | 77 | 2,280 | 2,614 | cpu-small | 3 | 71% |
| 4 | sn107 Minos | 76.4 | 75.93 | 6,507 | cpu-small | 20 | 80% |
| 5 | sn116 Carbon | 75.6 | 3,939 | 3,939 = | rtx4090* | 3 | 50% |
| 6 | sn1 Apex | 68.5 | 477 | 500 | rtx4090* | 4 | 52% |
| 7 | sn11 TrajectoryRL | 68.2 | 430 | 1,462 | rtx4090* | 6 | 40% |
| 8 | sn102 ConnitoAI | 67.6 | 359 | 359 = | rtx4090* | 4 | 25% |
| 9 | sn111 Claims | 65.2 | 178 | 642 | rtx4090* | 4 | 43% |
| 10 | sn39 Kokoah | 64.6 | 146 | 899 | rtx4090* | 15 | 29% |
| 11 | sn15 ORO | 64.4 | 3.66 | 6,904 | cpu-small | 75 | 95% |
| 12 | sn67 Harnyx | 64.2 | 1.94 | 206 | cpu-small | 109 | 19% |
| 13 | sn61 RedTeam | 62.3 | 77.19 | 428 | rtx4090* | 18 | 21% |
| 14 | sn56 Gradients | 60.9 | 329 | 2,152 | a100-80 | 9 | 33% |
| 15 | sn3 Teutonic | 60.5 | 1,509 | 3,025 | rtx4090* | 4 | 40% |
| 16 | sn28 SayGM | 59.6 | 35.12 | 544 | rtx4090* | 127 | 17% |
| 17 | sn53 engy | 58.7 | 882 | 3,445 | rtx4090 | 8 | 39% |
| 18 | sn127 Zils | 57.7 | 17.81 | 35.15 | rtx4090 | 6 | 86% |
| 19 | sn71 Leadpoet | 57.3 | 16.10 | 526 | rtx4090* | 6 | 48% |
| 20 | sn120 Affine | 57 | 18,004 | 18,004 = | rtx4090* | 1 | 100% |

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
| concentrated (30–60%) | 30 |
| dominated (60–90%) | 20 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 99 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 12 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-04T10:00 | sn28 | RELEASE | sn28 released v0.6.3 |
| 2026-12-04T10:00 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Review Finney 498 for public miner Axon s |
| 2026-12-04T10:00 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-04T10:00 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: Validator: full check scheduling for fill |
| 2026-12-04T10:00 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-04T10:00 | sn70 | BURN_DROP | sn70 burn fell 1.000 -> 0.750 - miners can earn again |
| 2026-12-04T10:00 | sn70 | RELEASE | sn70 released validator-v0.12.5 |
| 2026-12-04T10:00 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Bound standing vault traffic and batch in |
| 2026-12-04T10:00 | sn81 | BURN_DROP | sn81 burn fell 0.992 -> 0.955 - miners can earn again |
| 2026-12-04T10:00 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Merge pull request #17 from Vora-Inc/curs |
| 2026-12-04T10:00 | sn91 | README_TASK_DIFF | sn91 README task/scoring sections changed |
| 2026-12-04T10:00 | sn127 | RELEASE | sn127 released Release 32bbe28 |
| 2026-12-04T10:00 | sn129 | BURN_DROP | sn129 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-04T10:00 | sn131 | BURN_DROP | sn131 burn fell 1.000 -> 0.400 - miners can earn again |
| 2026-12-04T10:00 | sn131 | README_TASK_DIFF | sn131 README task/scoring sections changed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

