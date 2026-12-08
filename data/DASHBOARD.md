# Subnet watch — dashboard

_snapshot 2026-12-08T05:19:12Z · block 9675245 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 59 of 135

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 135 | everything on chain |
| Pays miners at all | 114 | `miner_burn` < 0.99 |
| Ranked | 114 | passed every gate |
| **Positive margin** | **59** | income beats machine cost |
| New events this window | 28 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 79 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 9 | `███` |
| 0.4–0.6 | 4 | `█` |
| 0.6–0.8 | 7 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 21 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 79 | 123 | 144 | cpu-small | 8 | 16% |
| 2 | sn35 TTedu | 77 | 2,275 | 3,692 | cpu-small | 5 | 42% |
| 3 | sn129 Microtensor | 76.8 | 69.82 | 123 | cpu-small | 8 | 30% |
| 4 | sn3 Teutonic | 72 | 1,374 | 2,756 | rtx4090* | 4 | 40% |
| 5 | sn14 Cacheon | 70.5 | 848 | 1,044 | rtx4090* | 5 | 28% |
| 6 | sn1 Apex | 67.8 | 389 | 434 | rtx4090* | 4 | 54% |
| 7 | sn111 Claims | 64.8 | 158 | 575 | rtx4090* | 4 | 43% |
| 8 | sn39 Kokoah | 63.9 | 119 | 1,050 | rtx4090* | 13 | 29% |
| 9 | sn67 Harnyx | 63.4 | 1.37 | 312 | cpu-small | 143 | 33% |
| 10 | sn15 ORO | 62.5 | 2.29 | 5,969 | cpu-small | 55 | 97% |
| 11 | sn107 Minos | 62.1 | 69.40 | 5,956 | cpu-small | 20 | 80% |
| 12 | sn56 Gradients | 61.8 | 436 | 2,197 | a100-80 | 8 | 37% |
| 13 | sn7 Tensorader | 61.6 | 62.01 | 98.79 | rtx4090* | 21 | 7% |
| 14 | sn121 sundae_bar | 61.1 | 697 | 697 = | cpu-small | 2 | 50% |
| 15 | sn116 Carbon | 60.6 | 1,561 | 4,177 | rtx4090* | 4 | 50% |
| 16 | sn53 engy | 58.6 | 869 | 3,396 | rtx4090 | 8 | 39% |
| 17 | sn28 SayGM | 57.9 | 22.07 | 546 | rtx4090* | 127 | 31% |
| 18 | sn127 Zils | 57.2 | 15.50 | 31.32 | rtx4090 | 7 | 84% |
| 19 | sn4 Targon | 56.9 | 17,176 | 17,176 = | rtx4090* | 2 | 74% |
| 20 | sn61 RedTeam | 56.1 | 13.50 | 17.64 | rtx4090* | 93 | 1% |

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
| concentrated (30–60%) | 31 |
| dominated (60–90%) | 21 |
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
| 2026-12-08T05:19 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: emission to top 21 miners |
| 2026-12-08T05:19 | sn7 | README_TASK_DIFF | sn7 README task/scoring sections changed |
| 2026-12-08T05:19 | sn8 | SCORING_COMMIT | sn8 commit touches scoring: Validate order UUID format (#1001) |
| 2026-12-08T05:19 | sn13 | RELEASE | sn13 released fix p2p size inflation exploit. Minor miner release |
| 2026-12-08T05:19 | sn13 | SCORING_COMMIT | sn13 commit touches scoring: fix(scoring): reset P2P credibility after |
| 2026-12-08T05:19 | sn15 | RELEASE | sn15 released v3.0.10 |
| 2026-12-08T05:19 | sn15 | SCORING_COMMIT | sn15 commit touches scoring: feat(validator): run composite race deliv |
| 2026-12-08T05:19 | sn21 | RELEASE | sn21 released SN21 training data v8 (windows 2026-10-05 to 2026-10-18) |
| 2026-12-08T05:19 | sn21 | SCORING_COMMIT | sn21 commit touches scoring: fix(mirror sync): a receipt whose per-min |
| 2026-12-08T05:19 | sn25 | RELEASE | sn25 released v2026.12.7-1119064510 |
| 2026-12-08T05:19 | sn28 | RELEASE | sn28 released v0.6.6-dev |
| 2026-12-08T05:19 | sn34 | SCORING_COMMIT | sn34 commit touches scoring: Merge pull request #63 from BitMind-AI/do |
| 2026-12-08T05:19 | sn41 | SCORING_COMMIT | sn41 commit touches scoring: Merge pull request #71 from corvxai/trace |
| 2026-12-08T05:19 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: Validator: rented throughput verdict fix  |
| 2026-12-08T05:19 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: mixed augmentation for text task |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

