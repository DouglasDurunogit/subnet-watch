# Subnet watch — dashboard

_snapshot 2026-11-30T02:52:26Z · block 9616923 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 57 of 130

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 130 | everything on chain |
| Pays miners at all | 109 | `miner_burn` < 0.99 |
| Ranked | 109 | passed every gate |
| **Positive margin** | **57** | income beats machine cost |
| New events this window | 5 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 74 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 4 | `██` |
| 0.4–0.6 | 8 | `███` |
| 0.6–0.8 | 7 | `███` |
| 0.8–0.99 | 10 | `████` |
| ≥0.99 dead | 21 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 81.5 | 230 | 230 = | cpu-small | 5 | 20% |
| 2 | sn35 TTedu | 76.9 | 2,243 | 2,243 = | cpu-small | 3 | 70% |
| 3 | sn107 Minos | 76.9 | 85.80 | 7,342 | cpu-small | 20 | 80% |
| 4 | sn116 Carbon | 74.5 | 2,839 | 2,839 = | rtx4090* | 3 | 44% |
| 5 | sn121 sundae_bar | 73.7 | 875 | 875 = | cpu-small | 2 | 50% |
| 6 | sn53 engy | 69 | 558 | 2,842 | rtx4090 | 8 | 49% |
| 7 | sn61 RedTeam | 67.4 | 342 | 897 | rtx4090* | 5 | 40% |
| 8 | sn111 Claims | 65.8 | 210 | 754 | rtx4090* | 4 | 43% |
| 9 | sn15 ORO | 65.7 | 5.09 | 7,796 | cpu-small | 81 | 94% |
| 10 | sn39 Kokoah | 65.2 | 174 | 283 | rtx4090* | 9 | 47% |
| 11 | sn124 Swarm | 64.8 | 164 | 1,290 | rtx4090* | 10 | 33% |
| 12 | sn67 Harnyx | 64.2 | 1.90 | 448 | cpu-small | 87 | 35% |
| 13 | sn66 conjectures | 61.9 | 66.40 | 827 | rtx4090* | 4 | 81% |
| 14 | sn3 Teutonic | 60.8 | 1,670 | 1,670 = | rtx4090* | 4 | 40% |
| 15 | sn56 Gradients | 60.4 | 280 | 2,417 | a100-80 | 9 | 33% |
| 16 | sn127 Zils | 58.5 | 22.96 | 43.73 | rtx4090 | 5 | 90% |
| 17 | sn120 Affine | 55.6 | 9,922 | 9,922 = | rtx4090* | 2 | 50% |
| 18 | sn117 everyframe.studi | 55 | 8.29 | 84.65 | rtx4090* | 17 | 87% |
| 19 | sn7 Tensorader | 54.7 | 6,892 | 6,892 = | rtx4090* | 1 | 100% |
| 20 | sn25 UR | 54.5 | 6.38 | 75.05 | rtx4090* | 11 | 45% |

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
| wide (<30%) | 23 |
| concentrated (30–60%) | 33 |
| dominated (60–90%) | 21 |
| captured (>90%) | 29 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 98 |
| README keywords (GUESS) | 12 |
| min_compute.yml (curated) | 12 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-11-30T02:52 | sn11 | RELEASE | sn11 released v1.0.1 |
| 2026-11-30T02:52 | sn11 | SCORING_COMMIT | sn11 commit touches scoring: Validator v1.0.1: one version everywhere  |
| 2026-11-30T02:52 | sn39 | SCORING_COMMIT | sn39 commit touches scoring: say the volume reward counts a day's fees |
| 2026-11-30T02:52 | sn39 | README_TASK_DIFF | sn39 README task/scoring sections changed |
| 2026-11-30T02:52 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Hold undispatchable hosted student draws  |
| 2026-11-29T21:24 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Merge pull request #2 from Komms-protocol |
| 2026-11-29T21:24 | sn42 | RELEASE | sn42 released v0.6.30 |
| 2026-11-29T21:24 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |
| 2026-11-29T21:24 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7077 - [P2] Validator: never wipe a v |
| 2026-11-29T21:24 | sn70 | RELEASE | sn70 released validator-v0.9.0 |
| 2026-11-29T21:24 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: walk: miner guide as a new miner follows  |
| 2026-11-29T21:24 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1445 from leadpoet/fi |
| 2026-11-29T21:24 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: build(sandbox): pin reliquary-sandbox ab6 |
| 2026-11-29T21:24 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: docs(attestation): record verified Intel- |
| 2026-11-29T21:24 | sn120 | RELEASE | sn120 released v2-live-cac896e4 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

