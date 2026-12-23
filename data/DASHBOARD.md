# Subnet watch — dashboard

_snapshot 2026-12-23T01:16:49Z · block 9782013 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 54 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **54** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 24 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 114 | 195 | cpu-small | 7 | 21% |
| 2 | sn121 sundae_bar | 72.9 | 682 | 682 = | cpu-small | 2 | 50% |
| 3 | sn97 Ingot | 71.9 | 1,327 | 1,418 | rtx4090* | 4 | 34% |
| 4 | sn116 Carbon | 69.7 | 676 | 1,496 | rtx4090* | 8 | 24% |
| 5 | sn53 engy | 67.2 | 325 | 7,789 | rtx4090 | 9 | 57% |
| 6 | sn137 Prexon AI | 66.5 | 264 | 381 | rtx4090* | 4 | 70% |
| 7 | sn67 Harnyx | 64.4 | 2.10 | 111 | cpu-small | 132 | 10% |
| 8 | sn91 cascade | 64.1 | 129 | 480 | rtx4090* | 5 | 40% |
| 9 | sn107 Minos | 63.3 | 91.17 | 7,797 | cpu-small | 20 | 80% |
| 10 | sn39 Kokoah | 62.3 | 73.98 | 840 | rtx4090* | 14 | 23% |
| 11 | sn3 Teutonic | 62 | 67.93 | 618 | rtx4090* | 17 | 18% |
| 12 | sn56 Gradients | 61.3 | 375 | 2,633 | a100-80 | 10 | 38% |
| 13 | sn2 DaniLabs | 60.1 | 37.99 | 52.61 | rtx4090* | 7 | 81% |
| 14 | sn35 TTedu | 58.5 | 321 | 321 = | cpu-small | 7 | 29% |
| 15 | sn111 Claims | 57.7 | 18.95 | 86.91 | rtx4090* | 4 | 89% |
| 16 | sn114 bitts.io | 56.7 | 212 | 4,420 | cpu-small | 10 | 54% |
| 17 | sn1 Apex | 56.3 | 430 | 449 | rtx4090* | 4 | 54% |
| 18 | sn82 Noah | 55.2 | 53.93 | 225 | rtx4090* | 79 | 5% |
| 19 | sn23 Trishool | 54.6 | 1,451 | 1,451 = | cpu-small | 1 | 100% |
| 20 | sn11 TrajectoryRL | 53 | 163 | 501 | rtx4090* | 20 | 12% |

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
| dominated (60–90%) | 20 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 107 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-23T01:17 | sn34 | SCORING_COMMIT | sn34 commit touches scoring: Resolve Sybil Chat and namespaced model I |
| 2026-12-23T01:17 | sn42 | RELEASE | sn42 released v0.6.65 |
| 2026-12-23T01:17 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: validator: the gate takes a spot check's  |
| 2026-12-23T01:17 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2171 from leadpoet/co |
| 2026-12-23T01:17 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Align miner documentation with continuou |
| 2026-12-23T01:17 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Keep sparse-traffic eligibility for one  |
| 2026-12-23T01:17 | sn142 | SCORING_COMMIT | sn142 commit touches scoring: fix(security): isolate miner venv, harde |
| 2026-12-22T20:49 | sn28 | RELEASE | sn28 released v0.6.21 |
| 2026-12-22T20:49 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Render Phala's managed init script into t |
| 2026-12-22T20:49 | sn41 | SCORING_COMMIT | sn41 commit touches scoring: Merge pull request #75 from corvxai/marke |
| 2026-12-22T20:49 | sn41 | README_TASK_DIFF | sn41 README task/scoring sections changed |
| 2026-12-22T20:49 | sn51 | RELEASE | sn51 released watchtower-v1.2.6 |
| 2026-12-22T20:49 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-6590 release builds check validator m |
| 2026-12-22T20:49 | sn76 | RELEASE | sn76 released External Nitro host kit 0.0.19.4 (b604c8740b00) |
| 2026-12-22T20:49 | sn76 | SCORING_COMMIT | sn76 commit touches scoring: Add Nitro idle autoscaler.py alongside 0. |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

