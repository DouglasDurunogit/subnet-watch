# Subnet watch — dashboard

_snapshot 2026-12-18T06:28:54Z · block 9747573 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 62 of 140

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 140 | everything on chain |
| Pays miners at all | 117 | `miner_burn` < 0.99 |
| Ranked | 117 | passed every gate |
| **Positive margin** | **62** | income beats machine cost |
| New events this window | 4 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 92 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 23 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.2 | 98.99 | 200 | cpu-small | 8 | 22% |
| 2 | sn3 Teutonic | 70.5 | 861 | 3,470 | rtx4090* | 5 | 50% |
| 3 | sn35 TTedu | 69.9 | 424 | 1,700 | cpu-small | 11 | 40% |
| 4 | sn116 Carbon | 69.1 | 574 | 4,376 | rtx4090* | 7 | 64% |
| 5 | sn120 Affine | 68 | 157 | 157 = | cpu-small | 10 | 10% |
| 6 | sn1 Apex | 67.9 | 400 | 426 | rtx4090* | 4 | 54% |
| 7 | sn53 engy | 66.9 | 296 | 2,854 | rtx4090 | 9 | 57% |
| 8 | sn137 Prexon AI | 66.8 | 284 | 409 | rtx4090* | 4 | 70% |
| 9 | sn131 Unidroid | 65.6 | 211 | 759 | rtx4090* | 4 | 70% |
| 10 | sn67 Harnyx | 65.6 | 3.20 | 280 | cpu-small | 125 | 22% |
| 11 | sn91 cascade | 64 | 123 | 431 | rtx4090* | 5 | 41% |
| 12 | sn107 Minos | 63.2 | 92.53 | 7,912 | cpu-small | 20 | 80% |
| 13 | sn39 Kokoah | 62.3 | 74.43 | 873 | rtx4090* | 14 | 28% |
| 14 | sn56 Gradients | 60.6 | 297 | 1,414 | a100-80 | 8 | 40% |
| 15 | sn82 Noah | 60 | 58.39 | 168 | rtx4090* | 80 | 4% |
| 16 | sn15 ORO | 58.9 | 1.24 | 3.29 | cpu-small | 46 | 98% |
| 17 | sn127 Zils | 58.6 | 23.72 | 35.58 | rtx4090 | 7 | 81% |
| 18 | sn114 bitts.io | 57.4 | 255 | 383 | cpu-small | 9 | 35% |
| 19 | sn117 everyframe.studi | 55.2 | 8.77 | 89.22 | rtx4090* | 27 | 56% |
| 20 | sn23 Trishool | 54.9 | 1,557 | 1,557 = | cpu-small | 1 | 100% |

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
| concentrated (30–60%) | 31 |
| dominated (60–90%) | 22 |
| captured (>90%) | 33 |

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
| 2026-12-18T06:29 | sn28 | RELEASE | sn28 released v0.6.16 |
| 2026-12-18T06:29 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-18T06:29 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Register separate Mini output and reasoni |
| 2026-12-18T06:29 | sn140 | NEW_SUBNET | NEW SUBNET sn140 "glagolitic_zhivete" first seen |
| 2026-12-18T00:53 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-18T00:53 | sn94 | SCORING_COMMIT | sn94 commit touches scoring: fix(security): harden stdlib Draft 2020-1 |
| 2026-12-17T21:10 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Merge pull request #12 from DaniLabsAI/fix |
| 2026-12-17T21:10 | sn33 | BURN_DROP | sn33 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-17T21:10 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Raise the miner's catalog bounds to 4,096 |
| 2026-12-17T21:10 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Register 20 bounded workflow repair batch |
| 2026-12-17T21:10 | sn76 | BURN_DROP | sn76 burn fell 0.992 -> 0.640 - miners can earn again |
| 2026-12-17T21:10 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Keep forecast polling independent of scor |
| 2026-12-17T21:10 | sn82 | README_TASK_DIFF | sn82 README task/scoring sections changed |
| 2026-12-17T21:10 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: cleanup: remove legacy pre-v2 eval, benc |
| 2026-12-17T21:10 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: feat(validator): keep a failed job's log |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

