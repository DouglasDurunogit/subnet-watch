# Subnet watch — dashboard

_snapshot 2026-12-13T09:05:26Z · block 9712372 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 63 of 137

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 137 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **63** | income beats machine cost |
| New events this window | 13 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 2 | `█` |
| 0.4–0.6 | 7 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 19 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78 | 95.47 | 181 | cpu-small | 8 | 22% |
| 2 | sn116 Carbon | 74.8 | 3,116 | 4,157 | rtx4090* | 3 | 50% |
| 3 | sn3 Teutonic | 73.3 | 1,968 | 3,286 | rtx4090* | 3 | 50% |
| 4 | sn120 Affine | 72.6 | 1,596 | 1,596 = | rtx4090* | 10 | 10% |
| 5 | sn97 Ingot | 71.4 | 1,128 | 1,128 = | rtx4090* | 3 | 33% |
| 6 | sn53 engy | 69.5 | 642 | 4,014 | rtx4090 | 12 | 29% |
| 7 | sn35 TTedu | 68.6 | 303 | 476 | cpu-small | 8 | 38% |
| 8 | sn1 Apex | 68.1 | 422 | 423 | rtx4090* | 4 | 53% |
| 9 | sn67 Harnyx | 63.7 | 1.55 | 302 | cpu-small | 117 | 28% |
| 10 | sn39 Kokoah | 63.4 | 103 | 648 | rtx4090* | 18 | 28% |
| 11 | sn107 Minos | 62.8 | 81.48 | 6,979 | cpu-small | 20 | 80% |
| 12 | sn56 Gradients | 61.4 | 382 | 2,334 | a100-80 | 8 | 40% |
| 13 | sn15 ORO | 60.6 | 1.60 | 5,608 | cpu-small | 53 | 98% |
| 14 | sn7 Tensorader | 60.3 | 40.78 | 130 | rtx4090* | 20 | 12% |
| 15 | sn82 Noah | 60.2 | 66.42 | 182 | rtx4090* | 80 | 4% |
| 16 | sn127 Zils | 56.5 | 12.34 | 26.06 | rtx4090 | 7 | 84% |
| 17 | sn132 kitani | 55.7 | 69.59 | 764 | a100-80 | 21 | 25% |
| 18 | sn14 Cacheon | 55.6 | 352 | 597 | rtx4090* | 5 | 74% |
| 19 | sn117 everyframe.studi | 55.5 | 9.67 | 90.35 | rtx4090* | 26 | 61% |
| 20 | sn135 Layer 1 | 55.4 | 9,415 | 17,358 | rtx4090* | 2 | 92% |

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
| dominated (60–90%) | 23 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 102 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-13T09:05 | sn25 | RELEASE | sn25 released v2026.12.12-1123250460 |
| 2026-12-13T09:05 | sn42 | RELEASE | sn42 released v0.6.48 |
| 2026-12-13T09:05 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.48: the miner loads only the  |
| 2026-12-13T09:05 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |
| 2026-12-13T09:05 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1896 from leadpoet/co |
| 2026-12-13T09:05 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(sandbox): a customer task's CPU budge |
| 2026-12-13T09:05 | sn90 | RELEASE | sn90 released v1.6.2 |
| 2026-12-13T09:05 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: docs: validator v1.6.0 to v1.6.2 (Hopper  |
| 2026-12-13T09:05 | sn90 | README_TASK_DIFF | sn90 README task/scoring sections changed |
| 2026-12-13T09:05 | sn91 | RELEASE | sn91 released laneb-v0.1.0-rc1 |
| 2026-12-13T09:05 | sn91 | README_TASK_DIFF | sn91 README task/scoring sections changed |
| 2026-12-13T09:05 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: dashboard: refine miner UX, frontier cli |
| 2026-12-13T09:05 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Merge pull request #36 from kitani-inc/c |
| 2026-12-12T21:06 | sn25 | RELEASE | sn25 released v2026.12.12-1123002430 |
| 2026-12-12T21:06 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Clarify the permanent HTTPS step for new  |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

