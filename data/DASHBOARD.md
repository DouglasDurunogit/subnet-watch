# Subnet watch — dashboard

_snapshot 2026-12-22T06:57:23Z · block 9776516 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 58 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **58** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 24 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 111 | 188 | cpu-small | 8 | 20% |
| 2 | sn121 sundae_bar | 73 | 696 | 696 = | cpu-small | 2 | 50% |
| 3 | sn97 Ingot | 72.1 | 1,396 | 1,396 = | rtx4090* | 3 | 33% |
| 4 | sn116 Carbon | 68.9 | 537 | 1,274 | rtx4090* | 9 | 20% |
| 5 | sn53 engy | 67.1 | 311 | 2,999 | rtx4090 | 9 | 57% |
| 6 | sn137 Prexon AI | 66.4 | 257 | 370 | rtx4090* | 4 | 70% |
| 7 | sn67 Harnyx | 64 | 1.91 | 129 | cpu-small | 127 | 11% |
| 8 | sn91 cascade | 63.6 | 111 | 417 | rtx4090* | 5 | 40% |
| 9 | sn107 Minos | 63.4 | 94.69 | 8,110 | cpu-small | 20 | 80% |
| 10 | sn39 Kokoah | 62.5 | 79.16 | 893 | rtx4090* | 14 | 23% |
| 11 | sn35 TTedu | 62.4 | 1,040 | 1,040 = | cpu-small | 7 | 27% |
| 12 | sn108 ChipForge | 62.2 | 73.24 | 211 | rtx4090* | 4 | 56% |
| 13 | sn56 Gradients | 61.4 | 380 | 2,666 | a100-80 | 10 | 38% |
| 14 | sn3 Teutonic | 60.7 | 45.05 | 1,046 | rtx4090* | 13 | 29% |
| 15 | sn111 Claims | 58 | 20.26 | 91.48 | rtx4090* | 4 | 89% |
| 16 | sn114 bitts.io | 57.2 | 245 | 2,830 | cpu-small | 10 | 37% |
| 17 | sn1 Apex | 56.5 | 456 | 472 | rtx4090* | 4 | 51% |
| 18 | sn28 SayGM | 55.5 | 11.63 | 310 | rtx4090* | 135 | 23% |
| 19 | sn23 Trishool | 54.6 | 1,423 | 1,423 = | cpu-small | 1 | 100% |
| 20 | sn61 RedTeam | 54.6 | 7.66 | 10.31 | rtx4090* | 128 | 1% |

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
| wide (<30%) | 29 |
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 20 |
| captured (>90%) | 39 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 107 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-22T06:57 | sn8 | SCORING_COMMIT | sn8 commit touches scoring: Update Miner Cap (#1023) |
| 2026-12-22T06:57 | sn51 | RELEASE | sn51 released executor-v1.221 |
| 2026-12-22T06:57 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8593, validator: Secure floor is 0.8x |
| 2026-12-22T06:57 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: link the Affine task prize PR (# |
| 2026-12-22T06:57 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Validate facility source packets against  |
| 2026-12-22T06:57 | sn126 | BURN_DROP | sn126 burn fell 1.000 -> 0.900 - miners can earn again |
| 2026-12-22T06:57 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Protect active GPU proofs and Open-to-ZD |
| 2026-12-22T00:26 | sn28 | RELEASE | sn28 released v0.6.20 |
| 2026-12-22T00:26 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8083 - [P1] Validator: refuse a re-an |
| 2026-12-22T00:26 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Enable only the remaining twenty syntheti |
| 2026-12-22T00:26 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: docs(validating): weight-only is the only |
| 2026-12-22T00:26 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Merge pull request #34 from Vora-Inc/rele |
| 2026-12-22T00:26 | sn90 | RELEASE | sn90 released v1.7.2 |
| 2026-12-22T00:26 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: release(validator): v1.7.2: bittensor 11. |
| 2026-12-21T17:51 | sn28 | RELEASE | sn28 released v0.6.20-dev |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

