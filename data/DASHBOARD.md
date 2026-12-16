# Subnet watch — dashboard

_snapshot 2026-12-16T23:25:15Z · block 9738262 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 57 of 139

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 139 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **57** | income beats machine cost |
| New events this window | 12 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 8 | `██` |
| 0.6–0.8 | 2 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 23 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.1 | 97.96 | 179 | cpu-small | 8 | 21% |
| 2 | sn35 TTedu | 71.5 | 636 | 2,937 | cpu-small | 10 | 25% |
| 3 | sn97 Ingot | 71.4 | 1,132 | 1,132 = | rtx4090* | 3 | 33% |
| 4 | sn3 Teutonic | 70.3 | 808 | 3,256 | rtx4090* | 5 | 50% |
| 5 | sn116 Carbon | 69.3 | 596 | 3,476 | rtx4090* | 6 | 52% |
| 6 | sn114 bitts.io | 69.2 | 353 | 1,759 | cpu-small | 9 | 35% |
| 7 | sn1 Apex | 67.8 | 385 | 409 | rtx4090* | 4 | 53% |
| 8 | sn39 Kokoah | 67.4 | 339 | 733 | rtx4090* | 13 | 17% |
| 9 | sn53 engy | 66.7 | 280 | 2,705 | rtx4090 | 9 | 57% |
| 10 | sn131 Unidroid | 65.5 | 203 | 731 | rtx4090* | 4 | 70% |
| 11 | sn111 Claims | 64.5 | 146 | 531 | rtx4090* | 4 | 43% |
| 12 | sn120 Affine | 64.4 | 141 | 141 = | rtx4090* | 10 | 10% |
| 13 | sn107 Minos | 63.2 | 89.58 | 7,662 | cpu-small | 20 | 80% |
| 14 | sn67 Harnyx | 62.9 | 1.10 | 261 | cpu-small | 135 | 24% |
| 15 | sn121 sundae_bar | 60.9 | 669 | 669 = | cpu-small | 2 | 50% |
| 16 | sn56 Gradients | 60.7 | 309 | 2,293 | a100-80 | 8 | 40% |
| 17 | sn127 Zils | 58.8 | 25.29 | 31.99 | rtx4090 | 6 | 84% |
| 18 | sn15 ORO | 58.2 | 1.07 | 5,194 | cpu-small | 48 | 98% |
| 19 | sn82 Noah | 58.1 | 59.52 | 170 | rtx4090* | 76 | 4% |
| 20 | sn23 Trishool | 54.6 | 1,457 | 1,457 = | cpu-small | 1 | 100% |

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
| wide (<30%) | 30 |
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 22 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 105 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-16T23:25 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Merge pull request #7 from DaniLabsAI/dan/ |
| 2026-12-16T23:25 | sn24 | RELEASE | sn24 released ms.cpp v1.0.0 — Headless CLI (Apple Silicon M5/M6, RTX 5 |
| 2026-12-16T23:25 | sn25 | RELEASE | sn25 released v2026.12.16-1126618010 |
| 2026-12-16T23:25 | sn42 | RELEASE | sn42 released v0.6.57 |
| 2026-12-16T23:25 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.57: the reference miner sweep |
| 2026-12-16T23:25 | sn70 | RELEASE | sn70 released validator-v0.16.1 |
| 2026-12-16T23:25 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Pin staged single-turn domain evaluations |
| 2026-12-16T23:25 | sn75 | RELEASE | sn75 released testnet/v4/step5-92033 |
| 2026-12-16T23:25 | sn94 | SCORING_COMMIT | sn94 commit touches scoring: verify: check the owner-signed access mod |
| 2026-12-16T23:25 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Admit provisional open miners during bou |
| 2026-12-16T23:25 | sn137 | BURN_DROP | sn137 burn fell 1.000 -> 0.850 - miners can earn again |
| 2026-12-16T23:25 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: feat(validator): publish a session's pro |
| 2026-12-16T17:04 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: feat(attestd): add Phala Confidential AI  |
| 2026-12-16T17:04 | sn42 | RELEASE | sn42 released v0.6.54 |
| 2026-12-16T17:04 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: operator gate override: a verification th |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

