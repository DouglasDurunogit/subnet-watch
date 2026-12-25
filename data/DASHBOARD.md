# Subnet watch — dashboard

_snapshot 2026-12-25T00:54:42Z · block 9796302 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 55 of 143

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 143 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **55** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 27 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn35 TTedu | 84 | 431 | 2,936 | cpu-small | 9 | 31% |
| 2 | sn42 CADmind | 78.6 | 111 | 163 | cpu-small | 8 | 17% |
| 3 | sn120 Affine | 69.4 | 619 | 1,817 | rtx4090* | 10 | 22% |
| 4 | sn116 Carbon | 68.1 | 418 | 1,083 | rtx4090* | 11 | 19% |
| 5 | sn3 Teutonic | 65.1 | 174 | 1,303 | rtx4090* | 14 | 36% |
| 6 | sn91 cascade | 64 | 125 | 466 | rtx4090* | 5 | 40% |
| 7 | sn107 Minos | 63.1 | 88.05 | 7,534 | cpu-small | 20 | 80% |
| 8 | sn67 Harnyx | 62.9 | 1.13 | 105 | cpu-small | 147 | 10% |
| 9 | sn53 engy | 61.6 | 2,114 | 8,060 | rtx4090 | 6 | 50% |
| 10 | sn2 DaniLabs | 61.5 | 57.88 | 66.24 | rtx4090* | 5 | 82% |
| 11 | sn56 Gradients | 60.2 | 266 | 1,627 | a100-80 | 10 | 38% |
| 12 | sn127 Zils | 57.1 | 14.92 | 30.34 | rtx4090 | 6 | 85% |
| 13 | sn39 Kokoah | 56.6 | 467 | 972 | rtx4090* | 10 | 22% |
| 14 | sn140 Honmono | 56.2 | 12,936 | 12,936 = | rtx4090* | 1 | 100% |
| 15 | sn1 Apex | 55.5 | 344 | 465 | rtx4090* | 4 | 57% |
| 16 | sn23 Trishool | 54.7 | 1,479 | 1,479 = | cpu-small | 1 | 100% |
| 17 | sn141 TensorArx | 54.5 | 6,319 | 7,331 | rtx4090* | 2 | 58% |
| 18 | sn102 ConnitoAI | 54.5 | 252 | 266 | rtx4090* | 4 | 26% |
| 19 | sn81 Reliquary | 53.5 | 4.49 | 15.94 | rtx4090* | 21 | 90% |
| 20 | sn11 TrajectoryRL | 53.3 | 178 | 468 | rtx4090* | 26 | 10% |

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
| concentrated (30–60%) | 24 |
| dominated (60–90%) | 20 |
| captured (>90%) | 39 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 109 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-25T00:55 | sn28 | RELEASE | sn28 released v0.6.23-dev |
| 2026-12-25T00:55 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8672 - [P1] The validator deploy wait |
| 2026-12-25T00:55 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: 750 | Verify both blind-reviewed controls |
| 2026-12-25T00:55 | sn76 | BURN_DROP | sn76 burn fell 0.995 -> 0.665 - miners can earn again |
| 2026-12-25T00:55 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Add the high-speed centrifugal refrigera |
| 2026-12-25T00:55 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-25T00:55 | sn127 | RELEASE | sn127 released Release bae4e3a |
| 2026-12-24T20:46 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Score verified video at 500 work units per |
| 2026-12-24T20:46 | sn28 | RELEASE | sn28 released v0.6.22-dev |
| 2026-12-24T20:46 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #811 from reliquadotai |
| 2026-12-24T20:46 | sn89 | README_TASK_DIFF | sn89 README task/scoring sections changed |
| 2026-12-24T20:46 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: laned: guard-score held candidates on the |
| 2026-12-24T15:08 | sn25 | RELEASE | sn25 released v2026.12.24-1133129840 |
| 2026-12-24T15:08 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-24T15:08 | sn51 | RELEASE | sn51 released executor-v1.229 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

