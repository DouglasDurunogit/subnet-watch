# Subnet watch — dashboard

_snapshot 2026-12-18T13:26:46Z · block 9749663 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 60 of 140

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 140 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **60** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 22 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 112 | 222 | cpu-small | 7 | 25% |
| 2 | sn35 TTedu | 74.3 | 1,284 | 2,518 | cpu-small | 10 | 21% |
| 3 | sn3 Teutonic | 70.4 | 837 | 3,372 | rtx4090* | 5 | 50% |
| 4 | sn116 Carbon | 69.2 | 578 | 3,506 | rtx4090* | 7 | 53% |
| 5 | sn120 Affine | 67.9 | 153 | 153 = | cpu-small | 10 | 10% |
| 6 | sn1 Apex | 67.7 | 375 | 400 | rtx4090* | 4 | 55% |
| 7 | sn137 Prexon AI | 66.9 | 293 | 422 | rtx4090* | 4 | 70% |
| 8 | sn53 engy | 66.5 | 265 | 6,447 | rtx4090 | 9 | 57% |
| 9 | sn67 Harnyx | 64.7 | 2.75 | 250 | cpu-small | 122 | 22% |
| 10 | sn91 cascade | 63.5 | 108 | 408 | rtx4090* | 5 | 40% |
| 11 | sn107 Minos | 63.3 | 90.14 | 7,641 | cpu-small | 20 | 80% |
| 12 | sn39 Kokoah | 62.2 | 70.85 | 835 | rtx4090* | 14 | 28% |
| 13 | sn56 Gradients | 60.8 | 321 | 2,376 | a100-80 | 8 | 40% |
| 14 | sn82 Noah | 60.2 | 57.39 | 166 | rtx4090* | 80 | 4% |
| 15 | sn127 Zils | 59 | 27.24 | 35.61 | rtx4090 | 8 | 76% |
| 16 | sn15 ORO | 58.7 | 1.18 | 3.17 | cpu-small | 46 | 98% |
| 17 | sn114 bitts.io | 57.3 | 249 | 373 | cpu-small | 9 | 35% |
| 18 | sn117 everyframe.studi | 56.1 | 11.51 | 159 | rtx4090* | 27 | 50% |
| 19 | sn135 Layer 1 | 54.6 | 6,579 | 10,197 | rtx4090* | 2 | 77% |
| 20 | sn14 Cacheon | 54.6 | 261 | 1,510 | rtx4090* | 5 | 74% |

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
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 22 |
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
| 2026-12-18T13:27 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Accept registry-leased NEAR compose versi |
| 2026-12-18T13:27 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8406, send and verify a single manual |
| 2026-12-18T13:27 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-18T13:27 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Record the verified finalized-event reade |
| 2026-12-18T13:27 | sn72 | BURN_DROP | sn72 burn fell 1.000 -> 0.640 - miners can earn again |
| 2026-12-18T13:27 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: feat(evaluation): draw conversations, qu |
| 2026-12-18T13:27 | sn139 | BURN_DROP | sn139 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-18T06:29 | sn28 | RELEASE | sn28 released v0.6.16 |
| 2026-12-18T06:29 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-18T06:29 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Register separate Mini output and reasoni |
| 2026-12-18T06:29 | sn140 | NEW_SUBNET | NEW SUBNET sn140 "glagolitic_zhivete" first seen |
| 2026-12-18T00:53 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-18T00:53 | sn94 | SCORING_COMMIT | sn94 commit touches scoring: fix(security): harden stdlib Draft 2020-1 |
| 2026-12-17T21:10 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Merge pull request #12 from DaniLabsAI/fix |
| 2026-12-17T21:10 | sn33 | BURN_DROP | sn33 burn fell 1.000 -> 0.000 - miners can earn again |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

