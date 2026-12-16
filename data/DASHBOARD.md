# Subnet watch — dashboard

_snapshot 2026-12-16T17:04:05Z · block 9736358 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 61 of 139

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 139 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **61** | income beats machine cost |
| New events this window | 19 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 2 | `█` |
| 0.4–0.6 | 9 | `███` |
| 0.6–0.8 | 2 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 21 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 77.8 | 90.20 | 192 | cpu-small | 8 | 23% |
| 2 | sn35 TTedu | 72.4 | 798 | 2,539 | cpu-small | 11 | 26% |
| 3 | sn97 Ingot | 71.6 | 1,212 | 1,212 = | rtx4090* | 3 | 33% |
| 4 | sn3 Teutonic | 70.3 | 800 | 800 = | rtx4090* | 5 | 50% |
| 5 | sn114 bitts.io | 69.9 | 419 | 1,984 | cpu-small | 9 | 35% |
| 6 | sn116 Carbon | 69.4 | 617 | 2,384 | rtx4090* | 7 | 38% |
| 7 | sn34 Yugos | 68.4 | 464 | 4,006 | rtx4090* | 3 | 85% |
| 8 | sn1 Apex | 67.7 | 378 | 402 | rtx4090* | 4 | 53% |
| 9 | sn39 Kokoah | 67.4 | 342 | 739 | rtx4090* | 13 | 17% |
| 10 | sn53 engy | 66.8 | 290 | 6,978 | rtx4090 | 9 | 57% |
| 11 | sn131 Unidroid | 65.5 | 205 | 737 | rtx4090* | 4 | 70% |
| 12 | sn111 Claims | 64.5 | 144 | 525 | rtx4090* | 4 | 43% |
| 13 | sn120 Affine | 64.3 | 138 | 138 = | rtx4090* | 10 | 10% |
| 14 | sn107 Minos | 63.1 | 87.20 | 7,460 | cpu-small | 20 | 80% |
| 15 | sn67 Harnyx | 62.8 | 1.07 | 258 | cpu-small | 134 | 24% |
| 16 | sn56 Gradients | 61.3 | 371 | 2,272 | a100-80 | 8 | 40% |
| 17 | sn82 Noah | 59.3 | 57.69 | 165 | rtx4090* | 79 | 4% |
| 18 | sn127 Zils | 58.7 | 24.89 | 31.52 | rtx4090 | 6 | 84% |
| 19 | sn15 ORO | 57.5 | 1.09 | 5,226 | cpu-small | 48 | 98% |
| 20 | sn23 Trishool | 54.6 | 1,433 | 1,433 = | cpu-small | 1 | 100% |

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
| wide (<30%) | 28 |
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 21 |
| captured (>90%) | 36 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 105 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-16T17:04 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: feat(attestd): add Phala Confidential AI  |
| 2026-12-16T17:04 | sn42 | RELEASE | sn42 released v0.6.54 |
| 2026-12-16T17:04 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: operator gate override: a verification th |
| 2026-12-16T17:04 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |
| 2026-12-16T17:04 | sn43 | BURN_DROP | sn43 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-16T17:04 | sn46 | BURN_DROP | sn46 burn fell 0.998 -> 0.428 - miners can earn again |
| 2026-12-16T17:04 | sn51 | RELEASE | sn51 released lium-protocol-v2.23.0 |
| 2026-12-16T17:04 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7708 - [P3] Validator: a registry tha |
| 2026-12-16T17:04 | sn53 | RELEASE | sn53 released KVV results — kimi-k3.1-pro (2026-12-16) |
| 2026-12-16T17:04 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: compression formats and general  |
| 2026-12-16T17:04 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-16T17:04 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: Mechanism 1 guide: entry is open to every |
| 2026-12-16T17:04 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Fail over throttled ranked Kimi draws bet |
| 2026-12-16T17:04 | sn75 | RELEASE | sn75 released testnet/step5-92033 |
| 2026-12-16T17:04 | sn86 | BURN_DROP | sn86 burn fell 1.000 -> 0.000 - miners can earn again |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

