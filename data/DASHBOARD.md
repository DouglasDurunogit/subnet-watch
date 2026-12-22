# Subnet watch — dashboard

_snapshot 2026-12-22T00:25:41Z · block 9774557 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 55 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **55** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 8 | `██` |
| ≥0.99 dead | 24 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 112 | 189 | cpu-small | 8 | 20% |
| 2 | sn121 sundae_bar | 73 | 707 | 707 = | cpu-small | 2 | 50% |
| 3 | sn97 Ingot | 72.1 | 1,405 | 1,405 = | rtx4090* | 3 | 33% |
| 4 | sn116 Carbon | 69 | 542 | 1,642 | rtx4090* | 8 | 25% |
| 5 | sn53 engy | 67.1 | 317 | 3,051 | rtx4090 | 9 | 57% |
| 6 | sn39 Kokoah | 66.7 | 277 | 842 | rtx4090* | 14 | 18% |
| 7 | sn137 Prexon AI | 66.4 | 257 | 371 | rtx4090* | 4 | 70% |
| 8 | sn3 Teutonic | 64.7 | 151 | 1,000 | rtx4090* | 10 | 27% |
| 9 | sn67 Harnyx | 64.7 | 2.35 | 144 | cpu-small | 124 | 13% |
| 10 | sn108 ChipForge | 63.5 | 107 | 248 | rtx4090* | 4 | 51% |
| 11 | sn107 Minos | 63.5 | 96.21 | 8,224 | cpu-small | 20 | 80% |
| 12 | sn35 TTedu | 62.5 | 1,069 | 1,069 = | cpu-small | 7 | 27% |
| 13 | sn91 cascade | 62.2 | 72.95 | 154 | rtx4090* | 5 | 40% |
| 14 | sn56 Gradients | 61.4 | 383 | 2,685 | a100-80 | 10 | 38% |
| 15 | sn111 Claims | 58 | 20.66 | 92.89 | rtx4090* | 4 | 89% |
| 16 | sn114 bitts.io | 57.3 | 247 | 2,853 | cpu-small | 10 | 37% |
| 17 | sn1 Apex | 55.7 | 360 | 469 | rtx4090* | 4 | 55% |
| 18 | sn23 Trishool | 54.7 | 1,469 | 1,469 = | cpu-small | 1 | 100% |
| 19 | sn61 RedTeam | 54.5 | 7.36 | 10.05 | rtx4090* | 130 | 1% |
| 20 | sn141 TensorArx | 54.3 | 5,883 | 8,826 | rtx4090* | 2 | 75% |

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
| dominated (60–90%) | 19 |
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
| 2026-12-22T00:26 | sn28 | RELEASE | sn28 released v0.6.20 |
| 2026-12-22T00:26 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8083 - [P1] Validator: refuse a re-an |
| 2026-12-22T00:26 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Enable only the remaining twenty syntheti |
| 2026-12-22T00:26 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: docs(validating): weight-only is the only |
| 2026-12-22T00:26 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Merge pull request #34 from Vora-Inc/rele |
| 2026-12-22T00:26 | sn90 | RELEASE | sn90 released v1.7.2 |
| 2026-12-22T00:26 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: release(validator): v1.7.2: bittensor 11. |
| 2026-12-21T17:51 | sn28 | RELEASE | sn28 released v0.6.20-dev |
| 2026-12-21T17:51 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Validate Bedrock stream usage and share S |
| 2026-12-21T17:51 | sn42 | RELEASE | sn42 released v0.6.64 |
| 2026-12-21T17:51 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: validator: a shadow spot check after the  |
| 2026-12-21T17:51 | sn51 | RELEASE | sn51 released executor-v1.220 |
| 2026-12-21T17:51 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8406, register verified executor iden |
| 2026-12-21T17:51 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Miner docs: images are built without a GP |
| 2026-12-21T17:51 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

