# Subnet watch — dashboard

_snapshot 2026-12-09T02:31:04Z · block 9681604 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 61 of 135

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 135 | everything on chain |
| Pays miners at all | 115 | `miner_burn` < 0.99 |
| Ranked | 115 | passed every gate |
| **Positive margin** | **61** | income beats machine cost |
| New events this window | 11 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 84 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 20 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.5 | 106 | 169 | cpu-small | 8 | 20% |
| 2 | sn3 Teutonic | 71.9 | 1,332 | 1,332 = | rtx4090* | 4 | 40% |
| 3 | sn97 Ingot | 71.4 | 1,134 | 1,134 = | rtx4090* | 3 | 33% |
| 4 | sn53 engy | 70.9 | 972 | 5,544 | rtx4090 | 8 | 39% |
| 5 | sn1 Apex | 68.2 | 427 | 437 | rtx4090* | 4 | 51% |
| 6 | sn14 Cacheon | 66.6 | 265 | 375 | rtx4090* | 5 | 72% |
| 7 | sn129 Microtensor | 64.6 | 56.51 | 64.72 | cpu-small | 8 | 30% |
| 8 | sn39 Kokoah | 63.9 | 120 | 999 | rtx4090* | 13 | 28% |
| 9 | sn107 Minos | 62.9 | 83.17 | 7,121 | cpu-small | 20 | 80% |
| 10 | sn116 Carbon | 62.4 | 2,665 | 2,665 = | rtx4090* | 5 | 25% |
| 11 | sn67 Harnyx | 62.4 | 0.87 | 306 | cpu-small | 126 | 33% |
| 12 | sn56 Gradients | 61.8 | 425 | 2,148 | a100-80 | 8 | 37% |
| 13 | sn15 ORO | 61.6 | 1.91 | 5,778 | cpu-small | 53 | 98% |
| 14 | sn7 Tensorader | 60.5 | 45.25 | 182 | rtx4090* | 21 | 14% |
| 15 | sn76 Ormas | 57.4 | 16.51 | 16.68 | rtx4090* | 4 | 95% |
| 16 | sn127 Zils | 57.1 | 14.91 | 30.34 | rtx4090 | 7 | 84% |
| 17 | sn120 Affine | 56.7 | 15,769 | 15,769 = | rtx4090* | 1 | 100% |
| 18 | sn4 Targon | 56.6 | 15,621 | 15,621 = | rtx4090* | 3 | 70% |
| 19 | sn28 SayGM | 55.4 | 11.35 | 639 | rtx4090* | 129 | 37% |
| 20 | sn61 RedTeam | 54.6 | 9.41 | 12.46 | rtx4090* | 111 | 1% |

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
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 25 |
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
| 2026-12-09T02:31 | sn9 | RELEASE | sn9 released v4.14.2 |
| 2026-12-09T02:31 | sn25 | RELEASE | sn25 released v2026.12.8-1119783590 |
| 2026-12-09T02:31 | sn53 | SCORING_COMMIT | sn53 commit touches scoring: Merge pull request #74 from hanlinai/feat |
| 2026-12-09T02:31 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Add SN71 GTM workflow evaluation rosters  |
| 2026-12-09T02:31 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: README: subnet 78 on mainnet, outside min |
| 2026-12-09T02:31 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Validate real owner attribution and prese |
| 2026-12-09T02:31 | sn82 | README_TASK_DIFF | sn82 README task/scoring sections changed |
| 2026-12-09T02:31 | sn90 | RELEASE | sn90 released v1.5.0 |
| 2026-12-09T02:31 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: feat(validator): v1.5.0 — SDK 11.3.8, dig |
| 2026-12-09T02:31 | sn90 | README_TASK_DIFF | sn90 README task/scoring sections changed |
| 2026-12-09T02:31 | sn117 | SCORING_COMMIT | sn117 commit touches scoring: Include the Pika contract in worker imag |
| 2026-12-08T17:00 | sn17 | SCORING_COMMIT | sn17 commit touches scoring: Use retained R2 archives for validator so |
| 2026-12-08T17:00 | sn25 | RELEASE | sn25 released v2026.12.8-1119217940 |
| 2026-12-08T17:00 | sn28 | RELEASE | sn28 released v0.6.6 |
| 2026-12-08T17:00 | sn42 | RELEASE | sn42 released v0.6.43 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

