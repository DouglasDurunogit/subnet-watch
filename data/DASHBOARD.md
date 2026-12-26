# Subnet watch — dashboard

_snapshot 2026-12-26T06:45:47Z · block 9805258 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 55 of 144

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 144 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **55** | income beats machine cost |
| New events this window | 5 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 8 | `██` |
| ≥0.99 dead | 28 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 79.2 | 128 | 181 | cpu-small | 7 | 19% |
| 2 | sn35 TTedu | 71.9 | 504 | 504 = | cpu-small | 9 | 42% |
| 3 | sn120 Affine | 70.3 | 815 | 1,047 | rtx4090* | 10 | 13% |
| 4 | sn116 Carbon | 69.8 | 704 | 1,055 | rtx4090* | 9 | 18% |
| 5 | sn67 Harnyx | 66.7 | 4.53 | 274 | cpu-small | 118 | 25% |
| 6 | sn137 Prexon AI | 66 | 227 | 328 | rtx4090* | 4 | 70% |
| 7 | sn56 Gradients | 65.4 | 1,242 | 2,449 | a100-80 | 5 | 34% |
| 8 | sn91 cascade | 64.1 | 128 | 416 | rtx4090* | 5 | 40% |
| 9 | sn107 Minos | 63.2 | 89.45 | 7,653 | cpu-small | 20 | 80% |
| 10 | sn2 DaniLabs | 62.5 | 77.32 | 82.41 | rtx4090* | 5 | 80% |
| 11 | sn53 engy | 61 | 1,768 | 8,148 | rtx4090 | 6 | 50% |
| 12 | sn127 Zils | 57.2 | 15.32 | 31.00 | rtx4090 | 6 | 85% |
| 13 | sn39 Kokoah | 55.8 | 368 | 978 | rtx4090* | 10 | 22% |
| 14 | sn23 Trishool | 55.1 | 1,679 | 1,679 = | cpu-small | 1 | 100% |
| 15 | sn1 Apex | 55 | 291 | 461 | rtx4090* | 4 | 60% |
| 16 | sn102 ConnitoAI | 54.7 | 264 | 264 = | rtx4090* | 4 | 25% |
| 17 | sn141 TensorArx | 54.4 | 6,022 | 7,224 | rtx4090* | 2 | 60% |
| 18 | sn11 TrajectoryRL | 53.3 | 179 | 469 | rtx4090* | 26 | 10% |
| 19 | sn76 Ormas | 53.2 | 3.96 | 343 | rtx4090* | 11 | 69% |
| 20 | sn135 Layer 1 | 53 | 3,375 | 3,375 = | rtx4090* | 2 | 78% |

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
| wide (<30%) | 26 |
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 21 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 109 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-26T06:46 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify 120 pilot receipts and bind the fi |
| 2026-12-26T06:46 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Validator guide: add the random probe set |
| 2026-12-26T06:46 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #841 from reliquadotai |
| 2026-12-26T06:46 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: feat(lane B): publish crowned lane B king |
| 2026-12-26T06:46 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Limit incoming seat protection to vested |
| 2026-12-26T00:40 | sn25 | RELEASE | sn25 released v2026.12.25-1134364690 |
| 2026-12-26T00:40 | sn51 | RELEASE | sn51 released executor-v1.234 |
| 2026-12-26T00:40 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: NO-TICKET - [P4] Miner README: update ste |
| 2026-12-26T00:40 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #837 from reliquadotai |
| 2026-12-25T20:45 | sn51 | RELEASE | sn51 released executor-v1.232 |
| 2026-12-25T20:45 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Activate vault build 189bade7 and pin its |
| 2026-12-25T20:45 | sn76 | README_TASK_DIFF | sn76 README task/scoring sections changed |
| 2026-12-25T20:45 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: docs(market): complete what the guide say |
| 2026-12-25T20:45 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Allow verified recovery after one transi |
| 2026-12-25T20:45 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: fix(validator): count a head's hour from |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

