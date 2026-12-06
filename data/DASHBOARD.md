# Subnet watch — dashboard

_snapshot 2026-12-06T08:16:43Z · block 9661734 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 56 of 134

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 134 | everything on chain |
| Pays miners at all | 113 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **56** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 81 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 21 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 80.2 | 166 | 312 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 78.9 | 120 | 150 | cpu-small | 8 | 17% |
| 3 | sn35 TTedu | 76.3 | 1,872 | 2,598 | cpu-small | 5 | 58% |
| 4 | sn107 Minos | 76 | 67.54 | 5,799 | cpu-small | 20 | 80% |
| 5 | sn3 Teutonic | 71.9 | 1,335 | 2,677 | rtx4090* | 4 | 40% |
| 6 | sn14 Cacheon | 69.9 | 722 | 1,014 | rtx4090* | 5 | 28% |
| 7 | sn1 Apex | 68.1 | 417 | 438 | rtx4090* | 4 | 52% |
| 8 | sn11 TrajectoryRL | 67.7 | 375 | 1,519 | rtx4090* | 7 | 37% |
| 9 | sn67 Harnyx | 65.9 | 3.46 | 230 | cpu-small | 112 | 25% |
| 10 | sn39 Kokoah | 65.1 | 171 | 657 | rtx4090* | 12 | 44% |
| 11 | sn111 Claims | 64.7 | 155 | 562 | rtx4090* | 4 | 43% |
| 12 | sn56 Gradients | 61.7 | 423 | 2,136 | a100-80 | 8 | 37% |
| 13 | sn121 sundae_bar | 61 | 676 | 676 = | cpu-small | 2 | 50% |
| 14 | sn108 ChipForge | 60.1 | 38.18 | 124 | rtx4090* | 4 | 80% |
| 15 | sn53 engy | 58.4 | 805 | 3,187 | rtx4090 | 8 | 39% |
| 16 | sn28 SayGM | 57.6 | 19.82 | 456 | rtx4090* | 131 | 29% |
| 17 | sn127 Zils | 56.9 | 14.11 | 29.00 | rtx4090 | 7 | 84% |
| 18 | sn120 Affine | 56.7 | 16,079 | 16,079 = | rtx4090* | 1 | 100% |
| 19 | sn4 Targon | 56.6 | 15,369 | 15,369 = | rtx4090* | 2 | 68% |
| 20 | sn71 Leadpoet | 54.7 | 6.70 | 149 | rtx4090* | 6 | 52% |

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
| dominated (60–90%) | 22 |
| captured (>90%) | 32 |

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
| 2026-12-06T08:17 | sn25 | RELEASE | sn25 released v2026.12.5-1117331940 |
| 2026-12-06T08:17 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Keep validator score evidence under the c |
| 2026-12-06T08:17 | sn92 | SCORING_COMMIT | sn92 commit touches scoring: Document benchmark-family fidelity in the |
| 2026-12-06T08:17 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Mark v1 miner docs outdated; label the z |
| 2026-12-06T08:17 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Normalize Qwen4 reasoning effort before  |
| 2026-12-06T08:17 | sn134 | NEW_SUBNET | NEW SUBNET sn134 "glagolitic_az" first seen |
| 2026-12-06T00:38 | sn4 | RELEASE | sn4 released v3.0.0 |
| 2026-12-06T00:38 | sn42 | RELEASE | sn42 released v0.6.35 |
| 2026-12-06T00:38 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1692 from leadpoet/fi |
| 2026-12-06T00:38 | sn76 | RELEASE | sn76 released Ormas subnet SDK 0.0.6 |
| 2026-12-06T00:38 | sn111 | SCORING_COMMIT | sn111 commit touches scoring: Validate explicit owner-scoped source pr |
| 2026-12-06T00:38 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: v2 miner Params: SPRT running score fiel |
| 2026-12-06T00:38 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Fix the reported billing, spot-check, po |
| 2026-12-06T00:38 | sn133 | BURN_DROP | sn133 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-05T18:45 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: 10% max DD miners will be eliminated from  |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

