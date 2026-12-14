# Subnet watch — dashboard

_snapshot 2026-12-14T00:48:24Z · block 9717083 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 66 of 138

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 138 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **66** | income beats machine cost |
| New events this window | 12 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 89 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 19 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.1 | 97.14 | 178 | cpu-small | 8 | 21% |
| 2 | sn3 Teutonic | 73.2 | 1,947 | 3,251 | rtx4090* | 3 | 50% |
| 3 | sn120 Affine | 72.5 | 1,576 | 1,576 = | rtx4090* | 10 | 10% |
| 4 | sn97 Ingot | 71.4 | 1,112 | 1,112 = | rtx4090* | 3 | 33% |
| 5 | sn116 Carbon | 71.1 | 1,013 | 3,056 | rtx4090* | 5 | 38% |
| 6 | sn35 TTedu | 70.5 | 489 | 956 | cpu-small | 10 | 40% |
| 7 | sn53 engy | 68.1 | 418 | 2,996 | rtx4090 | 12 | 29% |
| 8 | sn1 Apex | 67.8 | 389 | 423 | rtx4090* | 4 | 53% |
| 9 | sn67 Harnyx | 63.9 | 1.71 | 296 | cpu-small | 117 | 28% |
| 10 | sn39 Kokoah | 63.4 | 104 | 651 | rtx4090* | 18 | 28% |
| 11 | sn107 Minos | 62.8 | 81.36 | 6,968 | cpu-small | 20 | 80% |
| 12 | sn56 Gradients | 61.4 | 377 | 2,306 | a100-80 | 8 | 40% |
| 13 | sn15 ORO | 60.7 | 1.60 | 3.85 | cpu-small | 54 | 98% |
| 14 | sn7 Tensorader | 60.6 | 44.09 | 77.68 | rtx4090* | 21 | 7% |
| 15 | sn82 Noah | 59.1 | 64.70 | 178 | rtx4090* | 79 | 4% |
| 16 | sn117 everyframe.studi | 57.7 | 18.79 | 140 | rtx4090* | 25 | 35% |
| 17 | sn14 Cacheon | 56.6 | 467 | 2,675 | rtx4090* | 5 | 74% |
| 18 | sn127 Zils | 56.5 | 12.13 | 25.70 | rtx4090 | 6 | 86% |
| 19 | sn135 Layer 1 | 55.2 | 8,496 | 15,480 | rtx4090* | 2 | 91% |
| 20 | sn23 Trishool | 55.2 | 1,744 | 1,744 = | cpu-small | 1 | 100% |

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
| wide (<30%) | 32 |
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 21 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 103 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-14T00:48 | sn21 | SCORING_COMMIT | sn21 commit touches scoring: test(miner stop): a stop committed in the |
| 2026-12-14T00:48 | sn25 | RELEASE | sn25 released v2026.12.13-1123900360 |
| 2026-12-14T00:48 | sn42 | RELEASE | sn42 released v0.6.49 |
| 2026-12-14T00:48 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8203 - [P4] Validator pays USD target |
| 2026-12-14T00:48 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Add verifiable GRPO roadmap entries (#152 |
| 2026-12-14T00:48 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify recovered research exports against |
| 2026-12-14T00:48 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: fix(miner-bonus): auto-sync live SN116 s |
| 2026-12-14T00:48 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-14T00:48 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Merge live score feed and Python client  |
| 2026-12-14T00:48 | sn127 | RELEASE | sn127 released Release bacb835 |
| 2026-12-14T00:48 | sn129 | SCORING_COMMIT | sn129 commit touches scoring: Pin the 0.13.2 validator image in compos |
| 2026-12-14T00:48 | sn138 | NEW_SUBNET | NEW SUBNET sn138 "glagolitic_dobro" first seen |
| 2026-12-13T09:05 | sn25 | RELEASE | sn25 released v2026.12.12-1123250460 |
| 2026-12-13T09:05 | sn42 | RELEASE | sn42 released v0.6.48 |
| 2026-12-13T09:05 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.48: the miner loads only the  |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

