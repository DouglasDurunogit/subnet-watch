# Subnet watch — dashboard

_snapshot 2026-12-27T20:08:21Z · block 9816471 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 51 of 145

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 145 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **51** | income beats machine cost |
| New events this window | 8 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 92 | `████████████████████████████` |
| 0–0.2 | 3 | `█` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 7 | `██` |
| 0.8–0.99 | 5 | `██` |
| ≥0.99 dead | 29 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.9 | 119 | 188 | cpu-small | 8 | 18% |
| 2 | sn120 Affine | 74 | 2,404 | 6,305 | rtx4090* | 3 | 72% |
| 3 | sn35 TTedu | 72.9 | 671 | 671 = | cpu-small | 8 | 62% |
| 4 | sn116 Carbon | 70.5 | 863 | 3,246 | rtx4090* | 7 | 44% |
| 5 | sn91 cascade | 66 | 226 | 520 | rtx4090* | 5 | 43% |
| 6 | sn56 Gradients | 65.6 | 1,350 | 2,660 | a100-80 | 5 | 34% |
| 7 | sn137 Prexon AI | 64.6 | 151 | 219 | rtx4090* | 4 | 70% |
| 8 | sn67 Harnyx | 64.5 | 2.11 | 321 | cpu-small | 99 | 28% |
| 9 | sn107 Minos | 63.2 | 90.41 | 7,734 | cpu-small | 20 | 80% |
| 10 | sn2 DaniLabs | 62.7 | 83.68 | 87.27 | rtx4090* | 5 | 80% |
| 11 | sn53 engy | 59.1 | 993 | 3,035 | rtx4090 | 6 | 50% |
| 12 | sn3 Teutonic | 58.9 | 26.48 | 3,219 | rtx4090* | 19 | 70% |
| 13 | sn127 Zils | 58.8 | 25.71 | 44.80 | rtx4090 | 7 | 80% |
| 14 | sn39 Kokoah | 56.7 | 489 | 1,472 | rtx4090* | 10 | 32% |
| 15 | sn23 Trishool | 54.9 | 1,561 | 1,561 = | cpu-small | 1 | 100% |
| 16 | sn141 TensorArx | 54.5 | 6,436 | 7,853 | rtx4090* | 2 | 61% |
| 17 | sn1 Apex | 54.2 | 234 | 526 | rtx4090* | 4 | 62% |
| 18 | sn11 TrajectoryRL | 53.6 | 193 | 505 | rtx4090* | 26 | 10% |
| 19 | sn135 Layer 1 | 53 | 3,452 | 3,452 = | rtx4090* | 2 | 78% |
| 20 | sn82 Noah | 52.7 | 53.57 | 173 | rtx4090* | 80 | 4% |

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
| wide (<30%) | 22 |
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 23 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 110 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-27T20:08 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3 Run 6: restore full validator.py with  |
| 2026-12-27T20:08 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify every Arena participant at the cha |
| 2026-12-27T20:08 | sn76 | RELEASE | sn76 released ormas-subnet v0.0.8 |
| 2026-12-27T20:08 | sn76 | SCORING_COMMIT | sn76 commit touches scoring: release: v0.0.8 — sync 2026-12-27.1 (sha2 |
| 2026-12-27T20:08 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: feat(market): the cheapest miners that fi |
| 2026-12-27T20:08 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Show projected training rewards per day  |
| 2026-12-27T20:08 | sn120 | README_TASK_DIFF | sn120 README task/scoring sections changed |
| 2026-12-27T20:08 | sn145 | NEW_SUBNET | NEW SUBNET sn145 "glagolitic_djerv" first seen |
| 2026-12-27T15:43 | sn42 | RELEASE | sn42 released v0.6.69 |
| 2026-12-27T15:43 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.69: the validator's own spot  |
| 2026-12-27T15:43 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Require blinded Chat controls before grad |
| 2026-12-27T15:43 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: ops(entry-key): pin the validator's entry |
| 2026-12-27T08:43 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3: scorer slots only take unscored heads |
| 2026-12-27T08:43 | sn25 | RELEASE | sn25 released v2026.12.26-1135523790 |
| 2026-12-27T08:43 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2368 from leadpoet/co |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

