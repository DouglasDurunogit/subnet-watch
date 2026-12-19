# Subnet watch — dashboard

_snapshot 2026-12-19T01:29:11Z · block 9753275 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 65 of 140

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 140 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **65** | income beats machine cost |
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
| 1 | sn42 CADmind | 79.1 | 125 | 234 | cpu-small | 7 | 25% |
| 2 | sn133 signet | 75.3 | 1,407 | 1,407 = | cpu-small | 1 | 100% |
| 3 | sn35 TTedu | 74.2 | 1,257 | 2,012 | cpu-small | 11 | 22% |
| 4 | sn121 sundae_bar | 73.2 | 753 | 753 = | cpu-small | 2 | 50% |
| 5 | sn97 Ingot | 72.2 | 1,422 | 1,422 = | rtx4090* | 3 | 33% |
| 6 | sn3 Teutonic | 70.7 | 906 | 906 = | rtx4090* | 5 | 50% |
| 7 | sn116 Carbon | 69.7 | 669 | 3,348 | rtx4090* | 6 | 48% |
| 8 | sn120 Affine | 69 | 216 | 2,238 | cpu-small | 107 | 9% |
| 9 | sn1 Apex | 67.8 | 387 | 460 | rtx4090* | 4 | 56% |
| 10 | sn137 Prexon AI | 67 | 303 | 436 | rtx4090* | 4 | 70% |
| 11 | sn53 engy | 66.7 | 284 | 2,764 | rtx4090 | 9 | 57% |
| 12 | sn67 Harnyx | 64 | 1.89 | 249 | cpu-small | 134 | 21% |
| 13 | sn91 cascade | 63.8 | 116 | 434 | rtx4090* | 5 | 40% |
| 14 | sn107 Minos | 63.5 | 96.81 | 8,275 | cpu-small | 20 | 80% |
| 15 | sn39 Kokoah | 62.5 | 77.50 | 906 | rtx4090* | 14 | 28% |
| 16 | sn56 Gradients | 61.5 | 390 | 2,445 | a100-80 | 8 | 38% |
| 17 | sn2 DaniLabs | 61.4 | 55.45 | 167 | rtx4090* | 4 | 81% |
| 18 | sn127 Zils | 59.3 | 30.06 | 39.63 | rtx4090 | 7 | 79% |
| 19 | sn15 ORO | 59 | 1.32 | 3.44 | cpu-small | 46 | 98% |
| 20 | sn82 Noah | 58.6 | 62.15 | 179 | rtx4090* | 79 | 4% |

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
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 24 |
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
| 2026-12-18T18:20 | sn51 | RELEASE | sn51 released lium-protocol-v2.24.0 |
| 2026-12-18T18:20 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8279 - [P4] Validator reports a pulle |
| 2026-12-18T18:20 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2094 from leadpoet/cl |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

