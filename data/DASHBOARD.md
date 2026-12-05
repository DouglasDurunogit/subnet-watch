# Subnet watch — dashboard

_snapshot 2026-12-05T18:45:13Z · block 9657677 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 53 of 133

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 133 | everything on chain |
| Pays miners at all | 113 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **53** | income beats machine cost |
| New events this window | 8 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 81 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 7 | `██` |
| 0.4–0.6 | 7 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 20 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 80.6 | 184 | 409 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 79.1 | 125 | 150 | cpu-small | 7 | 18% |
| 3 | sn107 Minos | 75.7 | 63.27 | 5,437 | cpu-small | 20 | 80% |
| 4 | sn35 TTedu | 75.5 | 1,467 | 1,467 = | cpu-small | 4 | 65% |
| 5 | sn3 Teutonic | 71.7 | 1,258 | 2,525 | rtx4090* | 4 | 40% |
| 6 | sn14 Cacheon | 69.7 | 680 | 956 | rtx4090* | 5 | 28% |
| 7 | sn1 Apex | 68 | 414 | 417 | rtx4090* | 4 | 51% |
| 8 | sn11 TrajectoryRL | 67.4 | 344 | 1,395 | rtx4090* | 7 | 37% |
| 9 | sn102 ConnitoAI | 66.9 | 291 | 291 = | rtx4090* | 4 | 25% |
| 10 | sn111 Claims | 64.6 | 146 | 532 | rtx4090* | 4 | 43% |
| 11 | sn39 Kokoah | 64.5 | 144 | 665 | rtx4090* | 12 | 36% |
| 12 | sn15 ORO | 63.2 | 2.58 | 5.88 | cpu-small | 75 | 95% |
| 13 | sn67 Harnyx | 62.8 | 1.03 | 256 | cpu-small | 129 | 29% |
| 14 | sn56 Gradients | 61.5 | 397 | 2,010 | a100-80 | 8 | 37% |
| 15 | sn53 engy | 58.1 | 730 | 2,890 | rtx4090 | 8 | 39% |
| 16 | sn28 SayGM | 56.8 | 15.90 | 493 | rtx4090* | 128 | 32% |
| 17 | sn120 Affine | 56.6 | 15,195 | 15,195 = | rtx4090* | 1 | 100% |
| 18 | sn127 Zils | 56.6 | 12.73 | 26.71 | rtx4090 | 7 | 84% |
| 19 | sn116 Carbon | 52.7 | 3,021 | 3,021 = | rtx4090* | 2 | 50% |
| 20 | sn124 Swarm | 51.1 | 96.94 | 505 | rtx4090* | 13 | 30% |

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
| concentrated (30–60%) | 31 |
| dominated (60–90%) | 23 |
| captured (>90%) | 29 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 99 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-05T18:45 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: 10% max DD miners will be eliminated from  |
| 2026-12-05T18:45 | sn7 | README_TASK_DIFF | sn7 README task/scoring sections changed |
| 2026-12-05T18:45 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge docs/verify-draw-removed-1203: VALI |
| 2026-12-05T18:45 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Add a miner-side Qwen eligibility preflig |
| 2026-12-05T18:45 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-05T18:45 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1687 from leadpoet/fi |
| 2026-12-05T18:45 | sn76 | BURN_DROP | sn76 burn fell 1.000 -> 0.433 - miners can earn again |
| 2026-12-05T18:45 | sn111 | SCORING_COMMIT | sn111 commit touches scoring: Drain active evaluations before Python e |
| 2026-12-05T09:51 | sn8 | SCORING_COMMIT | sn8 commit touches scoring: override validation for loaded orders |
| 2026-12-05T09:51 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge docs/validator-ledger-caps-1205: th |
| 2026-12-05T09:51 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7649 - Validator: pay rule for a FLEX |
| 2026-12-05T09:51 | sn70 | RELEASE | sn70 released validator-v0.13.0 |
| 2026-12-05T09:51 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Keep frozen evaluation offers out of trai |
| 2026-12-05T09:51 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Observe open-ZDR GPU challenges without  |
| 2026-12-05T01:44 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge harden/update-sigs-1204: the miner' |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

