# Subnet watch — dashboard

_snapshot 2026-12-21T07:56:48Z · block 9769613 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 57 of 141

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 141 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **57** | income beats machine cost |
| New events this window | 5 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 23 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 112 | 215 | cpu-small | 8 | 22% |
| 2 | sn133 signet | 75.4 | 1,422 | 1,422 = | cpu-small | 1 | 100% |
| 3 | sn97 Ingot | 72.3 | 1,452 | 1,452 = | rtx4090* | 3 | 33% |
| 4 | sn116 Carbon | 69.6 | 665 | 2,392 | rtx4090* | 7 | 36% |
| 5 | sn53 engy | 67.2 | 329 | 3,159 | rtx4090 | 9 | 57% |
| 6 | sn39 Kokoah | 66.8 | 285 | 866 | rtx4090* | 14 | 18% |
| 7 | sn137 Prexon AI | 66.4 | 259 | 373 | rtx4090* | 4 | 70% |
| 8 | sn107 Minos | 63.7 | 99.74 | 8,522 | cpu-small | 20 | 80% |
| 9 | sn67 Harnyx | 63.6 | 1.59 | 168 | cpu-small | 163 | 15% |
| 10 | sn2 DaniLabs | 63.4 | 104 | 107 | rtx4090* | 4 | 81% |
| 11 | sn108 ChipForge | 62.8 | 86.98 | 266 | rtx4090* | 4 | 52% |
| 12 | sn56 Gradients | 61.5 | 395 | 2,472 | a100-80 | 8 | 38% |
| 13 | sn3 Teutonic | 61.5 | 58.47 | 1,780 | rtx4090* | 9 | 54% |
| 14 | sn35 TTedu | 61 | 680 | 908 | cpu-small | 10 | 22% |
| 15 | sn114 bitts.io | 56.8 | 220 | 338 | cpu-small | 9 | 34% |
| 16 | sn1 Apex | 56 | 398 | 470 | rtx4090* | 4 | 55% |
| 17 | sn28 SayGM | 55.8 | 12.48 | 545 | rtx4090* | 132 | 25% |
| 18 | sn135 Layer 1 | 55.2 | 8,621 | 14,037 | rtx4090* | 2 | 81% |
| 19 | sn23 Trishool | 54.8 | 1,525 | 1,525 = | cpu-small | 1 | 100% |
| 20 | sn141 TensorArx | 54.4 | 6,210 | 9,317 | rtx4090* | 2 | 75% |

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
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 23 |
| captured (>90%) | 37 |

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
| 2026-12-21T07:57 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: Validator: log the task time left as each |
| 2026-12-21T07:57 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: Affine compression task to testi |
| 2026-12-21T07:57 | sn70 | RELEASE | sn70 released validator-v0.16.2 |
| 2026-12-21T07:57 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: v0.16.2: version bump (miner image + vali |
| 2026-12-21T07:57 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify installed Astra size references se |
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

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

