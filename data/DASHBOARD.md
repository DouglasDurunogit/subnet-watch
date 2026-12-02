# Subnet watch — dashboard

_snapshot 2026-12-02T17:52:23Z · block 9635823 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 57 of 132

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 132 | everything on chain |
| Pays miners at all | 110 | `miner_burn` < 0.99 |
| Ranked | 110 | passed every gate |
| **Positive margin** | **57** | income beats machine cost |
| New events this window | 24 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 79 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 10 | `████` |
| ≥0.99 dead | 22 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 80.6 | 182 | 245 | cpu-small | 7 | 22% |
| 2 | sn35 TTedu | 80.5 | 6,532 | 10,490 | cpu-small | 2 | 80% |
| 3 | sn107 Minos | 76.9 | 84.48 | 7,230 | cpu-small | 20 | 80% |
| 4 | sn116 Carbon | 75.2 | 3,449 | 3,449 = | rtx4090* | 3 | 50% |
| 5 | sn121 sundae_bar | 73.7 | 858 | 858 = | cpu-small | 2 | 50% |
| 6 | sn14 Cacheon | 72.6 | 1,630 | 2,721 | rtx4090* | 3 | 60% |
| 7 | sn53 engy | 71.1 | 1,024 | 6,386 | rtx4090 | 8 | 39% |
| 8 | sn1 Apex | 67.9 | 401 | 557 | rtx4090* | 5 | 43% |
| 9 | sn61 RedTeam | 66.5 | 264 | 940 | rtx4090* | 7 | 40% |
| 10 | sn124 Swarm | 66 | 230 | 1,129 | rtx4090* | 10 | 29% |
| 11 | sn111 Claims | 65.5 | 197 | 710 | rtx4090* | 4 | 43% |
| 12 | sn15 ORO | 65.2 | 4.88 | 7,577 | cpu-small | 76 | 95% |
| 13 | sn67 Harnyx | 64.7 | 2.35 | 292 | cpu-small | 99 | 25% |
| 14 | sn39 Kokoah | 63 | 91.84 | 1,264 | rtx4090* | 15 | 29% |
| 15 | sn56 Gradients | 61.3 | 365 | 2,368 | a100-80 | 9 | 33% |
| 16 | sn3 Teutonic | 60.8 | 1,651 | 3,311 | rtx4090* | 4 | 40% |
| 17 | sn127 Zils | 59.6 | 32.04 | 42.11 | rtx4090 | 5 | 89% |
| 18 | sn97 Ingot | 59.4 | 1,077 | 1,077 = | rtx4090* | 4 | 25% |
| 19 | sn28 SayGM | 58.3 | 25.37 | 613 | rtx4090* | 130 | 26% |
| 20 | sn7 Tensorader | 57.3 | 18.00 | 165 | rtx4090* | 56 | 8% |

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
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 17 |
| captured (>90%) | 33 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 100 |
| README keywords (GUESS) | 12 |
| min_compute.yml (curated) | 12 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-02T17:52 | sn1 | RELEASE | sn1 released v4.8.1 |
| 2026-12-02T17:52 | sn2 | BURN_DROP | sn2 burn fell 1.000 -> 0.820 - miners can earn again |
| 2026-12-02T17:52 | sn7 | README_TASK_DIFF | sn7 README task/scoring sections changed |
| 2026-12-02T17:52 | sn12 | RELEASE | sn12 released miner-staging-2026-12-02-46900428952-470-1: fix: chsdk d |
| 2026-12-02T17:52 | sn24 | RELEASE | sn24 released v0.4.0 |
| 2026-12-02T17:52 | sn28 | RELEASE | sn28 released v0.6.2 |
| 2026-12-02T17:52 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Accept owner conviction reports in miner  |
| 2026-12-02T17:52 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-02T17:52 | sn42 | RELEASE | sn42 released v0.6.34 |
| 2026-12-02T17:52 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.33: the operator can clear mi |
| 2026-12-02T17:52 | sn51 | RELEASE | sn51 released executor-v1.208 |
| 2026-12-02T17:52 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7333 - [P4] Validator: measure a dock |
| 2026-12-02T17:52 | sn66 | RELEASE | sn66 released v2026.12.02 |
| 2026-12-02T17:52 | sn66 | SCORING_COMMIT | sn66 commit touches scoring: Allow large research archives and extend  |
| 2026-12-02T17:52 | sn70 | RELEASE | sn70 released Miner image image-v2026.12.02 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

