# Subnet watch — dashboard

_snapshot 2026-12-20T14:53:34Z · block 9764497 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 61 of 141

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 141 | everything on chain |
| Pays miners at all | 120 | `miner_burn` < 0.99 |
| Ranked | 120 | passed every gate |
| **Positive margin** | **61** | income beats machine cost |
| New events this window | 4 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 21 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 109 | 213 | cpu-small | 8 | 22% |
| 2 | sn35 TTedu | 74.8 | 1,454 | 3,141 | cpu-small | 10 | 25% |
| 3 | sn97 Ingot | 72.3 | 1,465 | 1,465 = | rtx4090* | 3 | 33% |
| 4 | sn3 Teutonic | 70.7 | 924 | 3,720 | rtx4090* | 5 | 50% |
| 5 | sn116 Carbon | 70.5 | 862 | 1,600 | rtx4090* | 7 | 22% |
| 6 | sn120 Affine | 69 | 213 | 2,206 | cpu-small | 107 | 9% |
| 7 | sn137 Prexon AI | 67.4 | 340 | 489 | rtx4090* | 4 | 70% |
| 8 | sn53 engy | 67.1 | 319 | 3,066 | rtx4090 | 9 | 57% |
| 9 | sn39 Kokoah | 65 | 166 | 852 | rtx4090* | 15 | 19% |
| 10 | sn67 Harnyx | 64.1 | 2.01 | 240 | cpu-small | 131 | 21% |
| 11 | sn2 DaniLabs | 63.7 | 111 | 114 | rtx4090* | 4 | 80% |
| 12 | sn107 Minos | 63.6 | 98.58 | 8,424 | cpu-small | 20 | 80% |
| 13 | sn56 Gradients | 61.5 | 399 | 2,493 | a100-80 | 8 | 38% |
| 14 | sn108 ChipForge | 61.2 | 53.53 | 352 | rtx4090* | 4 | 50% |
| 15 | sn127 Zils | 59.4 | 30.73 | 38.52 | rtx4090 | 6 | 84% |
| 16 | sn82 Noah | 59.3 | 63.27 | 182 | rtx4090* | 79 | 4% |
| 17 | sn114 bitts.io | 58.5 | 339 | 518 | cpu-small | 9 | 34% |
| 18 | sn54 Yanez | 57.9 | 0.55 | 841 | a4000 | 148 | 51% |
| 19 | sn117 everyframe.studi | 57 | 15.29 | 53.91 | rtx4090* | 29 | 54% |
| 20 | sn1 Apex | 56.3 | 437 | 475 | rtx4090* | 4 | 53% |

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
| dominated (60–90%) | 24 |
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
| 2026-12-20T14:54 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: Affine model compression task (# |
| 2026-12-20T14:54 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Pin both independently verified vault rec |
| 2026-12-20T14:54 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dual-Rail fees, miner side: signer gamma |
| 2026-12-20T14:54 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-20T08:39 | sn21 | RELEASE | sn21 released SN21 training data v9 (windows 2026-10-19 to 2026-11-01) |
| 2026-12-20T08:39 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2109 from leadpoet/cl |
| 2026-12-20T08:39 | sn129 | SCORING_COMMIT | sn129 commit touches scoring: Score pages by their components when the |
| 2026-12-20T02:26 | sn108 | BURN_DROP | sn108 burn fell 1.000 -> 0.519 - miners can earn again |
| 2026-12-19T23:36 | sn12 | RELEASE | sn12 released validator-staging-2026-12-19-50548791863-640-1: fix: acc |
| 2026-12-19T23:36 | sn12 | SCORING_COMMIT | sn12 commit touches scoring: fix: accept 2 MiB chain messages in valid |
| 2026-12-19T23:36 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-19T23:36 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Validate stop sequences and explain disp |
| 2026-12-19T20:36 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-19T20:36 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Show fully rolled out connector versions |
| 2026-12-19T20:36 | sn141 | NEW_SUBNET | NEW SUBNET sn141 "TensorArx" first seen |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

