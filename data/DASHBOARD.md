# Subnet watch — dashboard

_snapshot 2026-12-05T09:51:09Z · block 9655006 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 57 of 133

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 133 | everything on chain |
| Pays miners at all | 112 | `miner_burn` < 0.99 |
| Ranked | 112 | passed every gate |
| **Positive margin** | **57** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 79 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 7 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 21 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 80.8 | 193 | 431 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 79.3 | 130 | 159 | cpu-small | 7 | 18% |
| 3 | sn35 TTedu | 75.9 | 1,661 | 1,661 = | cpu-small | 3 | 68% |
| 4 | sn107 Minos | 75.9 | 65.86 | 5,656 | cpu-small | 20 | 80% |
| 5 | sn116 Carbon | 74.9 | 3,205 | 3,205 = | rtx4090* | 3 | 50% |
| 6 | sn14 Cacheon | 72.7 | 1,652 | 1,812 | rtx4090* | 3 | 50% |
| 7 | sn3 Teutonic | 71.9 | 1,311 | 2,630 | rtx4090* | 4 | 40% |
| 8 | sn1 Apex | 68 | 412 | 433 | rtx4090* | 4 | 53% |
| 9 | sn11 TrajectoryRL | 67.9 | 400 | 1,617 | rtx4090* | 7 | 40% |
| 10 | sn102 ConnitoAI | 67 | 303 | 303 = | rtx4090* | 4 | 25% |
| 11 | sn111 Claims | 64.7 | 152 | 554 | rtx4090* | 4 | 43% |
| 12 | sn39 Kokoah | 64.4 | 138 | 698 | rtx4090* | 12 | 36% |
| 13 | sn15 ORO | 63.6 | 2.84 | 5,551 | cpu-small | 74 | 95% |
| 14 | sn67 Harnyx | 62.9 | 1.11 | 267 | cpu-small | 129 | 29% |
| 15 | sn56 Gradients | 61.7 | 413 | 2,089 | a100-80 | 8 | 37% |
| 16 | sn121 sundae_bar | 60.9 | 665 | 665 = | cpu-small | 2 | 50% |
| 17 | sn53 engy | 58.2 | 753 | 2,980 | rtx4090 | 8 | 39% |
| 18 | sn127 Zils | 56.8 | 13.69 | 28.30 | rtx4090 | 7 | 84% |
| 19 | sn120 Affine | 56.7 | 15,801 | 15,801 = | rtx4090* | 1 | 100% |
| 20 | sn71 Leadpoet | 55.8 | 9.90 | 502 | rtx4090* | 4 | 54% |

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
| concentrated (30–60%) | 31 |
| dominated (60–90%) | 24 |
| captured (>90%) | 29 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 99 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-05T09:51 | sn8 | SCORING_COMMIT | sn8 commit touches scoring: override validation for loaded orders |
| 2026-12-05T09:51 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge docs/validator-ledger-caps-1205: th |
| 2026-12-05T09:51 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7649 - Validator: pay rule for a FLEX |
| 2026-12-05T09:51 | sn70 | RELEASE | sn70 released validator-v0.13.0 |
| 2026-12-05T09:51 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Keep frozen evaluation offers out of trai |
| 2026-12-05T09:51 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Observe open-ZDR GPU challenges without  |
| 2026-12-05T01:44 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge harden/update-sigs-1204: the miner' |
| 2026-12-05T01:44 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Show verified managed SAE feedback in sta |
| 2026-12-05T01:44 | sn70 | RELEASE | sn70 released build-v2026.12.04: Merge pull request #238 from fugal-ai |
| 2026-12-05T01:44 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Promote the verified vault boot pin |
| 2026-12-05T01:44 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Refresh signed runtime approvals and veri |
| 2026-12-05T01:44 | sn127 | RELEASE | sn127 released Release c481780 |
| 2026-12-05T01:44 | sn129 | SCORING_COMMIT | sn129 commit touches scoring: Validators refuse submissions that break |
| 2026-12-05T01:44 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Show miner UID and software status on th |
| 2026-12-04T18:59 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Keep Horizon scoring during MiMo checkpoin |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

