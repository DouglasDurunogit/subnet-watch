# Subnet watch — dashboard

_snapshot 2026-12-24T15:08:26Z · block 9793371 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 48 of 143

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 143 | everything on chain |
| Pays miners at all | 115 | `miner_burn` < 0.99 |
| Ranked | 115 | passed every gate |
| **Positive margin** | **48** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 88 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 28 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn35 TTedu | 85.2 | 584 | 2,632 | cpu-small | 11 | 27% |
| 2 | sn42 CADmind | 78.7 | 113 | 171 | cpu-small | 8 | 18% |
| 3 | sn116 Carbon | 68.2 | 428 | 1,371 | rtx4090* | 9 | 23% |
| 4 | sn120 Affine | 68.2 | 428 | 2,706 | rtx4090* | 10 | 31% |
| 5 | sn3 Teutonic | 65.7 | 204 | 1,670 | rtx4090* | 13 | 45% |
| 6 | sn91 cascade | 65.1 | 173 | 475 | rtx4090* | 5 | 40% |
| 7 | sn107 Minos | 63.2 | 90.38 | 7,732 | cpu-small | 20 | 80% |
| 8 | sn67 Harnyx | 62.6 | 1.16 | 106 | cpu-small | 148 | 10% |
| 9 | sn53 engy | 61.7 | 2,148 | 8,191 | rtx4090 | 6 | 50% |
| 10 | sn56 Gradients | 61.5 | 396 | 2,791 | a100-80 | 10 | 38% |
| 11 | sn2 DaniLabs | 60.6 | 44.16 | 74.34 | rtx4090* | 6 | 81% |
| 12 | sn39 Kokoah | 56.6 | 480 | 999 | rtx4090* | 10 | 22% |
| 13 | sn82 Noah | 56.2 | 53.99 | 191 | rtx4090* | 79 | 4% |
| 14 | sn1 Apex | 55.8 | 371 | 458 | rtx4090* | 4 | 57% |
| 15 | sn23 Trishool | 54.8 | 1,510 | 1,510 = | cpu-small | 1 | 100% |
| 16 | sn102 ConnitoAI | 54.5 | 251 | 265 | rtx4090* | 4 | 26% |
| 17 | sn11 TrajectoryRL | 53.3 | 177 | 490 | rtx4090* | 26 | 10% |
| 18 | sn97 Ingot | 53.2 | 173 | 1,595 | rtx4090* | 9 | 34% |
| 19 | sn114 bitts.io | 52.7 | 76.56 | 4,669 | cpu-small | 10 | 54% |
| 20 | sn28 SayGM | 52.4 | 6.09 | 714 | rtx4090* | 90 | 8% |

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
| 2026-12-24T07:41 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: feat(miner): say why each lane B architec |
| 2026-12-24T07:41 | sn143 | NEW_SUBNET | NEW SUBNET sn143 "glagolitic_initial_izhe" first seen |
| 2026-12-24T01:23 | sn30 | RELEASE | sn30 released v0.1.5 — Treasury emission routing, protocol 2046 |
| 2026-12-24T01:23 | sn30 | SCORING_COMMIT | sn30 commit touches scoring: docs(mainnet): stop the old validator wit |
| 2026-12-24T01:23 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2196 from leadpoet/co |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

