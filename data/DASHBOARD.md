# Subnet watch — dashboard

_snapshot 2026-12-19T20:36:29Z · block 9759011 · run_status **ok**_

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
| 0 (none) | 92 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 21 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 110 | 222 | cpu-small | 8 | 22% |
| 2 | sn35 TTedu | 74.2 | 1,256 | 2,261 | cpu-small | 11 | 24% |
| 3 | sn121 sundae_bar | 73.3 | 774 | 774 = | cpu-small | 2 | 50% |
| 4 | sn97 Ingot | 72.3 | 1,467 | 1,467 = | rtx4090* | 3 | 33% |
| 5 | sn116 Carbon | 71.1 | 1,026 | 2,618 | rtx4090* | 6 | 36% |
| 6 | sn3 Teutonic | 70.8 | 951 | 951 = | rtx4090* | 5 | 50% |
| 7 | sn120 Affine | 69.1 | 218 | 2,265 | cpu-small | 107 | 9% |
| 8 | sn137 Prexon AI | 67.4 | 340 | 489 | rtx4090* | 4 | 70% |
| 9 | sn53 engy | 67.3 | 331 | 7,933 | rtx4090 | 9 | 57% |
| 10 | sn39 Kokoah | 65.1 | 170 | 1,443 | rtx4090* | 14 | 28% |
| 11 | sn91 cascade | 63.9 | 122 | 454 | rtx4090* | 5 | 40% |
| 12 | sn107 Minos | 63.7 | 101 | 8,651 | cpu-small | 20 | 80% |
| 13 | sn67 Harnyx | 63.7 | 1.66 | 257 | cpu-small | 138 | 22% |
| 14 | sn56 Gradients | 61.6 | 410 | 2,563 | a100-80 | 8 | 38% |
| 15 | sn98 NeverPlayAlone | 60.3 | 560 | 560 = | cpu-small | 1 | 100% |
| 16 | sn117 everyframe.studi | 60 | 37.81 | 108 | rtx4090* | 29 | 8% |
| 17 | sn127 Zils | 59.5 | 31.81 | 39.81 | rtx4090 | 6 | 84% |
| 18 | sn82 Noah | 59 | 64.72 | 185 | rtx4090* | 79 | 4% |
| 19 | sn114 bitts.io | 58.7 | 353 | 539 | cpu-small | 9 | 34% |
| 20 | sn54 Yanez | 57.3 | 0.35 | 852 | a4000 | 169 | 50% |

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
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 24 |
| captured (>90%) | 33 |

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
| 2026-12-19T20:36 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-19T20:36 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Show fully rolled out connector versions |
| 2026-12-19T20:36 | sn141 | NEW_SUBNET | NEW SUBNET sn141 "TensorArx" first seen |
| 2026-12-19T17:46 | sn25 | RELEASE | sn25 released v2026.12.19-1128867900 |
| 2026-12-19T17:46 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2104 from leadpoet/cl |
| 2026-12-19T17:46 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Qwen4-35B-A3B on its own software stack,  |
| 2026-12-19T13:08 | sn61 | RELEASE | sn61 released 4.12.3 |
| 2026-12-19T13:08 | sn61 | SCORING_COMMIT | sn61 commit touches scoring: Merge remote-tracking branch 'origin/dev' |
| 2026-12-19T13:08 | sn90 | README_TASK_DIFF | sn90 README task/scoring sections changed |
| 2026-12-19T13:08 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Hub: accept DeepSeek 1214 miners reporti |
| 2026-12-19T07:01 | sn25 | RELEASE | sn25 released v2026.12.18-1128571400 |
| 2026-12-19T07:01 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge fix/sn-wallet-challenge-bound-1218: |
| 2026-12-19T07:01 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2102 from leadpoet/co |
| 2026-12-19T01:29 | sn25 | RELEASE | sn25 released v2026.12.18-1128403250 |
| 2026-12-19T01:29 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

