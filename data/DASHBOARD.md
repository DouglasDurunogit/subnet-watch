# Subnet watch — dashboard

_snapshot 2026-12-03T19:27:57Z · block 9643492 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 57 of 132

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 132 | everything on chain |
| Pays miners at all | 107 | `miner_burn` < 0.99 |
| Ranked | 107 | passed every gate |
| **Positive margin** | **57** | income beats machine cost |
| New events this window | 27 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 77 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 25 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 80.1 | 161 | 218 | cpu-small | 7 | 21% |
| 2 | sn35 TTedu | 79.3 | 4,552 | 4,552 = | cpu-small | 2 | 72% |
| 3 | sn107 Minos | 76.5 | 78.12 | 6,692 | cpu-small | 20 | 80% |
| 4 | sn116 Carbon | 75.4 | 3,668 | 3,668 = | rtx4090* | 3 | 50% |
| 5 | sn14 Cacheon | 73.3 | 1,955 | 2,144 | rtx4090* | 3 | 50% |
| 6 | sn11 TrajectoryRL | 70.6 | 877 | 1,376 | rtx4090* | 5 | 37% |
| 7 | sn1 Apex | 68.5 | 479 | 538 | rtx4090* | 4 | 52% |
| 8 | sn124 Swarm | 66 | 231 | 1,000 | rtx4090* | 11 | 27% |
| 9 | sn15 ORO | 65.6 | 4.64 | 6,970 | cpu-small | 86 | 94% |
| 10 | sn39 Kokoah | 65.4 | 190 | 992 | rtx4090* | 14 | 25% |
| 11 | sn111 Claims | 65.3 | 183 | 660 | rtx4090* | 4 | 43% |
| 12 | sn67 Harnyx | 62.6 | 0.93 | 338 | cpu-small | 122 | 31% |
| 13 | sn61 RedTeam | 62.5 | 79.30 | 439 | rtx4090* | 18 | 21% |
| 14 | sn56 Gradients | 61 | 339 | 2,211 | a100-80 | 9 | 33% |
| 15 | sn3 Teutonic | 60.5 | 1,564 | 3,136 | rtx4090* | 4 | 40% |
| 16 | sn102 ConnitoAI | 59.6 | 32.83 | 32.83 = | rtx4090* | 29 | 25% |
| 17 | sn28 SayGM | 58.8 | 28.16 | 527 | rtx4090* | 138 | 27% |
| 18 | sn53 engy | 58.7 | 891 | 3,480 | rtx4090 | 8 | 39% |
| 19 | sn127 Zils | 57.8 | 18.47 | 36.29 | rtx4090 | 7 | 84% |
| 20 | sn34 Yugos | 57.1 | 562 | 4,837 | rtx4090* | 3 | 85% |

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
| wide (<30%) | 28 |
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 19 |
| captured (>90%) | 31 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 99 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 12 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-03T19:28 | sn7 | README_TASK_DIFF | sn7 README task/scoring sections changed |
| 2026-12-03T19:28 | sn12 | RELEASE | sn12 released miner-staging-2026-12-03-47161709294-472-1: fix: miner a |
| 2026-12-03T19:28 | sn12 | SCORING_COMMIT | sn12 commit touches scoring: fix: miner axon announcement (#892) |
| 2026-12-03T19:28 | sn14 | SCORING_COMMIT | sn14 commit touches scoring: Tell miners the audit's first forward run |
| 2026-12-03T19:28 | sn24 | RELEASE | sn24 released v0.4.1 |
| 2026-12-03T19:28 | sn25 | RELEASE | sn25 released v2026.12.3-1115054630 |
| 2026-12-03T19:28 | sn28 | RELEASE | sn28 released v0.6.3-dev |
| 2026-12-03T19:28 | sn36 | SCORING_COMMIT | sn36 commit touches scoring: weir-node status: live view of GPUs, chal |
| 2026-12-03T19:28 | sn36 | README_TASK_DIFF | sn36 README task/scoring sections changed |
| 2026-12-03T19:28 | sn39 | SCORING_COMMIT | sn39 commit touches scoring: Merge pull request #40 from kokoahdotcom/ |
| 2026-12-03T19:28 | sn51 | RELEASE | sn51 released executor-v1.210 |
| 2026-12-03T19:28 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-6740 - [P2] Executor returns its SSH  |
| 2026-12-03T19:28 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Cache sibling checkpoints for image tasks |
| 2026-12-03T19:28 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-03T19:28 | sn70 | RELEASE | sn70 released validator-v0.12.3 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

