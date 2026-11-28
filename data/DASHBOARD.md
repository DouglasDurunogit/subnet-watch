# Subnet watch — dashboard

_snapshot 2026-11-28T23:37:35Z · block 9608749 · run_status **ok**_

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
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 74 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 8 | `███` |
| 0.6–0.8 | 7 | `███` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 23 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 81.4 | 222 | 222 = | cpu-small | 5 | 20% |
| 2 | sn35 TTedu | 76.2 | 1,796 | 1,952 | cpu-small | 3 | 70% |
| 3 | sn121 sundae_bar | 73.7 | 855 | 855 = | cpu-small | 2 | 50% |
| 4 | sn116 Carbon | 73.6 | 2,188 | 2,188 = | rtx4090* | 3 | 38% |
| 5 | sn53 engy | 69.1 | 559 | 2,847 | rtx4090 | 8 | 49% |
| 6 | sn61 RedTeam | 68.2 | 438 | 472 | rtx4090* | 4 | 40% |
| 7 | sn39 Kokoah | 66.2 | 235 | 958 | rtx4090* | 8 | 48% |
| 8 | sn15 ORO | 65.8 | 5.21 | 7,697 | cpu-small | 72 | 95% |
| 9 | sn111 Claims | 65.7 | 205 | 738 | rtx4090* | 4 | 43% |
| 10 | sn67 Harnyx | 65.3 | 2.82 | 371 | cpu-small | 111 | 30% |
| 11 | sn124 Swarm | 65 | 172 | 1,116 | rtx4090* | 10 | 29% |
| 12 | sn66 conjectures | 61.9 | 64.67 | 807 | rtx4090* | 4 | 81% |
| 13 | sn56 Gradients | 61.2 | 363 | 1,904 | a100-80 | 9 | 33% |
| 14 | sn3 Teutonic | 60.7 | 1,627 | 3,261 | rtx4090* | 4 | 40% |
| 15 | sn28 SayGM | 60 | 40.08 | 1,015 | rtx4090* | 119 | 13% |
| 16 | sn127 Zils | 58.4 | 22.54 | 43.07 | rtx4090 | 6 | 88% |
| 17 | sn25 UR | 57.4 | 16.32 | 60.65 | rtx4090* | 11 | 45% |
| 18 | sn120 Affine | 57.1 | 19,256 | 19,256 = | rtx4090* | 1 | 100% |
| 19 | sn38 ChronoLLM | 54.2 | 100 | 254 | cpu-small | 6 | 53% |
| 20 | sn46 Instant | 53.4 | 70.72 | 79.08 | cpu-small | 17 | 8% |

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
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 19 |
| captured (>90%) | 28 |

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
| 2026-11-28T17:50 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Model merge_after_confirm in miner-facin |
| 2026-11-28T17:50 | sn129 | SCORING_COMMIT | sn129 commit touches scoring: Pin validator build 84 and give the one  |
| 2026-11-28T09:29 | sn25 | RELEASE | sn25 released v2026.11.27-1110314090 |
| 2026-11-28T09:29 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge feat/pkg-managed-update-1128: a pac |
| 2026-11-28T09:29 | sn35 | BURN_DROP | sn35 burn fell 1.000 -> 0.700 - miners can earn again |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

