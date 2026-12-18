# Subnet watch — dashboard

_snapshot 2026-12-18T00:52:39Z · block 9745892 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 60 of 139

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 139 | everything on chain |
| Pays miners at all | 117 | `miner_burn` < 0.99 |
| Ranked | 117 | passed every gate |
| **Positive margin** | **60** | income beats machine cost |
| New events this window | 2 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 22 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.3 | 101 | 202 | cpu-small | 8 | 22% |
| 2 | sn3 Teutonic | 70.5 | 863 | 863 = | rtx4090* | 5 | 50% |
| 3 | sn35 TTedu | 69.5 | 385 | 1,544 | cpu-small | 11 | 36% |
| 4 | sn116 Carbon | 69.1 | 572 | 4,356 | rtx4090* | 7 | 64% |
| 5 | sn1 Apex | 68 | 412 | 438 | rtx4090* | 4 | 52% |
| 6 | sn120 Affine | 67.9 | 157 | 157 = | cpu-small | 10 | 10% |
| 7 | sn39 Kokoah | 67.4 | 344 | 936 | rtx4090* | 12 | 20% |
| 8 | sn53 engy | 67 | 305 | 2,936 | rtx4090 | 9 | 57% |
| 9 | sn137 Prexon AI | 66.9 | 297 | 428 | rtx4090* | 4 | 70% |
| 10 | sn67 Harnyx | 65.9 | 3.66 | 269 | cpu-small | 111 | 21% |
| 11 | sn131 Unidroid | 65.5 | 209 | 751 | rtx4090* | 4 | 70% |
| 12 | sn107 Minos | 63.3 | 91.35 | 7,790 | cpu-small | 20 | 80% |
| 13 | sn2 DaniLabs | 62 | 68.15 | 89.13 | rtx4090* | 4 | 83% |
| 14 | sn56 Gradients | 60.9 | 332 | 2,453 | a100-80 | 8 | 40% |
| 15 | sn82 Noah | 59.8 | 58.87 | 169 | rtx4090* | 80 | 4% |
| 16 | sn127 Zils | 58.6 | 23.79 | 35.68 | rtx4090 | 7 | 81% |
| 17 | sn15 ORO | 58.6 | 1.20 | 3.29 | cpu-small | 45 | 98% |
| 18 | sn114 bitts.io | 57.4 | 253 | 381 | cpu-small | 9 | 35% |
| 19 | sn11 TrajectoryRL | 56.1 | 413 | 834 | rtx4090* | 11 | 20% |
| 20 | sn92 REAX | 55.1 | 13.59 | 358 | rtx4090 | 168 | 6% |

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
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 24 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 104 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-18T00:53 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-18T00:53 | sn94 | SCORING_COMMIT | sn94 commit touches scoring: fix(security): harden stdlib Draft 2020-1 |
| 2026-12-17T21:10 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Merge pull request #12 from DaniLabsAI/fix |
| 2026-12-17T21:10 | sn33 | BURN_DROP | sn33 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-17T21:10 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Raise the miner's catalog bounds to 4,096 |
| 2026-12-17T21:10 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Register 20 bounded workflow repair batch |
| 2026-12-17T21:10 | sn76 | BURN_DROP | sn76 burn fell 0.992 -> 0.640 - miners can earn again |
| 2026-12-17T21:10 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Keep forecast polling independent of scor |
| 2026-12-17T21:10 | sn82 | README_TASK_DIFF | sn82 README task/scoring sections changed |
| 2026-12-17T21:10 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: cleanup: remove legacy pre-v2 eval, benc |
| 2026-12-17T21:10 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: feat(validator): keep a failed job's log |
| 2026-12-17T21:10 | sn137 | README_TASK_DIFF | sn137 README task/scoring sections changed |
| 2026-12-17T16:50 | sn25 | RELEASE | sn25 released v2026.12.17-1127213230 |
| 2026-12-17T16:50 | sn28 | RELEASE | sn28 released v0.6.15-dev |
| 2026-12-17T16:50 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Add AMD SEV-SNP verification of KubeTEE A |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

