# Subnet watch — dashboard

_snapshot 2026-12-15T12:14:39Z · block 9727712 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 61 of 138

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 138 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **61** | income beats machine cost |
| New events this window | 14 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 88 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 22 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 77.9 | 91.91 | 198 | cpu-small | 8 | 24% |
| 2 | sn120 Affine | 72.7 | 1,640 | 1,640 = | rtx4090* | 10 | 10% |
| 3 | sn35 TTedu | 72 | 721 | 2,548 | cpu-small | 12 | 20% |
| 4 | sn97 Ingot | 71.3 | 1,091 | 1,091 = | rtx4090* | 3 | 33% |
| 5 | sn3 Teutonic | 70.2 | 799 | 3,220 | rtx4090* | 5 | 50% |
| 6 | sn53 engy | 69.5 | 642 | 4,017 | rtx4090 | 12 | 29% |
| 7 | sn116 Carbon | 69.4 | 622 | 4,997 | rtx4090* | 6 | 66% |
| 8 | sn1 Apex | 68 | 403 | 423 | rtx4090* | 4 | 53% |
| 9 | sn39 Kokoah | 66.8 | 283 | 834 | rtx4090* | 10 | 20% |
| 10 | sn111 Claims | 64.5 | 144 | 525 | rtx4090* | 4 | 43% |
| 11 | sn67 Harnyx | 64.2 | 1.98 | 209 | cpu-small | 117 | 19% |
| 12 | sn107 Minos | 62.8 | 80.32 | 6,884 | cpu-small | 20 | 80% |
| 13 | sn56 Gradients | 61.3 | 370 | 2,265 | a100-80 | 8 | 40% |
| 14 | sn15 ORO | 59.4 | 1.27 | 3.36 | cpu-small | 49 | 98% |
| 15 | sn127 Zils | 58.8 | 25.51 | 33.94 | rtx4090 | 7 | 79% |
| 16 | sn82 Noah | 58 | 35.12 | 214 | rtx4090* | 80 | 5% |
| 17 | sn14 Cacheon | 56.5 | 462 | 2,646 | rtx4090* | 5 | 74% |
| 18 | sn117 everyframe.studi | 55.7 | 10.24 | 69.89 | rtx4090* | 28 | 56% |
| 19 | sn132 kitani | 55.6 | 66.57 | 273 | a100-80 | 33 | 9% |
| 20 | sn23 Trishool | 55 | 1,641 | 1,641 = | cpu-small | 1 | 100% |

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
| wide (<30%) | 33 |
| concentrated (30–60%) | 22 |
| dominated (60–90%) | 23 |
| captured (>90%) | 35 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 104 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-15T12:15 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Default evaluation history to All Current |
| 2026-12-15T12:15 | sn12 | RELEASE | sn12 released validator-staging-2026-12-14-49401172859-638-1: chore: b |
| 2026-12-15T12:15 | sn25 | RELEASE | sn25 released validator-v2026.12.15 |
| 2026-12-15T12:15 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge feat/root-window-onchain-1214: vali |
| 2026-12-15T12:15 | sn45 | SCORING_COMMIT | sn45 commit touches scoring: Foreign scoops: re-verify matches the con |
| 2026-12-15T12:15 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8341, price USD targets from miner al |
| 2026-12-15T12:15 | sn76 | README_TASK_DIFF | sn76 README task/scoring sections changed |
| 2026-12-15T12:15 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-15T12:15 | sn117 | RELEASE | sn117 released everycli v1.4.2 |
| 2026-12-15T12:15 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: docs: simplify miner contract guide |
| 2026-12-15T12:15 | sn131 | SCORING_COMMIT | sn131 commit touches scoring: Remove the reward-period dataset reserve |
| 2026-12-15T12:15 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Bound group load test launch skew and al |
| 2026-12-15T12:15 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: feat(evaluate): compare a head with the  |
| 2026-12-15T12:15 | sn137 | README_TASK_DIFF | sn137 README task/scoring sections changed |
| 2026-12-14T15:32 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Show scored documents during dynamic MINI  |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

