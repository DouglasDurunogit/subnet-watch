# Subnet watch — dashboard

_snapshot 2026-12-30T02:56:51Z · block 9832913 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 54 of 146

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 146 | everything on chain |
| Pays miners at all | 115 | `miner_burn` < 0.99 |
| Ranked | 114 | passed every gate |
| **Positive margin** | **54** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 31 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.8 | 114 | 195 | cpu-small | 8 | 20% |
| 2 | sn35 TTedu | 74.6 | 1,117 | 1,583 | cpu-small | 8 | 31% |
| 3 | sn67 Harnyx | 71.4 | 16.75 | 196 | cpu-small | 35 | 18% |
| 4 | sn116 Carbon | 70 | 748 | 3,042 | rtx4090* | 6 | 44% |
| 5 | sn120 Affine | 68.3 | 449 | 3,025 | rtx4090* | 11 | 39% |
| 6 | sn39 Kokoah | 65.8 | 214 | 809 | rtx4090* | 12 | 20% |
| 7 | sn91 cascade | 65.6 | 198 | 542 | rtx4090* | 5 | 40% |
| 8 | sn56 Gradients | 65.4 | 1,262 | 2,488 | a100-80 | 5 | 34% |
| 9 | sn3 Teutonic | 62.5 | 78.74 | 1,104 | rtx4090* | 15 | 26% |
| 10 | sn97 Ingot | 61.2 | 55.27 | 1,477 | rtx4090* | 18 | 34% |
| 11 | sn53 engy | 61.1 | 1,836 | 2,873 | rtx4090 | 6 | 50% |
| 12 | sn127 Zils | 60 | 36.55 | 66.40 | rtx4090 | 8 | 62% |
| 13 | sn1 Apex | 56.4 | 441 | 484 | rtx4090* | 4 | 54% |
| 14 | sn2 DaniLabs | 55.6 | 9.11 | 68.93 | rtx4090* | 7 | 80% |
| 15 | sn28 SayGM | 55.1 | 10.53 | 2,178 | rtx4090* | 145 | 22% |
| 16 | sn141 TensorArx | 53.7 | 4,573 | 6,588 | rtx4090* | 2 | 72% |
| 17 | sn114 bitts.io | 53.4 | 91.95 | 5,966 | cpu-small | 10 | 54% |
| 18 | sn102 ConnitoAI | 52.7 | 146 | 146 = | rtx4090* | 6 | 25% |
| 19 | sn107 Minos | 52.3 | 84.00 | 7,192 | cpu-small | 20 | 80% |
| 20 | sn61 RedTeam | 52.1 | 3.43 | 66.95 | rtx4090* | 138 | 4% |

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
| wide (<30%) | 24 |
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 21 |
| captured (>90%) | 37 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 109 |
| README keywords (GUESS) | 15 |
| min_compute.yml (curated) | 14 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-30T02:57 | sn25 | RELEASE | sn25 released v2026.12.29-1137904310 |
| 2026-12-30T02:57 | sn51 | RELEASE | sn51 released executor-v1.241 |
| 2026-12-30T02:57 | sn70 | RELEASE | sn70 released validator-v0.17.3 |
| 2026-12-30T02:57 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: 0.17.3: validators approve relay image 4  |
| 2026-12-30T02:57 | sn76 | BURN_DROP | sn76 burn fell 1.000 -> 0.859 - miners can earn again |
| 2026-12-30T02:57 | sn91 | README_TASK_DIFF | sn91 README task/scoring sections changed |
| 2026-12-30T02:57 | sn146 | NEW_SUBNET | NEW SUBNET sn146 "glagolitic_kako" first seen |
| 2026-12-29T22:28 | sn38 | SCORING_COMMIT | sn38 commit touches scoring: Run the validator with a certificate the  |
| 2026-12-29T22:28 | sn70 | BURN_DROP | sn70 burn fell 1.000 -> 0.834 - miners can earn again |
| 2026-12-29T22:28 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Register measured Finney runtime 604 and  |
| 2026-12-29T22:28 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-29T22:28 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Simplify the Live miner table header and |
| 2026-12-29T22:28 | sn140 | SCORING_COMMIT | sn140 commit touches scoring: Update miner setup docs and .env.example |
| 2026-12-29T22:28 | sn140 | README_TASK_DIFF | sn140 README task/scoring sections changed |
| 2026-12-29T16:42 | sn25 | RELEASE | sn25 released v2026.12.29-1137533580 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

