# Subnet watch — dashboard

_snapshot 2026-12-21T17:51:04Z · block 9772584 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 54 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **54** | income beats machine cost |
| New events this window | 13 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 24 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 109 | 196 | cpu-small | 8 | 21% |
| 2 | sn121 sundae_bar | 73 | 704 | 704 = | cpu-small | 2 | 50% |
| 3 | sn97 Ingot | 72.2 | 1,413 | 1,413 = | rtx4090* | 3 | 33% |
| 4 | sn116 Carbon | 69 | 543 | 1,645 | rtx4090* | 8 | 25% |
| 5 | sn53 engy | 67.1 | 319 | 7,652 | rtx4090 | 9 | 57% |
| 6 | sn39 Kokoah | 66.7 | 274 | 833 | rtx4090* | 14 | 18% |
| 7 | sn137 Prexon AI | 66.3 | 250 | 361 | rtx4090* | 4 | 70% |
| 8 | sn67 Harnyx | 63.8 | 1.62 | 170 | cpu-small | 163 | 15% |
| 9 | sn107 Minos | 63.5 | 96.89 | 8,280 | cpu-small | 20 | 80% |
| 10 | sn108 ChipForge | 63.1 | 93.51 | 280 | rtx4090* | 4 | 52% |
| 11 | sn91 cascade | 62.2 | 72.62 | 153 | rtx4090* | 5 | 40% |
| 12 | sn3 Teutonic | 61.7 | 61.68 | 625 | rtx4090* | 20 | 20% |
| 13 | sn98 NeverPlayAlone | 60.1 | 526 | 526 = | cpu-small | 1 | 100% |
| 14 | sn111 Claims | 58 | 20.60 | 92.68 | rtx4090* | 4 | 89% |
| 15 | sn114 bitts.io | 56.9 | 226 | 2,615 | cpu-small | 10 | 37% |
| 16 | sn1 Apex | 55.8 | 375 | 424 | rtx4090* | 4 | 57% |
| 17 | sn23 Trishool | 54.7 | 1,488 | 1,488 = | cpu-small | 1 | 100% |
| 18 | sn61 RedTeam | 54.6 | 7.02 | 9.58 | rtx4090* | 132 | 1% |
| 19 | sn141 TensorArx | 54.4 | 6,065 | 8,737 | rtx4090* | 2 | 72% |
| 20 | sn82 Noah | 54 | 54.67 | 241 | rtx4090* | 79 | 5% |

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
| dominated (60–90%) | 21 |
| captured (>90%) | 37 |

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
| 2026-12-21T17:51 | sn28 | RELEASE | sn28 released v0.6.20-dev |
| 2026-12-21T17:51 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Validate Bedrock stream usage and share S |
| 2026-12-21T17:51 | sn42 | RELEASE | sn42 released v0.6.64 |
| 2026-12-21T17:51 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: validator: a shadow spot check after the  |
| 2026-12-21T17:51 | sn51 | RELEASE | sn51 released executor-v1.220 |
| 2026-12-21T17:51 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8406, register verified executor iden |
| 2026-12-21T17:51 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Miner docs: images are built without a GP |
| 2026-12-21T17:51 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-21T17:51 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Gate Sales 1000 pilot remainder on 30 ver |
| 2026-12-21T17:51 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(customer-env): the reward host client |
| 2026-12-21T17:51 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: feat(scoreboard): shareable links to the  |
| 2026-12-21T17:51 | sn91 | README_TASK_DIFF | sn91 README task/scoring sections changed |
| 2026-12-21T17:51 | sn142 | NEW_SUBNET | NEW SUBNET sn142 "glagolitic_izhe" first seen |
| 2026-12-21T07:57 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: Validator: log the task time left as each |
| 2026-12-21T07:57 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: Affine compression task to testi |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

