# Subnet watch — dashboard

_snapshot 2026-12-25T07:37:10Z · block 9798315 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 50 of 143

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 143 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **50** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 7 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 8 | `██` |
| ≥0.99 dead | 27 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn35 TTedu | 81.1 | 210 | 652 | cpu-small | 9 | 31% |
| 2 | sn42 CADmind | 78.6 | 111 | 165 | cpu-small | 8 | 17% |
| 3 | sn116 Carbon | 70 | 732 | 1,099 | rtx4090* | 9 | 19% |
| 4 | sn120 Affine | 68.6 | 485 | 2,917 | rtx4090* | 10 | 34% |
| 5 | sn91 cascade | 64.1 | 129 | 478 | rtx4090* | 5 | 40% |
| 6 | sn107 Minos | 63.1 | 88.68 | 7,587 | cpu-small | 20 | 80% |
| 7 | sn67 Harnyx | 63.1 | 1.24 | 516 | cpu-small | 133 | 46% |
| 8 | sn2 DaniLabs | 62.5 | 78.32 | 79.31 | rtx4090* | 5 | 80% |
| 9 | sn3 Teutonic | 61.4 | 56.33 | 1,023 | rtx4090* | 22 | 28% |
| 10 | sn56 Gradients | 60.2 | 269 | 1,640 | a100-80 | 10 | 38% |
| 11 | sn53 engy | 60.1 | 1,335 | 2,764 | rtx4090 | 6 | 50% |
| 12 | sn39 Kokoah | 57.3 | 582 | 955 | rtx4090* | 9 | 22% |
| 13 | sn127 Zils | 57.1 | 15.09 | 30.62 | rtx4090 | 6 | 85% |
| 14 | sn1 Apex | 55.4 | 334 | 455 | rtx4090* | 4 | 59% |
| 15 | sn23 Trishool | 54.7 | 1,485 | 1,485 = | cpu-small | 1 | 100% |
| 16 | sn141 TensorArx | 54.5 | 6,262 | 7,891 | rtx4090* | 2 | 63% |
| 17 | sn102 ConnitoAI | 54.5 | 256 | 256 = | rtx4090* | 4 | 25% |
| 18 | sn76 Ormas | 54.4 | 6.12 | 171 | rtx4090* | 9 | 49% |
| 19 | sn11 TrajectoryRL | 53.3 | 179 | 470 | rtx4090* | 26 | 10% |
| 20 | sn97 Ingot | 53 | 163 | 1,526 | rtx4090* | 10 | 34% |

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
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 21 |
| captured (>90%) | 38 |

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
| 2026-12-25T07:37 | sn28 | RELEASE | sn28 released v0.6.23 |
| 2026-12-25T07:37 | sn51 | RELEASE | sn51 released executor-v1.230 |
| 2026-12-25T07:37 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7604 - [P2] Validator: a host-wide OO |
| 2026-12-25T07:37 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: 756 and 757 | Admit two separately verifi |
| 2026-12-25T07:37 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #827 from reliquadotai |
| 2026-12-25T07:37 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Rotate verifier owners and audit repeate |
| 2026-12-25T00:55 | sn28 | RELEASE | sn28 released v0.6.23-dev |
| 2026-12-25T00:55 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8672 - [P1] The validator deploy wait |
| 2026-12-25T00:55 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: 750 | Verify both blind-reviewed controls |
| 2026-12-25T00:55 | sn76 | BURN_DROP | sn76 burn fell 0.995 -> 0.665 - miners can earn again |
| 2026-12-25T00:55 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Add the high-speed centrifugal refrigera |
| 2026-12-25T00:55 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-25T00:55 | sn127 | RELEASE | sn127 released Release bae4e3a |
| 2026-12-24T20:46 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Score verified video at 500 work units per |
| 2026-12-24T20:46 | sn28 | RELEASE | sn28 released v0.6.22-dev |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

