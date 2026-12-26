# Subnet watch — dashboard

_snapshot 2026-12-26T00:40:10Z · block 9803430 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 56 of 144

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 144 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **56** | income beats machine cost |
| New events this window | 4 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 88 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 10 | `███` |
| ≥0.99 dead | 26 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 79.3 | 133 | 179 | cpu-small | 7 | 18% |
| 2 | sn35 TTedu | 72 | 516 | 516 = | cpu-small | 9 | 42% |
| 3 | sn120 Affine | 70.5 | 852 | 1,046 | rtx4090* | 10 | 12% |
| 4 | sn116 Carbon | 70.3 | 811 | 1,515 | rtx4090* | 8 | 25% |
| 5 | sn67 Harnyx | 66.8 | 4.61 | 25.82 | cpu-small | 118 | 26% |
| 6 | sn137 Prexon AI | 66.1 | 235 | 339 | rtx4090* | 4 | 70% |
| 7 | sn56 Gradients | 65.4 | 1,263 | 2,491 | a100-80 | 5 | 34% |
| 8 | sn107 Minos | 63.2 | 91.14 | 7,796 | cpu-small | 20 | 80% |
| 9 | sn2 DaniLabs | 62.8 | 86.20 | 92.58 | rtx4090* | 5 | 80% |
| 10 | sn91 cascade | 62.7 | 84.21 | 177 | rtx4090* | 4 | 75% |
| 11 | sn53 engy | 60.1 | 1,335 | 2,764 | rtx4090 | 6 | 50% |
| 12 | sn39 Kokoah | 57.4 | 606 | 994 | rtx4090* | 9 | 22% |
| 13 | sn127 Zils | 57.3 | 15.70 | 31.64 | rtx4090 | 6 | 85% |
| 14 | sn1 Apex | 55.2 | 308 | 481 | rtx4090* | 4 | 58% |
| 15 | sn23 Trishool | 55.1 | 1,651 | 1,651 = | cpu-small | 1 | 100% |
| 16 | sn102 ConnitoAI | 54.7 | 269 | 269 = | rtx4090* | 4 | 25% |
| 17 | sn141 TensorArx | 54.4 | 6,132 | 8,097 | rtx4090* | 2 | 66% |
| 18 | sn11 TrajectoryRL | 53.3 | 179 | 468 | rtx4090* | 26 | 10% |
| 19 | sn135 Layer 1 | 53 | 3,351 | 3,351 = | rtx4090* | 2 | 78% |
| 20 | sn97 Ingot | 52.9 | 160 | 1,505 | rtx4090* | 10 | 34% |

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
| concentrated (30–60%) | 24 |
| dominated (60–90%) | 22 |
| captured (>90%) | 40 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 110 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-26T00:40 | sn25 | RELEASE | sn25 released v2026.12.25-1134364690 |
| 2026-12-26T00:40 | sn51 | RELEASE | sn51 released executor-v1.234 |
| 2026-12-26T00:40 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: NO-TICKET - [P4] Miner README: update ste |
| 2026-12-26T00:40 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #837 from reliquadotai |
| 2026-12-25T20:45 | sn51 | RELEASE | sn51 released executor-v1.232 |
| 2026-12-25T20:45 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Activate vault build 189bade7 and pin its |
| 2026-12-25T20:45 | sn76 | README_TASK_DIFF | sn76 README task/scoring sections changed |
| 2026-12-25T20:45 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: docs(market): complete what the guide say |
| 2026-12-25T20:45 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Allow verified recovery after one transi |
| 2026-12-25T20:45 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: fix(validator): count a head's hour from |
| 2026-12-25T20:45 | sn144 | NEW_SUBNET | NEW SUBNET sn144 "glagolitic_i" first seen |
| 2026-12-25T15:15 | sn36 | README_TASK_DIFF | sn36 README task/scoring sections changed |
| 2026-12-25T15:15 | sn51 | RELEASE | sn51 released executor-v1.231 |
| 2026-12-25T15:15 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: VerifyX: run once per node and cycle (DAH |
| 2026-12-25T15:15 | sn71 | BURN_DROP | sn71 burn fell 1.000 -> 0.936 - miners can earn again |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

