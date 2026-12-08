# Subnet watch — dashboard

_snapshot 2026-12-08T16:59:51Z · block 9678748 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 61 of 135

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 135 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **61** | income beats machine cost |
| New events this window | 16 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 85 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 19 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 114 | 163 | cpu-small | 8 | 19% |
| 2 | sn129 Microtensor | 76.7 | 68.07 | 120 | cpu-small | 8 | 30% |
| 3 | sn35 TTedu | 73.3 | 762 | 762 = | cpu-small | 5 | 36% |
| 4 | sn3 Teutonic | 72 | 1,351 | 1,351 = | rtx4090* | 4 | 40% |
| 5 | sn97 Ingot | 71.5 | 1,153 | 1,153 = | rtx4090* | 3 | 33% |
| 6 | sn1 Apex | 67.6 | 359 | 445 | rtx4090* | 4 | 54% |
| 7 | sn14 Cacheon | 67.2 | 324 | 2,669 | rtx4090* | 5 | 72% |
| 8 | sn39 Kokoah | 64 | 122 | 1,015 | rtx4090* | 13 | 28% |
| 9 | sn49 Nepher Robotics | 63 | 90.85 | 339 | rtx4090* | 4 | 69% |
| 10 | sn67 Harnyx | 63 | 1.17 | 318 | cpu-small | 143 | 34% |
| 11 | sn116 Carbon | 62.4 | 2,665 | 2,665 = | rtx4090* | 5 | 25% |
| 12 | sn107 Minos | 62 | 68.42 | 5,873 | cpu-small | 20 | 80% |
| 13 | sn56 Gradients | 61.8 | 433 | 2,181 | a100-80 | 8 | 37% |
| 14 | sn15 ORO | 61.7 | 2.00 | 5,863 | cpu-small | 54 | 97% |
| 15 | sn7 Tensorader | 60.7 | 47.31 | 197 | rtx4090* | 21 | 15% |
| 16 | sn53 engy | 59 | 966 | 5,514 | rtx4090 | 8 | 39% |
| 17 | sn28 SayGM | 57.9 | 21.56 | 882 | rtx4090* | 129 | 22% |
| 18 | sn127 Zils | 57.2 | 15.15 | 30.75 | rtx4090 | 7 | 84% |
| 19 | sn4 Targon | 56.8 | 16,977 | 16,977 = | rtx4090* | 2 | 75% |
| 20 | sn120 Affine | 56.7 | 16,070 | 16,070 = | rtx4090* | 1 | 100% |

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
| wide (<30%) | 30 |
| concentrated (30–60%) | 30 |
| dominated (60–90%) | 22 |
| captured (>90%) | 32 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 101 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-08T17:00 | sn17 | SCORING_COMMIT | sn17 commit touches scoring: Use retained R2 archives for validator so |
| 2026-12-08T17:00 | sn25 | RELEASE | sn25 released v2026.12.8-1119217940 |
| 2026-12-08T17:00 | sn28 | RELEASE | sn28 released v0.6.6 |
| 2026-12-08T17:00 | sn42 | RELEASE | sn42 released v0.6.43 |
| 2026-12-08T17:00 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.43: the reference miner takes |
| 2026-12-08T17:00 | sn51 | RELEASE | sn51 released executor-v1.214 |
| 2026-12-08T17:00 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: Validator: no Sysbox upgrade on a host th |
| 2026-12-08T17:00 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-08T17:00 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Measure the reviewed two-payer collection |
| 2026-12-08T17:00 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(base): a prompt every miner hands bac |
| 2026-12-08T17:00 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: fix(validator): pyproject version matches |
| 2026-12-08T17:00 | sn90 | README_TASK_DIFF | sn90 README task/scoring sections changed |
| 2026-12-08T17:00 | sn91 | BURN_DROP | sn91 burn fell 1.000 -> 0.525 - miners can earn again |
| 2026-12-08T17:00 | sn97 | SCORING_COMMIT | sn97 commit touches scoring: fix(validation): every tensor keeps genes |
| 2026-12-08T17:00 | sn117 | RELEASE | sn117 released everycli v1.3.8 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

