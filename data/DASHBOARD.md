# Subnet watch — dashboard

_snapshot 2026-12-05T01:44:26Z · block 9652573 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 58 of 133

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 133 | everything on chain |
| Pays miners at all | 112 | `miner_burn` < 0.99 |
| Ranked | 112 | passed every gate |
| **Positive margin** | **58** | income beats machine cost |
| New events this window | 8 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 79 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 21 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 81.5 | 228 | 654 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 79.2 | 127 | 159 | cpu-small | 7 | 19% |
| 3 | sn35 TTedu | 76.6 | 2,045 | 2,415 | cpu-small | 3 | 64% |
| 4 | sn107 Minos | 75.7 | 62.83 | 5,398 | cpu-small | 20 | 80% |
| 5 | sn116 Carbon | 74.7 | 3,029 | 3,029 = | rtx4090* | 3 | 50% |
| 6 | sn3 Teutonic | 71.7 | 1,248 | 2,505 | rtx4090* | 4 | 40% |
| 7 | sn1 Apex | 67.7 | 377 | 417 | rtx4090* | 4 | 53% |
| 8 | sn11 TrajectoryRL | 67.6 | 359 | 1,454 | rtx4090* | 7 | 37% |
| 9 | sn102 ConnitoAI | 66.9 | 294 | 294 = | rtx4090* | 4 | 25% |
| 10 | sn111 Claims | 64.5 | 145 | 528 | rtx4090* | 4 | 43% |
| 11 | sn39 Kokoah | 63.9 | 120 | 743 | rtx4090* | 15 | 29% |
| 12 | sn67 Harnyx | 63.5 | 1.42 | 169 | cpu-small | 109 | 19% |
| 13 | sn15 ORO | 63.2 | 2.53 | 5,292 | cpu-small | 76 | 95% |
| 14 | sn56 Gradients | 61.2 | 361 | 1,244 | a100-80 | 8 | 37% |
| 15 | sn121 sundae_bar | 60.8 | 637 | 637 = | cpu-small | 2 | 50% |
| 16 | sn61 RedTeam | 59.6 | 34.13 | 350 | rtx4090* | 28 | 21% |
| 17 | sn53 engy | 58 | 718 | 2,845 | rtx4090 | 8 | 39% |
| 18 | sn127 Zils | 56.6 | 12.81 | 26.84 | rtx4090 | 7 | 84% |
| 19 | sn120 Affine | 56.5 | 14,950 | 14,950 = | rtx4090* | 1 | 100% |
| 20 | sn28 SayGM | 56.3 | 13.73 | 659 | rtx4090* | 129 | 27% |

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
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 25 |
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
| 2026-12-05T01:44 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge harden/update-sigs-1204: the miner' |
| 2026-12-05T01:44 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Show verified managed SAE feedback in sta |
| 2026-12-05T01:44 | sn70 | RELEASE | sn70 released build-v2026.12.04: Merge pull request #238 from fugal-ai |
| 2026-12-05T01:44 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Promote the verified vault boot pin |
| 2026-12-05T01:44 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Refresh signed runtime approvals and veri |
| 2026-12-05T01:44 | sn127 | RELEASE | sn127 released Release c481780 |
| 2026-12-05T01:44 | sn129 | SCORING_COMMIT | sn129 commit touches scoring: Validators refuse submissions that break |
| 2026-12-05T01:44 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Show miner UID and software status on th |
| 2026-12-04T18:59 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Keep Horizon scoring during MiMo checkpoin |
| 2026-12-04T18:59 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Support Finney runtime 498 and verify min |
| 2026-12-04T18:59 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-04T18:59 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Image eval: unguided L2 at sigma 0.70-0.9 |
| 2026-12-04T18:59 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Gate finite evaluation draws on measured  |
| 2026-12-04T18:59 | sn102 | RELEASE | sn102 released v0.7.5 |
| 2026-12-04T18:59 | sn131 | README_TASK_DIFF | sn131 README task/scoring sections changed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

