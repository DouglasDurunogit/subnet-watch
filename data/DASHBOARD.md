# Subnet watch — dashboard

_snapshot 2026-12-24T07:41:22Z · block 9791136 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 49 of 143

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 143 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **49** | income beats machine cost |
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
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 11 | `████` |
| ≥0.99 dead | 27 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 109 | 181 | cpu-small | 8 | 19% |
| 2 | sn35 TTedu | 73.1 | 723 | 1,234 | cpu-small | 10 | 33% |
| 3 | sn39 Kokoah | 68.5 | 480 | 998 | rtx4090* | 10 | 22% |
| 4 | sn116 Carbon | 68.3 | 439 | 1,479 | rtx4090* | 10 | 23% |
| 5 | sn120 Affine | 66.1 | 232 | 4,838 | rtx4090* | 10 | 55% |
| 6 | sn91 cascade | 65.2 | 177 | 487 | rtx4090* | 5 | 40% |
| 7 | sn3 Teutonic | 63.4 | 104 | 1,573 | rtx4090* | 17 | 42% |
| 8 | sn107 Minos | 63.1 | 88.90 | 7,606 | cpu-small | 20 | 80% |
| 9 | sn67 Harnyx | 62.4 | 1.16 | 106 | cpu-small | 143 | 10% |
| 10 | sn56 Gradients | 61.5 | 394 | 2,780 | a100-80 | 10 | 38% |
| 11 | sn2 DaniLabs | 61.2 | 52.81 | 60.53 | rtx4090* | 6 | 81% |
| 12 | sn53 engy | 61 | 1,748 | 2,735 | rtx4090 | 6 | 50% |
| 13 | sn111 Claims | 57.9 | 20.07 | 90.85 | rtx4090* | 4 | 89% |
| 14 | sn97 Ingot | 57.1 | 557 | 1,547 | rtx4090* | 6 | 34% |
| 15 | sn82 Noah | 56 | 54.33 | 197 | rtx4090* | 79 | 4% |
| 16 | sn1 Apex | 55.9 | 384 | 471 | rtx4090* | 4 | 55% |
| 17 | sn23 Trishool | 54.7 | 1,508 | 1,508 = | cpu-small | 1 | 100% |
| 18 | sn102 ConnitoAI | 54.5 | 253 | 253 = | rtx4090* | 4 | 25% |
| 19 | sn28 SayGM | 54 | 7.96 | 520 | rtx4090* | 135 | 25% |
| 20 | sn11 TrajectoryRL | 53.4 | 184 | 483 | rtx4090* | 26 | 10% |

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
| concentrated (30–60%) | 26 |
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
| 2026-12-24T07:41 | sn51 | RELEASE | sn51 released executor-v1.228 |
| 2026-12-24T07:41 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: Revert "DAH-8642 - Name a pod the validat |
| 2026-12-24T07:41 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: Merge pull request #273 from fugal-ai/doc |
| 2026-12-24T07:41 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2201 from leadpoet/co |
| 2026-12-24T07:41 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: feat(miner): say why each lane B architec |
| 2026-12-24T07:41 | sn143 | NEW_SUBNET | NEW SUBNET sn143 "glagolitic_initial_izhe" first seen |
| 2026-12-24T01:23 | sn30 | RELEASE | sn30 released v0.1.5 — Treasury emission routing, protocol 2046 |
| 2026-12-24T01:23 | sn30 | SCORING_COMMIT | sn30 commit touches scoring: docs(mainnet): stop the old validator wit |
| 2026-12-24T01:23 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2196 from leadpoet/co |
| 2026-12-24T01:23 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Show cumulative miner earnings in TAO an |
| 2026-12-24T01:23 | sn120 | README_TASK_DIFF | sn120 README task/scoring sections changed |
| 2026-12-24T01:23 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Let verified operators opt individual ho |
| 2026-12-23T20:50 | sn35 | SCORING_COMMIT | sn35 commit touches scoring: The dataset keeps the lectures a decision |
| 2026-12-23T20:50 | sn42 | RELEASE | sn42 released v0.6.67 |
| 2026-12-23T20:50 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.67: the validators judge with |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

