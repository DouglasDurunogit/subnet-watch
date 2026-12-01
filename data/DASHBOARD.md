# Subnet watch — dashboard

_snapshot 2026-12-01T04:04:10Z · block 9624482 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 57 of 131

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 131 | everything on chain |
| Pays miners at all | 108 | `miner_burn` < 0.99 |
| Ranked | 108 | passed every gate |
| **Positive margin** | **57** | income beats machine cost |
| New events this window | 17 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 79 | `████████████████████████████` |
| 0–0.2 | 3 | `█` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 10 | `████` |
| ≥0.99 dead | 23 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 81.5 | 233 | 234 | cpu-small | 5 | 20% |
| 2 | sn107 Minos | 76.9 | 85.46 | 7,313 | cpu-small | 20 | 80% |
| 3 | sn116 Carbon | 74.6 | 2,938 | 2,938 = | rtx4090* | 3 | 47% |
| 4 | sn53 engy | 69.4 | 619 | 3,151 | rtx4090 | 8 | 49% |
| 5 | sn1 Apex | 69 | 546 | 563 | rtx4090* | 5 | 41% |
| 6 | sn61 RedTeam | 66.7 | 282 | 937 | rtx4090* | 6 | 40% |
| 7 | sn124 Swarm | 66.3 | 256 | 1,196 | rtx4090* | 8 | 30% |
| 8 | sn39 Kokoah | 65.8 | 213 | 344 | rtx4090* | 9 | 44% |
| 9 | sn111 Claims | 65.6 | 200 | 720 | rtx4090* | 4 | 43% |
| 10 | sn15 ORO | 64.9 | 4.67 | 7,632 | cpu-small | 78 | 95% |
| 11 | sn67 Harnyx | 63.8 | 1.65 | 401 | cpu-small | 89 | 33% |
| 12 | sn28 SayGM | 61.8 | 67.34 | 687 | rtx4090* | 94 | 12% |
| 13 | sn66 conjectures | 61.2 | 53.46 | 834 | rtx4090* | 4 | 85% |
| 14 | sn3 Teutonic | 60.8 | 1,656 | 3,320 | rtx4090* | 4 | 40% |
| 15 | sn127 Zils | 58.5 | 22.88 | 43.63 | rtx4090 | 7 | 84% |
| 16 | sn120 Affine | 57.2 | 19,688 | 19,688 = | rtx4090* | 1 | 100% |
| 17 | sn56 Gradients | 57.2 | 108 | 2,396 | a100-80 | 13 | 33% |
| 18 | sn25 UR | 55.1 | 7.72 | 41.44 | rtx4090* | 12 | 45% |
| 19 | sn46 Instant | 53.7 | 78.67 | 92.22 | cpu-small | 14 | 8% |
| 20 | sn71 Leadpoet | 53.6 | 4.59 | 73.27 | rtx4090* | 6 | 88% |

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
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 24 |
| captured (>90%) | 27 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 99 |
| README keywords (GUESS) | 12 |
| min_compute.yml (curated) | 12 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-01T04:04 | sn1 | RELEASE | sn1 released v4.8.0 |
| 2026-12-01T04:04 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: miners can track orders & updated scoring; |
| 2026-12-01T04:04 | sn7 | README_TASK_DIFF | sn7 README task/scoring sections changed |
| 2026-12-01T04:04 | sn12 | RELEASE | sn12 released miner-staging-2026-11-30-46514291669-468-1: feat: miner  |
| 2026-12-01T04:04 | sn12 | SCORING_COMMIT | sn12 commit touches scoring: feat: miner download cache (#890) |
| 2026-12-01T04:04 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Merge pull request #4 from Komms-protocol |
| 2026-12-01T04:04 | sn32 | SCORING_COMMIT | sn32 commit touches scoring: humanizer/: sync with the evaluator (Cher |
| 2026-12-01T04:04 | sn35 | RELEASE | sn35 released TTedu 0.5.0 |
| 2026-12-01T04:04 | sn35 | SCORING_COMMIT | sn35 commit touches scoring: The agency guide: a hold can cover all re |
| 2026-12-01T04:04 | sn42 | RELEASE | sn42 released v0.6.31 |
| 2026-12-01T04:04 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7419 - [P2] Validator: no unrented in |
| 2026-12-01T04:04 | sn55 | BURN_DROP | sn55 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-01T04:04 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: v0.10.1: tests run the unpaused validator |
| 2026-12-01T04:04 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge remote-tracking branch 'origin/main |
| 2026-12-01T04:04 | sn76 | RELEASE | sn76 released Ormas subnet SDK 0.0.5 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

