# Subnet watch — dashboard

_snapshot 2026-12-25T15:14:52Z · block 9800603 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 51 of 143

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 143 | everything on chain |
| Pays miners at all | 117 | `miner_burn` < 0.99 |
| Ranked | 117 | passed every gate |
| **Positive margin** | **51** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 4 | `█` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 10 | `███` |
| ≥0.99 dead | 26 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn35 TTedu | 81 | 207 | 641 | cpu-small | 9 | 31% |
| 2 | sn42 CADmind | 79.2 | 127 | 163 | cpu-small | 7 | 17% |
| 3 | sn116 Carbon | 70.2 | 794 | 1,093 | rtx4090* | 9 | 19% |
| 4 | sn120 Affine | 68.3 | 453 | 2,246 | rtx4090* | 10 | 27% |
| 5 | sn56 Gradients | 67.2 | 2,179 | 2,409 | a100-80 | 5 | 34% |
| 6 | sn137 Prexon AI | 66 | 229 | 330 | rtx4090* | 4 | 70% |
| 7 | sn91 cascade | 64 | 125 | 464 | rtx4090* | 5 | 40% |
| 8 | sn67 Harnyx | 63.1 | 1.22 | 510 | cpu-small | 135 | 46% |
| 9 | sn107 Minos | 63 | 87.82 | 7,515 | cpu-small | 20 | 80% |
| 10 | sn3 Teutonic | 62.6 | 79.71 | 912 | rtx4090* | 19 | 25% |
| 11 | sn2 DaniLabs | 61.2 | 53.56 | 54.11 | rtx4090* | 5 | 81% |
| 12 | sn53 engy | 60 | 1,293 | 2,678 | rtx4090 | 6 | 50% |
| 13 | sn39 Kokoah | 57.3 | 575 | 943 | rtx4090* | 9 | 22% |
| 14 | sn127 Zils | 57.1 | 14.74 | 30.04 | rtx4090 | 6 | 85% |
| 15 | sn1 Apex | 55.2 | 314 | 435 | rtx4090* | 4 | 60% |
| 16 | sn23 Trishool | 54.7 | 1,485 | 1,485 = | cpu-small | 1 | 100% |
| 17 | sn102 ConnitoAI | 54.6 | 263 | 263 = | rtx4090* | 4 | 25% |
| 18 | sn141 TensorArx | 54.4 | 6,047 | 6,407 | rtx4090* | 2 | 53% |
| 19 | sn11 TrajectoryRL | 53.2 | 172 | 451 | rtx4090* | 26 | 10% |
| 20 | sn135 Layer 1 | 52.8 | 3,077 | 3,077 = | rtx4090* | 2 | 79% |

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
| wide (<30%) | 26 |
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 21 |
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
| 2026-12-25T15:15 | sn36 | README_TASK_DIFF | sn36 README task/scoring sections changed |
| 2026-12-25T15:15 | sn51 | RELEASE | sn51 released executor-v1.231 |
| 2026-12-25T15:15 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: VerifyX: run once per node and cycle (DAH |
| 2026-12-25T15:15 | sn71 | BURN_DROP | sn71 burn fell 1.000 -> 0.936 - miners can earn again |
| 2026-12-25T15:15 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Let the gateway approve evaluation models |
| 2026-12-25T15:15 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Approved lists: add sentinel-chat-v8 (cha |
| 2026-12-25T15:15 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: test(market): the first miners' work is c |
| 2026-12-25T07:37 | sn28 | RELEASE | sn28 released v0.6.23 |
| 2026-12-25T07:37 | sn51 | RELEASE | sn51 released executor-v1.230 |
| 2026-12-25T07:37 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7604 - [P2] Validator: a host-wide OO |
| 2026-12-25T07:37 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: 756 and 757 | Admit two separately verifi |
| 2026-12-25T07:37 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #827 from reliquadotai |
| 2026-12-25T07:37 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Rotate verifier owners and audit repeate |
| 2026-12-25T00:55 | sn28 | RELEASE | sn28 released v0.6.23-dev |
| 2026-12-25T00:55 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8672 - [P1] The validator deploy wait |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

