# Subnet watch — dashboard

_snapshot 2026-12-30T23:37:04Z · block 9837982 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 50 of 146

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 146 | everything on chain |
| Pays miners at all | 114 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **50** | income beats machine cost |
| New events this window | 4 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 5 | `██` |
| ≥0.99 dead | 32 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 113 | 181 | cpu-small | 7 | 22% |
| 2 | sn35 TTedu | 73.4 | 1,039 | 2,532 | cpu-small | 7 | 33% |
| 3 | sn53 engy | 71.5 | 1,162 | 2,500 | rtx4090 | 7 | 41% |
| 4 | sn67 Harnyx | 71.1 | 15.55 | 189 | cpu-small | 35 | 20% |
| 5 | sn116 Carbon | 70 | 745 | 2,183 | rtx4090* | 6 | 38% |
| 6 | sn120 Affine | 68 | 412 | 1,856 | rtx4090* | 15 | 27% |
| 7 | sn39 Kokoah | 68 | 402 | 854 | rtx4090* | 9 | 25% |
| 8 | sn91 cascade | 66.8 | 288 | 428 | rtx4090* | 5 | 38% |
| 9 | sn56 Gradients | 64.9 | 1,098 | 2,169 | a100-80 | 5 | 34% |
| 10 | sn127 Zils | 60 | 37.27 | 67.60 | rtx4090 | 7 | 67% |
| 11 | sn2 DaniLabs | 59.4 | 30.44 | 43.05 | rtx4090* | 7 | 80% |
| 12 | sn1 Apex | 55.6 | 346 | 434 | rtx4090* | 4 | 56% |
| 13 | sn5 Hone | 54.8 | 11.95 | 29.21 | rtx4090* | 245 | 1% |
| 14 | sn97 Ingot | 54.8 | 8.38 | 1,284 | rtx4090* | 20 | 34% |
| 15 | sn141 TensorArx | 53.5 | 4,147 | 4,648 | rtx4090* | 2 | 56% |
| 16 | sn114 bitts.io | 52.7 | 77.44 | 5,093 | cpu-small | 10 | 54% |
| 17 | sn107 Minos | 51.7 | 72.10 | 6,184 | cpu-small | 20 | 80% |
| 18 | sn102 ConnitoAI | 51.4 | 101 | 101 = | rtx4090* | 7 | 25% |
| 19 | sn92 REAX | 51 | 95.80 | 95.80 = | rtx4090 | 8 | 90% |
| 20 | sn129 Microtensor | 50 | n/a | n/a | cpu-small | 1 | 100% |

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
| wide (<30%) | 23 |
| concentrated (30–60%) | 25 |
| dominated (60–90%) | 21 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 109 |
| README keywords (GUESS) | 15 |
| min_compute.yml (curated) | 14 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-30T23:37 | sn5 | SCORING_COMMIT | sn5 commit touches scoring: Do not score a round that no miner passed |
| 2026-12-30T23:37 | sn6 | README_TASK_DIFF | sn6 README task/scoring sections changed |
| 2026-12-30T23:37 | sn53 | SCORING_COMMIT | sn53 commit touches scoring: Merge pull request #79 from hanlinai/perf |
| 2026-12-30T23:37 | sn76 | BURN_DROP | sn76 burn fell 0.999 -> 0.655 - miners can earn again |
| 2026-12-30T18:07 | sn25 | RELEASE | sn25 released v2026.12.30-1138333630 |
| 2026-12-30T18:07 | sn42 | RELEASE | sn42 released v0.6.70 |
| 2026-12-30T18:07 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: validator: chain calls on their own threa |
| 2026-12-30T18:07 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9244 - [P2] Validator: command output |
| 2026-12-30T10:35 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9019 - [P1] Validator keeps the last  |
| 2026-12-30T10:35 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Log eval progress and running scores for  |
| 2026-12-30T10:35 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-30T10:35 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: lane B: memory-bounded reply scoring + re |
| 2026-12-30T02:57 | sn25 | RELEASE | sn25 released v2026.12.29-1137904310 |
| 2026-12-30T02:57 | sn51 | RELEASE | sn51 released executor-v1.241 |
| 2026-12-30T02:57 | sn70 | RELEASE | sn70 released validator-v0.17.3 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

