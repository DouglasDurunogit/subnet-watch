# Subnet watch — dashboard

_snapshot 2026-12-17T21:09:45Z · block 9744778 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 62 of 139

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 139 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **62** | income beats machine cost |
| New events this window | 10 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 89 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 21 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.3 | 103 | 206 | cpu-small | 8 | 22% |
| 2 | sn35 TTedu | 72.2 | 754 | 1,217 | cpu-small | 10 | 28% |
| 3 | sn3 Teutonic | 70.6 | 879 | 3,542 | rtx4090* | 5 | 50% |
| 4 | sn116 Carbon | 68.6 | 494 | 4,422 | rtx4090* | 7 | 64% |
| 5 | sn1 Apex | 68.1 | 426 | 452 | rtx4090* | 4 | 52% |
| 6 | sn120 Affine | 68 | 160 | 160 = | cpu-small | 10 | 10% |
| 7 | sn39 Kokoah | 67.5 | 349 | 949 | rtx4090* | 12 | 20% |
| 8 | sn53 engy | 67 | 309 | 2,972 | rtx4090 | 9 | 57% |
| 9 | sn137 Prexon AI | 67 | 304 | 438 | rtx4090* | 4 | 70% |
| 10 | sn131 Unidroid | 65.6 | 211 | 758 | rtx4090* | 4 | 70% |
| 11 | sn67 Harnyx | 65.4 | 2.98 | 242 | cpu-small | 121 | 19% |
| 12 | sn107 Minos | 63.4 | 93.67 | 8,008 | cpu-small | 20 | 80% |
| 13 | sn56 Gradients | 61 | 338 | 2,495 | a100-80 | 8 | 40% |
| 14 | sn2 DaniLabs | 60.4 | 41.71 | 202 | rtx4090* | 4 | 80% |
| 15 | sn82 Noah | 59.6 | 60.27 | 173 | rtx4090* | 80 | 4% |
| 16 | sn15 ORO | 58.6 | 1.23 | 3.35 | cpu-small | 45 | 98% |
| 17 | sn127 Zils | 58 | 19.69 | 36.42 | rtx4090 | 8 | 78% |
| 18 | sn114 bitts.io | 57.5 | 259 | 389 | cpu-small | 9 | 35% |
| 19 | sn117 everyframe.studi | 55.6 | 9.86 | 52.47 | rtx4090* | 26 | 67% |
| 20 | sn23 Trishool | 54.9 | 1,596 | 1,596 = | cpu-small | 1 | 100% |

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
| concentrated (30–60%) | 26 |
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
| 2026-12-17T16:50 | sn28 | README_TASK_DIFF | sn28 README task/scoring sections changed |
| 2026-12-17T16:50 | sn42 | RELEASE | sn42 released v0.6.61 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

