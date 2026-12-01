# Subnet watch — dashboard

_snapshot 2026-12-01T22:31:04Z · block 9630016 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 54 of 131

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 131 | everything on chain |
| Pays miners at all | 108 | `miner_burn` < 0.99 |
| Ranked | 108 | passed every gate |
| **Positive margin** | **54** | income beats machine cost |
| New events this window | 23 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 77 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 7 | `███` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 23 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 81.2 | 215 | 262 | cpu-small | 6 | 23% |
| 2 | sn107 Minos | 76.9 | 84.48 | 7,236 | cpu-small | 20 | 80% |
| 3 | sn116 Carbon | 74.8 | 3,132 | 3,132 = | rtx4090* | 3 | 48% |
| 4 | sn121 sundae_bar | 73.7 | 859 | 859 = | cpu-small | 2 | 50% |
| 5 | sn14 Cacheon | 72.6 | 1,628 | 2,718 | rtx4090* | 3 | 60% |
| 6 | sn1 Apex | 69 | 551 | 559 | rtx4090* | 5 | 42% |
| 7 | sn53 engy | 67.1 | 309 | 3,164 | rtx4090 | 8 | 49% |
| 8 | sn102 ConnitoAI | 66.6 | 268 | 268 = | rtx4090* | 6 | 25% |
| 9 | sn61 RedTeam | 66.6 | 266 | 950 | rtx4090* | 7 | 40% |
| 10 | sn111 Claims | 65.6 | 197 | 710 | rtx4090* | 4 | 43% |
| 11 | sn39 Kokoah | 65.2 | 178 | 622 | rtx4090* | 11 | 28% |
| 12 | sn124 Swarm | 64.8 | 164 | 775 | rtx4090* | 10 | 33% |
| 13 | sn15 ORO | 64.4 | 3.84 | 7,713 | cpu-small | 76 | 95% |
| 14 | sn67 Harnyx | 63.3 | 1.35 | 396 | cpu-small | 89 | 33% |
| 15 | sn56 Gradients | 61.3 | 365 | 2,366 | a100-80 | 9 | 33% |
| 16 | sn3 Teutonic | 60.7 | 1,642 | 3,293 | rtx4090* | 4 | 40% |
| 17 | sn28 SayGM | 60.5 | 45.51 | 1,008 | rtx4090* | 129 | 18% |
| 18 | sn7 Tensorader | 59.8 | 38.74 | 357 | rtx4090* | 28 | 16% |
| 19 | sn97 Ingot | 59.4 | 1,080 | 1,080 = | rtx4090* | 4 | 25% |
| 20 | sn66 conjectures | 59.1 | 27.63 | 928 | rtx4090* | 4 | 92% |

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
| concentrated (30–60%) | 30 |
| dominated (60–90%) | 16 |
| captured (>90%) | 33 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 99 |
| README keywords (GUESS) | 12 |
| min_compute.yml (curated) | 12 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-01T22:31 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: miners can get order/position id list from |
| 2026-12-01T22:31 | sn7 | README_TASK_DIFF | sn7 README task/scoring sections changed |
| 2026-12-01T22:31 | sn8 | SCORING_COMMIT | sn8 commit touches scoring: Bugfix: standard miners who register mid w |
| 2026-12-01T22:31 | sn12 | RELEASE | sn12 released validator-runner-staging-2026-12-01-46658935931-154-1: f |
| 2026-12-01T22:31 | sn28 | RELEASE | sn28 released v0.6.4 |
| 2026-12-01T22:31 | sn35 | RELEASE | sn35 released TTedu 0.7.2 |
| 2026-12-01T22:31 | sn35 | SCORING_COMMIT | sn35 commit touches scoring: A validator tries again, then keeps its l |
| 2026-12-01T22:31 | sn35 | README_TASK_DIFF | sn35 README task/scoring sections changed |
| 2026-12-01T22:31 | sn42 | RELEASE | sn42 released v0.6.32 |
| 2026-12-01T22:31 | sn49 | SCORING_COMMIT | sn49 commit touches scoring: Add section on paying submission fees in  |
| 2026-12-01T22:31 | sn51 | RELEASE | sn51 released executor-v1.206 |
| 2026-12-01T22:31 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-2834 - [P1] validator: GPU identity f |
| 2026-12-01T22:31 | sn70 | MECHANISM_ADDED | sn70 now runs 2 incentive mechanisms (was 1) |
| 2026-12-01T22:31 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: feat(customer-env): a task guarding egres |
| 2026-12-01T22:31 | sn91 | BURN_DROP | sn91 burn fell 1.000 -> 0.500 - miners can earn again |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

