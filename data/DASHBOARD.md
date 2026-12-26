# Subnet watch — dashboard

_snapshot 2026-12-26T18:47:35Z · block 9808867 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 53 of 144

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 144 | everything on chain |
| Pays miners at all | 117 | `miner_burn` < 0.99 |
| Ranked | 117 | passed every gate |
| **Positive margin** | **53** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 89 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 27 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 79 | 122 | 168 | cpu-small | 8 | 17% |
| 2 | sn35 TTedu | 72.3 | 577 | 577 = | cpu-small | 9 | 41% |
| 3 | sn116 Carbon | 70.7 | 918 | 1,721 | rtx4090* | 8 | 26% |
| 4 | sn120 Affine | 69.4 | 626 | 2,441 | rtx4090* | 10 | 29% |
| 5 | sn67 Harnyx | 66.7 | 4.47 | 271 | cpu-small | 118 | 25% |
| 6 | sn91 cascade | 66.4 | 251 | 481 | rtx4090* | 5 | 40% |
| 7 | sn137 Prexon AI | 66.1 | 236 | 341 | rtx4090* | 4 | 70% |
| 8 | sn56 Gradients | 65.5 | 1,313 | 2,589 | a100-80 | 5 | 34% |
| 9 | sn107 Minos | 63.2 | 93.82 | 8,023 | cpu-small | 20 | 80% |
| 10 | sn53 engy | 61.1 | 1,815 | 8,367 | rtx4090 | 6 | 50% |
| 11 | sn127 Zils | 58.7 | 24.94 | 43.60 | rtx4090 | 7 | 80% |
| 12 | sn28 SayGM | 56.9 | 16.78 | 546 | rtx4090* | 141 | 7% |
| 13 | sn39 Kokoah | 55.9 | 387 | 1,029 | rtx4090* | 10 | 22% |
| 14 | sn23 Trishool | 55.1 | 1,670 | 1,670 = | cpu-small | 1 | 100% |
| 15 | sn1 Apex | 54.9 | 282 | 513 | rtx4090* | 4 | 60% |
| 16 | sn102 ConnitoAI | 54.8 | 275 | 275 = | rtx4090* | 4 | 25% |
| 17 | sn141 TensorArx | 54.5 | 6,319 | 9,354 | rtx4090* | 2 | 74% |
| 18 | sn3 Teutonic | 53.9 | 4,863 | 4,863 = | rtx4090* | 1 | 100% |
| 19 | sn11 TrajectoryRL | 53.4 | 184 | 483 | rtx4090* | 26 | 10% |
| 20 | sn135 Layer 1 | 53.1 | 3,536 | 3,536 = | rtx4090* | 2 | 77% |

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
| wide (<30%) | 25 |
| concentrated (30–60%) | 25 |
| dominated (60–90%) | 24 |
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
| 2026-12-26T18:48 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Add head reset (type=reset), reset_block f |
| 2026-12-26T18:48 | sn76 | SCORING_COMMIT | sn76 commit touches scoring: docs: align CONTRACT.md and FAQ.md reward |
| 2026-12-26T18:48 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Validator guide: add sentinel-chat-v9 to  |
| 2026-12-26T18:48 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: feat(market): a miner holds what it deliv |
| 2026-12-26T18:48 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dashboard: Updates page names the two ne |
| 2026-12-26T18:48 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-26T13:49 | sn22 | SCORING_COMMIT | sn22 commit touches scoring: sandbox: pin a vetted S3 image by digest; |
| 2026-12-26T13:49 | sn25 | RELEASE | sn25 released v2026.12.25-1134702700 |
| 2026-12-26T13:49 | sn42 | RELEASE | sn42 released v0.6.68 |
| 2026-12-26T13:49 | sn71 | BURN_DROP | sn71 burn fell 1.000 -> 0.937 - miners can earn again |
| 2026-12-26T13:49 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: 908 | Verify 312 signed originals before  |
| 2026-12-26T13:49 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: laneb: refuse entries derived from anothe |
| 2026-12-26T06:46 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify 120 pilot receipts and bind the fi |
| 2026-12-26T06:46 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Validator guide: add the random probe set |
| 2026-12-26T06:46 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #841 from reliquadotai |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

