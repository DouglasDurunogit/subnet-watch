# Subnet watch — dashboard

_snapshot 2026-12-12T21:05:56Z · block 9708774 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 64 of 137

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 137 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **64** | income beats machine cost |
| New events this window | 10 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 89 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 18 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 77.9 | 91.15 | 191 | cpu-small | 8 | 23% |
| 2 | sn120 Affine | 72.5 | 1,569 | 1,569 = | rtx4090* | 10 | 10% |
| 3 | sn116 Carbon | 71.7 | 1,218 | 2,935 | rtx4090* | 6 | 38% |
| 4 | sn97 Ingot | 71.4 | 1,112 | 1,112 = | rtx4090* | 3 | 33% |
| 5 | sn53 engy | 69.6 | 657 | 4,105 | rtx4090 | 12 | 29% |
| 6 | sn1 Apex | 67.8 | 386 | 427 | rtx4090* | 4 | 54% |
| 7 | sn39 Kokoah | 66.1 | 234 | 830 | rtx4090* | 15 | 23% |
| 8 | sn67 Harnyx | 63 | 1.18 | 360 | cpu-small | 121 | 35% |
| 9 | sn107 Minos | 62.8 | 80.66 | 6,909 | cpu-small | 20 | 80% |
| 10 | sn56 Gradients | 61.4 | 376 | 2,299 | a100-80 | 8 | 40% |
| 11 | sn15 ORO | 61.4 | 1.81 | 4.01 | cpu-small | 55 | 97% |
| 12 | sn82 Noah | 60.1 | 51.67 | 209 | rtx4090* | 80 | 4% |
| 13 | sn7 Tensorader | 60 | 37.54 | 101 | rtx4090* | 21 | 9% |
| 14 | sn14 Cacheon | 58.2 | 755 | 2,071 | rtx4090* | 5 | 57% |
| 15 | sn76 Ormas | 57.3 | 15.94 | 16.12 | rtx4090* | 4 | 95% |
| 16 | sn35 TTedu | 57.2 | 219 | 219 = | cpu-small | 6 | 34% |
| 17 | sn4 Targon | 56.6 | 15,517 | 15,517 = | rtx4090* | 4 | 69% |
| 18 | sn28 SayGM | 56.6 | 15.20 | 1,295 | rtx4090* | 132 | 15% |
| 19 | sn127 Zils | 56.4 | 12.03 | 25.54 | rtx4090 | 7 | 84% |
| 20 | sn132 kitani | 55.6 | 67.34 | 746 | a100-80 | 25 | 26% |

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
| wide (<30%) | 31 |
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 23 |
| captured (>90%) | 33 |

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
| 2026-12-12T21:06 | sn25 | RELEASE | sn25 released v2026.12.12-1123002430 |
| 2026-12-12T21:06 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Clarify the permanent HTTPS step for new  |
| 2026-12-12T21:06 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Show SAE crown scorecards and compare com |
| 2026-12-12T21:06 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-12T21:06 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8156 Speed up validator fixtures and  |
| 2026-12-12T21:06 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Point Grafana link and trainer Loki defau |
| 2026-12-12T21:06 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1877 from leadpoet/fi |
| 2026-12-12T21:06 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: feat(orders): serve bridged eval jobs' pr |
| 2026-12-12T21:06 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Release SN116 Carbon-JAX v3.2 Wave 3A ch |
| 2026-12-12T21:06 | sn129 | SCORING_COMMIT | sn129 commit touches scoring: Pin the 0.13.0 validator image in compos |
| 2026-12-12T05:47 | sn1 | RELEASE | sn1 released v4.8.2 |
| 2026-12-12T05:47 | sn15 | RELEASE | sn15 released v3.0.12: feat(validator): cost cutoff on by default (COS |
| 2026-12-12T05:47 | sn15 | SCORING_COMMIT | sn15 commit touches scoring: feat(validator): cost cutoff on by defaul |
| 2026-12-12T05:47 | sn25 | RELEASE | sn25 released v2026.12.11-1122102120 |
| 2026-12-12T05:47 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Merge pull request #7 from Komms-protocol |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

