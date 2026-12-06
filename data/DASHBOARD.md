# Subnet watch — dashboard

_snapshot 2026-12-06T23:31:20Z · block 9666307 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 59 of 134

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 134 | everything on chain |
| Pays miners at all | 113 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **59** | income beats machine cost |
| New events this window | 9 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 80 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 4 | `█` |
| 0.6–0.8 | 8 | `███` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 21 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 79.8 | 150 | 257 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 79 | 121 | 156 | cpu-small | 8 | 17% |
| 3 | sn35 TTedu | 73.5 | 818 | 818 = | cpu-small | 5 | 41% |
| 4 | sn3 Teutonic | 72.1 | 1,398 | 1,398 = | rtx4090* | 4 | 40% |
| 5 | sn14 Cacheon | 69.5 | 637 | 966 | rtx4090* | 5 | 28% |
| 6 | sn11 TrajectoryRL | 68.4 | 457 | 1,535 | rtx4090* | 7 | 36% |
| 7 | sn1 Apex | 68.3 | 451 | 454 | rtx4090* | 4 | 52% |
| 8 | sn67 Harnyx | 66.1 | 3.64 | 240 | cpu-small | 112 | 25% |
| 9 | sn39 Kokoah | 65.3 | 181 | 693 | rtx4090* | 12 | 44% |
| 10 | sn111 Claims | 64.9 | 161 | 586 | rtx4090* | 4 | 43% |
| 11 | sn107 Minos | 62.1 | 70.32 | 6,034 | cpu-small | 20 | 80% |
| 12 | sn56 Gradients | 61.9 | 444 | 2,235 | a100-80 | 8 | 37% |
| 13 | sn28 SayGM | 58.7 | 27.03 | 738 | rtx4090* | 117 | 26% |
| 14 | sn53 engy | 58.5 | 836 | 5,284 | rtx4090 | 8 | 39% |
| 15 | sn127 Zils | 57.1 | 15.09 | 30.64 | rtx4090 | 7 | 84% |
| 16 | sn120 Affine | 56.8 | 16,741 | 16,741 = | rtx4090* | 1 | 100% |
| 17 | sn4 Targon | 56.7 | 16,043 | 16,043 = | rtx4090* | 2 | 68% |
| 18 | sn116 Carbon | 52.9 | 3,257 | 3,257 = | rtx4090* | 2 | 50% |
| 19 | sn124 Swarm | 52.1 | 129 | 919 | rtx4090* | 13 | 30% |
| 20 | sn117 everyframe.studi | 50.1 | 67.87 | 337 | rtx4090* | 28 | 19% |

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
| dominated (60–90%) | 22 |
| captured (>90%) | 30 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 100 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-06T23:31 | sn25 | RELEASE | sn25 released v2026.12.6-1117866130 |
| 2026-12-06T23:31 | sn42 | RELEASE | sn42 released v0.6.38 |
| 2026-12-06T23:31 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: validator: a review bundle in state faile |
| 2026-12-06T23:31 | sn63 | SCORING_COMMIT | sn63 commit touches scoring: Added Breaking BTC Challenge |
| 2026-12-06T23:31 | sn71 | BURN_DROP | sn71 burn fell 1.000 -> 0.705 - miners can earn again |
| 2026-12-06T23:31 | sn76 | RELEASE | sn76 released Ormas subnet SDK 0.0.7 |
| 2026-12-06T23:31 | sn92 | RELEASE | sn92 released Yardstick near-top ranking Kit |
| 2026-12-06T23:31 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Count independent registered owners when |
| 2026-12-06T23:31 | sn133 | SCORING_COMMIT | sn133 commit touches scoring: Exclude over-ceiling scores from winning |
| 2026-12-06T17:21 | sn25 | RELEASE | sn25 released v2026.12.6-1117746850 |
| 2026-12-06T17:21 | sn42 | RELEASE | sn42 released v0.6.37 |
| 2026-12-06T17:21 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: miner: a final pass before the submit, an |
| 2026-12-06T17:21 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |
| 2026-12-06T17:21 | sn70 | BURN_DROP | sn70 burn fell 1.000 -> 0.787 - miners can earn again |
| 2026-12-06T17:21 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Validator: --no-reward-hotkey keeps a min |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

