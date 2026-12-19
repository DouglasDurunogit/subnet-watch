# Subnet watch — dashboard

_snapshot 2026-12-19T07:00:54Z · block 9754933 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 62 of 140

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 140 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **62** | income beats machine cost |
| New events this window | 3 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 21 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 79.2 | 129 | 238 | cpu-small | 7 | 24% |
| 2 | sn35 TTedu | 74.3 | 1,299 | 2,079 | cpu-small | 11 | 22% |
| 3 | sn121 sundae_bar | 73.3 | 772 | 772 = | cpu-small | 2 | 50% |
| 4 | sn97 Ingot | 72.3 | 1,473 | 1,473 = | rtx4090* | 3 | 33% |
| 5 | sn3 Teutonic | 70.8 | 940 | 940 = | rtx4090* | 5 | 50% |
| 6 | sn116 Carbon | 69.8 | 699 | 3,497 | rtx4090* | 6 | 48% |
| 7 | sn120 Affine | 69.1 | 218 | 2,263 | cpu-small | 107 | 9% |
| 8 | sn137 Prexon AI | 67.1 | 310 | 446 | rtx4090* | 4 | 70% |
| 9 | sn53 engy | 66.9 | 299 | 2,907 | rtx4090 | 9 | 57% |
| 10 | sn39 Kokoah | 65.1 | 169 | 1,357 | rtx4090* | 14 | 27% |
| 11 | sn91 cascade | 63.9 | 121 | 450 | rtx4090* | 5 | 40% |
| 12 | sn107 Minos | 63.7 | 100 | 8,560 | cpu-small | 20 | 80% |
| 13 | sn67 Harnyx | 63.7 | 1.76 | 268 | cpu-small | 136 | 22% |
| 14 | sn56 Gradients | 61.6 | 406 | 2,535 | a100-80 | 8 | 38% |
| 15 | sn127 Zils | 59.5 | 31.45 | 41.36 | rtx4090 | 7 | 79% |
| 16 | sn82 Noah | 58.8 | 64.24 | 184 | rtx4090* | 79 | 4% |
| 17 | sn114 bitts.io | 58.3 | 318 | 484 | cpu-small | 9 | 34% |
| 18 | sn117 everyframe.studi | 56.7 | 13.86 | 214 | rtx4090* | 27 | 33% |
| 19 | sn135 Layer 1 | 55 | 7,947 | 12,705 | rtx4090* | 2 | 80% |
| 20 | sn14 Cacheon | 55 | 291 | 1,682 | rtx4090* | 5 | 74% |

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
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 23 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 105 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-19T07:01 | sn25 | RELEASE | sn25 released v2026.12.18-1128571400 |
| 2026-12-19T07:01 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge fix/sn-wallet-challenge-bound-1218: |
| 2026-12-19T07:01 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2102 from leadpoet/co |
| 2026-12-19T01:29 | sn25 | RELEASE | sn25 released v2026.12.18-1128403250 |
| 2026-12-19T01:29 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-19T01:29 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Validate customer parameters before disp |
| 2026-12-18T22:16 | sn28 | RELEASE | sn28 released v0.6.18 |
| 2026-12-18T22:16 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: feat(evaluation): cap each source file a |
| 2026-12-18T18:20 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Add 2K Math-Verify scores and use them for |
| 2026-12-18T18:20 | sn28 | RELEASE | sn28 released v0.6.17 |
| 2026-12-18T18:20 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Add four Chutes TEE models to the verifie |
| 2026-12-18T18:20 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-18T18:20 | sn42 | RELEASE | sn42 released v0.6.62 |
| 2026-12-18T18:20 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.62: the reference miner can f |
| 2026-12-18T18:20 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

