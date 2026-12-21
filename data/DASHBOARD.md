# Subnet watch — dashboard

_snapshot 2026-12-21T01:35:46Z · block 9767708 · run_status **ok**_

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
| New events this window | 4 | see ALARMS.md |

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
| 1 | sn42 CADmind | 79.9 | 154 | 261 | cpu-small | 6 | 28% |
| 2 | sn133 signet | 75.3 | 1,371 | 1,371 = | cpu-small | 1 | 100% |
| 3 | sn97 Ingot | 72.2 | 1,410 | 1,410 = | rtx4090* | 3 | 33% |
| 4 | sn116 Carbon | 70.7 | 921 | 1,817 | rtx4090* | 7 | 27% |
| 5 | sn53 engy | 67.2 | 321 | 3,092 | rtx4090 | 9 | 57% |
| 6 | sn137 Prexon AI | 66.4 | 258 | 372 | rtx4090* | 4 | 70% |
| 7 | sn3 Teutonic | 66.3 | 247 | 1,166 | rtx4090* | 5 | 46% |
| 8 | sn39 Kokoah | 64.9 | 161 | 825 | rtx4090* | 15 | 19% |
| 9 | sn67 Harnyx | 63.8 | 1.72 | 161 | cpu-small | 161 | 14% |
| 10 | sn107 Minos | 63.6 | 98.93 | 8,453 | cpu-small | 20 | 80% |
| 11 | sn2 DaniLabs | 63.5 | 107 | 120 | rtx4090* | 4 | 80% |
| 12 | sn108 ChipForge | 62.1 | 70.67 | 290 | rtx4090* | 4 | 51% |
| 13 | sn56 Gradients | 61.1 | 345 | 2,434 | a100-80 | 8 | 38% |
| 14 | sn35 TTedu | 61 | 683 | 910 | cpu-small | 10 | 22% |
| 15 | sn117 everyframe.studi | 60.2 | 40.33 | 181 | rtx4090* | 25 | 24% |
| 16 | sn82 Noah | 59.3 | 61.25 | 177 | rtx4090* | 79 | 4% |
| 17 | sn114 bitts.io | 58.4 | 328 | 507 | cpu-small | 9 | 34% |
| 18 | sn1 Apex | 56.1 | 404 | 458 | rtx4090* | 4 | 55% |
| 19 | sn135 Layer 1 | 55.1 | 8,115 | 13,098 | rtx4090* | 2 | 81% |
| 20 | sn23 Trishool | 54.7 | 1,483 | 1,483 = | cpu-small | 1 | 100% |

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
| wide (<30%) | 27 |
| concentrated (30–60%) | 30 |
| dominated (60–90%) | 23 |
| captured (>90%) | 36 |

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
| 2026-12-21T01:36 | sn8 | SCORING_COMMIT | sn8 commit touches scoring: Read miners' burns on the collateral node  |
| 2026-12-21T01:36 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8464: validator keeps saved check mea |
| 2026-12-21T01:36 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Boss round: release the next task 10 min  |
| 2026-12-21T01:36 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Open verified DeepSeek traffic and start |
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

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

