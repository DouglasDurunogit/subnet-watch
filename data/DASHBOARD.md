# Subnet watch — dashboard

_snapshot 2026-12-20T22:38:49Z · block 9766823 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 60 of 141

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 141 | everything on chain |
| Pays miners at all | 120 | `miner_burn` < 0.99 |
| Ranked | 120 | passed every gate |
| **Positive margin** | **60** | income beats machine cost |
| New events this window | 3 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 92 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 21 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 110 | 212 | cpu-small | 8 | 22% |
| 2 | sn133 signet | 75.4 | 1,420 | 1,420 = | cpu-small | 1 | 100% |
| 3 | sn97 Ingot | 72.2 | 1,415 | 1,415 = | rtx4090* | 3 | 33% |
| 4 | sn116 Carbon | 70.8 | 931 | 1,289 | rtx4090* | 7 | 19% |
| 5 | sn53 engy | 67.2 | 321 | 3,090 | rtx4090 | 9 | 57% |
| 6 | sn137 Prexon AI | 66.5 | 265 | 383 | rtx4090* | 4 | 70% |
| 7 | sn39 Kokoah | 64.9 | 161 | 826 | rtx4090* | 15 | 19% |
| 8 | sn3 Teutonic | 64.2 | 131 | 547 | rtx4090* | 5 | 50% |
| 9 | sn67 Harnyx | 64.1 | 1.94 | 235 | cpu-small | 133 | 21% |
| 10 | sn107 Minos | 63.6 | 98.73 | 8,437 | cpu-small | 20 | 80% |
| 11 | sn2 DaniLabs | 63.5 | 105 | 122 | rtx4090* | 4 | 80% |
| 12 | sn108 ChipForge | 62.3 | 74.55 | 299 | rtx4090* | 4 | 51% |
| 13 | sn56 Gradients | 61.1 | 346 | 2,441 | a100-80 | 8 | 38% |
| 14 | sn35 TTedu | 61 | 689 | 920 | cpu-small | 10 | 22% |
| 15 | sn82 Noah | 59.3 | 61.60 | 178 | rtx4090* | 79 | 4% |
| 16 | sn127 Zils | 59.3 | 29.83 | 37.43 | rtx4090 | 6 | 84% |
| 17 | sn117 everyframe.studi | 58.9 | 26.62 | 110 | rtx4090* | 29 | 23% |
| 18 | sn114 bitts.io | 58.5 | 333 | 514 | cpu-small | 9 | 34% |
| 19 | sn54 Yanez | 56.2 | 0.07 | 808 | a4000 | 146 | 50% |
| 20 | sn1 Apex | 56.1 | 412 | 465 | rtx4090* | 4 | 54% |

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
| dominated (60–90%) | 25 |
| captured (>90%) | 35 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 106 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-20T22:39 | sn25 | RELEASE | sn25 released v2026.12.20-1129941130 |
| 2026-12-20T22:39 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Validate each predecessor ID and check th |
| 2026-12-20T22:39 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: docs(tokenomics): name no miner operator  |
| 2026-12-20T19:16 | sn28 | RELEASE | sn28 released v0.6.19-dev |
| 2026-12-20T19:16 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Add a Bedrock Runtime setup checklist for |
| 2026-12-20T19:16 | sn28 | README_TASK_DIFF | sn28 README task/scoring sections changed |
| 2026-12-20T19:16 | sn74 | BURN_DROP | sn74 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-20T19:16 | sn90 | RELEASE | sn90 released v1.7.1 |
| 2026-12-20T19:16 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: release(validator): v1.7.1: dashboard nam |
| 2026-12-20T14:54 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: Affine model compression task (# |
| 2026-12-20T14:54 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Pin both independently verified vault rec |
| 2026-12-20T14:54 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dual-Rail fees, miner side: signer gamma |
| 2026-12-20T14:54 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-20T08:39 | sn21 | RELEASE | sn21 released SN21 training data v9 (windows 2026-10-19 to 2026-11-01) |
| 2026-12-20T08:39 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2109 from leadpoet/cl |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

