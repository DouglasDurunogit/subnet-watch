# Subnet watch — dashboard

_snapshot 2026-12-26T13:48:59Z · block 9807374 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 52 of 144

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 144 | everything on chain |
| Pays miners at all | 117 | `miner_burn` < 0.99 |
| Ranked | 117 | passed every gate |
| **Positive margin** | **52** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 8 | `██` |
| ≥0.99 dead | 27 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn120 Affine | 69.5 | 634 | 1,596 | rtx4090* | 10 | 19% |
| 2 | sn116 Carbon | 68.2 | 428 | 1,643 | rtx4090* | 9 | 27% |
| 3 | sn137 Prexon AI | 66.1 | 233 | 336 | rtx4090* | 4 | 70% |
| 4 | sn91 cascade | 65.1 | 172 | 471 | rtx4090* | 5 | 40% |
| 5 | sn53 engy | 61 | 1,772 | 8,168 | rtx4090 | 6 | 50% |
| 6 | sn127 Zils | 58.7 | 24.29 | 42.58 | rtx4090 | 7 | 80% |
| 7 | sn23 Trishool | 55 | 1,630 | 1,630 = | cpu-small | 1 | 100% |
| 8 | sn1 Apex | 54.9 | 286 | 462 | rtx4090* | 4 | 61% |
| 9 | sn141 TensorArx | 54.4 | 6,103 | 8,422 | rtx4090* | 2 | 69% |
| 10 | sn135 Layer 1 | 53 | 3,404 | 3,404 = | rtx4090* | 2 | 78% |
| 11 | sn82 Noah | 52.9 | 56.93 | 189 | rtx4090* | 80 | 4% |
| 12 | sn114 bitts.io | 52.6 | 74.34 | 4,886 | cpu-small | 10 | 54% |
| 13 | sn81 Reliquary | 52.6 | 3.23 | 42.42 | rtx4090* | 21 | 90% |
| 14 | sn89 InfiniteQuant | 51.2 | 2.31 | 8.88 | rtx4090* | 48 | 67% |
| 15 | sn56 Gradients | 50.8 | 1,309 | 2,560 | rtx4090* | 5 | 34% |
| 16 | sn35 TTedu | 50.8 | 512 | 512 = | cpu-small | 9 | 41% |
| 17 | sn107 Minos | 50.2 | 85.11 | 7,890 | rtx4090* | 20 | 80% |
| 18 | sn41 Almanac | 50 | -0.55 | 540 | cpu-small | 141 | 15% |
| 19 | sn129 Microtensor | 50 | n/a | n/a | cpu-small | 1 | 100% |
| 20 | sn21 AdTAO | 50 | n/a | n/a | cpu-small | 20 | 40% |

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
| concentrated (30–60%) | 24 |
| dominated (60–90%) | 24 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 115 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 9 |
| code-submission (validator runs it) | 7 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-26T13:49 | sn22 | SCORING_COMMIT | sn22 commit touches scoring: sandbox: pin a vetted S3 image by digest; |
| 2026-12-26T13:49 | sn25 | RELEASE | sn25 released v2026.12.25-1134702700 |
| 2026-12-26T13:49 | sn42 | RELEASE | sn42 released v0.6.68 |
| 2026-12-26T13:49 | sn71 | BURN_DROP | sn71 burn fell 1.000 -> 0.937 - miners can earn again |
| 2026-12-26T13:49 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: 908 | Verify 312 signed originals before  |
| 2026-12-26T13:49 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: laneb: refuse entries derived from anothe |
| 2026-12-26T06:46 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify 120 pilot receipts and bind the fi |
| 2026-12-26T06:46 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Validator guide: add the random probe set |
| 2026-12-26T06:46 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #841 from reliquadotai |
| 2026-12-26T06:46 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: feat(lane B): publish crowned lane B king |
| 2026-12-26T06:46 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Limit incoming seat protection to vested |
| 2026-12-26T00:40 | sn25 | RELEASE | sn25 released v2026.12.25-1134364690 |
| 2026-12-26T00:40 | sn51 | RELEASE | sn51 released executor-v1.234 |
| 2026-12-26T00:40 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: NO-TICKET - [P4] Miner README: update ste |
| 2026-12-26T00:40 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #837 from reliquadotai |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

