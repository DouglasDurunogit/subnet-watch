# Subnet watch — dashboard

_snapshot 2026-11-29T03:58:30Z · block 9610053 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 52 of 130

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 130 | everything on chain |
| Pays miners at all | 107 | `miner_burn` < 0.99 |
| Ranked | 107 | passed every gate |
| **Positive margin** | **52** | income beats machine cost |
| New events this window | 5 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 72 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 7 | `███` |
| 0.6–0.8 | 7 | `███` |
| 0.8–0.99 | 10 | `████` |
| ≥0.99 dead | 23 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 81.5 | 232 | 232 = | cpu-small | 5 | 20% |
| 2 | sn35 TTedu | 75.7 | 1,571 | 1,707 | cpu-small | 3 | 70% |
| 3 | sn116 Carbon | 73.7 | 2,211 | 2,211 = | rtx4090* | 3 | 38% |
| 4 | sn121 sundae_bar | 73.7 | 852 | 852 = | cpu-small | 2 | 50% |
| 5 | sn53 engy | 69.1 | 560 | 2,856 | rtx4090 | 8 | 49% |
| 6 | sn61 RedTeam | 68.4 | 466 | 881 | rtx4090* | 4 | 40% |
| 7 | sn39 Kokoah | 66.1 | 230 | 938 | rtx4090* | 8 | 48% |
| 8 | sn15 ORO | 65.7 | 5.07 | 10.14 | cpu-small | 72 | 95% |
| 9 | sn124 Swarm | 64.8 | 162 | 1,212 | rtx4090* | 10 | 32% |
| 10 | sn67 Harnyx | 63.9 | 1.66 | 488 | cpu-small | 85 | 39% |
| 11 | sn56 Gradients | 62 | 452 | 2,348 | a100-80 | 9 | 33% |
| 12 | sn66 conjectures | 61.9 | 64.61 | 807 | rtx4090* | 4 | 81% |
| 13 | sn3 Teutonic | 60.7 | 1,622 | 3,251 | rtx4090* | 4 | 40% |
| 14 | sn28 SayGM | 59.8 | 37.73 | 852 | rtx4090* | 119 | 14% |
| 15 | sn127 Zils | 58.4 | 22.44 | 42.89 | rtx4090 | 6 | 88% |
| 16 | sn120 Affine | 57.1 | 19,202 | 19,202 = | rtx4090* | 1 | 100% |
| 17 | sn2 DaniLabs | 56.4 | 440 | 442 | rtx4090* | 4 | 27% |
| 18 | sn38 ChronoLLM | 54.2 | 99.75 | 253 | cpu-small | 6 | 53% |
| 19 | sn46 Instant | 53.4 | 71.04 | 80.66 | cpu-small | 17 | 8% |
| 20 | sn107 Minos | 53.2 | 102 | 8,732 | cpu-small | 20 | 80% |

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
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 20 |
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
| 2026-11-29T03:58 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: feat(miner): review the ServeAxon call at |
| 2026-11-29T03:58 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Incoming change: place shares that reward |
| 2026-11-29T03:58 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1414 from leadpoet/au |
| 2026-11-29T03:58 | sn91 | BURN_DROP | sn91 burn fell 1.000 -> 0.959 - miners can earn again |
| 2026-11-29T03:58 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: Lane C judge: progress in the validator l |
| 2026-11-28T23:37 | sn2 | BURN_DROP | sn2 burn fell 1.000 -> 0.268 - miners can earn again |
| 2026-11-28T23:37 | sn15 | SCORING_COMMIT | sn15 commit touches scoring: refactor: split validator main.py into co |
| 2026-11-28T23:37 | sn25 | RELEASE | sn25 released v2026.11.28-1111074470 |
| 2026-11-28T23:37 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Release faster miner reporting, proxy att |
| 2026-11-28T23:37 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: feat(eval): scoring pad mask — short hist |
| 2026-11-28T23:37 | sn93 | SCORING_COMMIT | sn93 commit touches scoring: feat(validator)!: score briefs as separat |
| 2026-11-28T17:50 | sn25 | RELEASE | sn25 released v2026.11.28-1110821730 |
| 2026-11-28T17:50 | sn71 | BURN_DROP | sn71 burn fell 0.999 -> 0.959 - miners can earn again |
| 2026-11-28T17:50 | sn91 | BURN_DROP | sn91 burn fell 1.000 -> 0.950 - miners can earn again |
| 2026-11-28T17:50 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: fix(marketcast): the MarketCast pod runs  |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

