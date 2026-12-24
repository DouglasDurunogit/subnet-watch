# Subnet watch — dashboard

_snapshot 2026-12-24T20:46:07Z · block 9795059 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 49 of 143

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 143 | everything on chain |
| Pays miners at all | 115 | `miner_burn` < 0.99 |
| Ranked | 115 | passed every gate |
| **Positive margin** | **49** | income beats machine cost |
| New events this window | 5 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 87 | `████████████████████████████` |
| 0–0.2 | 8 | `███` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 28 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn35 TTedu | 85 | 565 | 2,548 | cpu-small | 11 | 27% |
| 2 | sn42 CADmind | 78.7 | 112 | 164 | cpu-small | 8 | 18% |
| 3 | sn120 Affine | 69.2 | 589 | 1,810 | rtx4090* | 10 | 22% |
| 4 | sn116 Carbon | 68.1 | 416 | 1,351 | rtx4090* | 9 | 23% |
| 5 | sn3 Teutonic | 65.5 | 191 | 1,568 | rtx4090* | 14 | 43% |
| 6 | sn91 cascade | 65 | 168 | 463 | rtx4090* | 5 | 40% |
| 7 | sn107 Minos | 63.1 | 87.01 | 7,447 | cpu-small | 20 | 80% |
| 8 | sn67 Harnyx | 62.9 | 1.11 | 104 | cpu-small | 146 | 10% |
| 9 | sn53 engy | 61.5 | 2,062 | 7,862 | rtx4090 | 6 | 50% |
| 10 | sn56 Gradients | 61.4 | 382 | 1,618 | a100-80 | 10 | 38% |
| 11 | sn2 DaniLabs | 60.3 | 40.34 | 135 | rtx4090* | 5 | 81% |
| 12 | sn39 Kokoah | 56.5 | 464 | 966 | rtx4090* | 10 | 22% |
| 13 | sn1 Apex | 55.6 | 350 | 470 | rtx4090* | 4 | 56% |
| 14 | sn23 Trishool | 54.7 | 1,472 | 1,472 = | cpu-small | 1 | 100% |
| 15 | sn102 ConnitoAI | 54.5 | 252 | 252 = | rtx4090* | 4 | 25% |
| 16 | sn141 TensorArx | 54.4 | 6,029 | 8,320 | rtx4090* | 2 | 69% |
| 17 | sn11 TrajectoryRL | 53.3 | 178 | 466 | rtx4090* | 26 | 10% |
| 18 | sn97 Ingot | 53 | 161 | 1,513 | rtx4090* | 10 | 34% |
| 19 | sn82 Noah | 52.7 | 52.74 | 185 | rtx4090* | 78 | 4% |
| 20 | sn114 bitts.io | 52.5 | 72.24 | 4,408 | cpu-small | 10 | 54% |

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
| concentrated (30–60%) | 22 |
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
| 2026-12-24T20:46 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Score verified video at 500 work units per |
| 2026-12-24T20:46 | sn28 | RELEASE | sn28 released v0.6.22-dev |
| 2026-12-24T20:46 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #811 from reliquadotai |
| 2026-12-24T20:46 | sn89 | README_TASK_DIFF | sn89 README task/scoring sections changed |
| 2026-12-24T20:46 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: laned: guard-score held candidates on the |
| 2026-12-24T15:08 | sn25 | RELEASE | sn25 released v2026.12.24-1133129840 |
| 2026-12-24T15:08 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-24T15:08 | sn51 | RELEASE | sn51 released executor-v1.229 |
| 2026-12-24T15:08 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8578 - Validator: a hung Docker canno |
| 2026-12-24T15:08 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Add official SN120 FLOP checker matching |
| 2026-12-24T15:08 | sn142 | SCORING_COMMIT | sn142 commit touches scoring: fix(scoring,datahive): harden anchor poo |
| 2026-12-24T07:41 | sn51 | RELEASE | sn51 released executor-v1.228 |
| 2026-12-24T07:41 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: Revert "DAH-8642 - Name a pod the validat |
| 2026-12-24T07:41 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: Merge pull request #273 from fugal-ai/doc |
| 2026-12-24T07:41 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2201 from leadpoet/co |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

