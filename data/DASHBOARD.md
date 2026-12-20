# Subnet watch — dashboard

_snapshot 2026-12-20T08:39:16Z · block 9762625 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 62 of 141

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 141 | everything on chain |
| Pays miners at all | 120 | `miner_burn` < 0.99 |
| Ranked | 120 | passed every gate |
| **Positive margin** | **62** | income beats machine cost |
| New events this window | 3 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 7 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 8 | `██` |
| ≥0.99 dead | 21 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 112 | 222 | cpu-small | 8 | 23% |
| 2 | sn35 TTedu | 74.7 | 1,444 | 3,117 | cpu-small | 10 | 24% |
| 3 | sn121 sundae_bar | 73.3 | 770 | 770 = | cpu-small | 2 | 50% |
| 4 | sn3 Teutonic | 70.8 | 946 | 3,809 | rtx4090* | 5 | 50% |
| 5 | sn116 Carbon | 70 | 751 | 1,456 | rtx4090* | 8 | 20% |
| 6 | sn120 Affine | 69.1 | 218 | 2,258 | cpu-small | 107 | 9% |
| 7 | sn137 Prexon AI | 67.4 | 343 | 494 | rtx4090* | 4 | 70% |
| 8 | sn53 engy | 67.2 | 326 | 3,133 | rtx4090 | 9 | 57% |
| 9 | sn39 Kokoah | 65.1 | 171 | 874 | rtx4090* | 15 | 19% |
| 10 | sn67 Harnyx | 64.3 | 2.09 | 247 | cpu-small | 132 | 21% |
| 11 | sn107 Minos | 63.7 | 101 | 8,604 | cpu-small | 20 | 80% |
| 12 | sn108 ChipForge | 63.4 | 105 | 295 | rtx4090* | 4 | 50% |
| 13 | sn2 DaniLabs | 63.4 | 104 | 141 | rtx4090* | 4 | 80% |
| 14 | sn91 cascade | 62.4 | 77.84 | 164 | rtx4090* | 5 | 40% |
| 15 | sn56 Gradients | 61.6 | 408 | 2,548 | a100-80 | 8 | 38% |
| 16 | sn117 everyframe.studi | 59.6 | 33.31 | 125 | rtx4090* | 29 | 14% |
| 17 | sn127 Zils | 59.5 | 31.60 | 39.57 | rtx4090 | 6 | 84% |
| 18 | sn82 Noah | 59.2 | 63.99 | 183 | rtx4090* | 79 | 4% |
| 19 | sn114 bitts.io | 58.7 | 350 | 535 | cpu-small | 9 | 34% |
| 20 | sn54 Yanez | 58.6 | 0.84 | 857 | a4000 | 154 | 50% |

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
| wide (<30%) | 29 |
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 23 |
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
| 2026-12-19T17:46 | sn25 | RELEASE | sn25 released v2026.12.19-1128867900 |
| 2026-12-19T17:46 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2104 from leadpoet/cl |
| 2026-12-19T17:46 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Qwen4-35B-A3B on its own software stack,  |
| 2026-12-19T13:08 | sn61 | RELEASE | sn61 released 4.12.3 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

