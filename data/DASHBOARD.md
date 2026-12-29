# Subnet watch — dashboard

_snapshot 2026-12-29T22:27:39Z · block 9831567 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 53 of 145

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 145 | everything on chain |
| Pays miners at all | 115 | `miner_burn` < 0.99 |
| Ranked | 115 | passed every gate |
| **Positive margin** | **53** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 89 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 30 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn35 TTedu | 89 | 1,549 | 1,618 | cpu-small | 8 | 31% |
| 2 | sn42 CADmind | 78.6 | 111 | 190 | cpu-small | 8 | 20% |
| 3 | sn67 Harnyx | 71.4 | 16.74 | 194 | cpu-small | 35 | 18% |
| 4 | sn120 Affine | 71.1 | 1,038 | 2,153 | rtx4090* | 8 | 28% |
| 5 | sn116 Carbon | 70.7 | 908 | 2,492 | rtx4090* | 6 | 38% |
| 6 | sn39 Kokoah | 65.8 | 211 | 801 | rtx4090* | 12 | 20% |
| 7 | sn91 cascade | 65.5 | 193 | 476 | rtx4090* | 5 | 38% |
| 8 | sn56 Gradients | 65.4 | 1,249 | 2,464 | a100-80 | 5 | 34% |
| 9 | sn3 Teutonic | 64.6 | 148 | 888 | rtx4090* | 15 | 21% |
| 10 | sn137 Prexon AI | 63.7 | 116 | 169 | rtx4090* | 4 | 70% |
| 11 | sn53 engy | 61 | 1,772 | 2,773 | rtx4090 | 6 | 50% |
| 12 | sn97 Ingot | 61 | 54.71 | 1,464 | rtx4090* | 18 | 34% |
| 13 | sn127 Zils | 59.9 | 36.09 | 65.63 | rtx4090 | 8 | 62% |
| 14 | sn2 DaniLabs | 57.7 | 17.96 | 73.19 | rtx4090* | 6 | 80% |
| 15 | sn1 Apex | 56.4 | 448 | 491 | rtx4090* | 4 | 53% |
| 16 | sn28 SayGM | 55.9 | 12.83 | 1,475 | rtx4090* | 141 | 15% |
| 17 | sn11 TrajectoryRL | 53.9 | 209 | 545 | rtx4090* | 26 | 10% |
| 18 | sn141 TensorArx | 53.8 | 4,820 | 6,748 | rtx4090* | 2 | 70% |
| 19 | sn114 bitts.io | 53.3 | 90.16 | 5,850 | cpu-small | 10 | 54% |
| 20 | sn102 ConnitoAI | 52.6 | 141 | 141 = | rtx4090* | 6 | 25% |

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
| wide (<30%) | 25 |
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 21 |
| captured (>90%) | 37 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 108 |
| README keywords (GUESS) | 15 |
| min_compute.yml (curated) | 14 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-29T22:28 | sn38 | SCORING_COMMIT | sn38 commit touches scoring: Run the validator with a certificate the  |
| 2026-12-29T22:28 | sn70 | BURN_DROP | sn70 burn fell 1.000 -> 0.834 - miners can earn again |
| 2026-12-29T22:28 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Register measured Finney runtime 604 and  |
| 2026-12-29T22:28 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-29T22:28 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Simplify the Live miner table header and |
| 2026-12-29T22:28 | sn140 | SCORING_COMMIT | sn140 commit touches scoring: Update miner setup docs and .env.example |
| 2026-12-29T22:28 | sn140 | README_TASK_DIFF | sn140 README task/scoring sections changed |
| 2026-12-29T16:42 | sn25 | RELEASE | sn25 released v2026.12.29-1137533580 |
| 2026-12-29T16:42 | sn51 | RELEASE | sn51 released executor-v1.240 |
| 2026-12-29T16:42 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: VerifyX: a shorter wait for the speed tes |
| 2026-12-29T16:42 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: Affine task IFEval and 15-point  |
| 2026-12-29T16:42 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-29T16:42 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Fold Live tables and compare settled min |
| 2026-12-29T08:14 | sn51 | RELEASE | sn51 released executor-v1.239 |
| 2026-12-29T08:14 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9022 - [P4] Validator: a rented pod k |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

