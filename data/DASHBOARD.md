# Subnet watch — dashboard

_snapshot 2026-12-17T10:25:08Z · block 9741554 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 64 of 139

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 139 | everything on chain |
| Pays miners at all | 120 | `miner_burn` < 0.99 |
| Ranked | 120 | passed every gate |
| **Positive margin** | **64** | income beats machine cost |
| New events this window | 19 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 9 | `███` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 8 | `██` |
| ≥0.99 dead | 19 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.3 | 103 | 194 | cpu-small | 8 | 22% |
| 2 | sn35 TTedu | 72.1 | 739 | 1,193 | cpu-small | 10 | 28% |
| 3 | sn97 Ingot | 71.6 | 1,200 | 1,200 = | rtx4090* | 3 | 33% |
| 4 | sn3 Teutonic | 70.5 | 854 | 3,440 | rtx4090* | 5 | 50% |
| 5 | sn116 Carbon | 70 | 731 | 3,738 | rtx4090* | 6 | 54% |
| 6 | sn114 bitts.io | 68.5 | 301 | 451 | cpu-small | 9 | 35% |
| 7 | sn1 Apex | 68.1 | 414 | 437 | rtx4090* | 4 | 53% |
| 8 | sn39 Kokoah | 67.4 | 337 | 916 | rtx4090* | 12 | 20% |
| 9 | sn137 Prexon AI | 66.9 | 297 | 428 | rtx4090* | 4 | 70% |
| 10 | sn53 engy | 66.8 | 292 | 7,024 | rtx4090 | 9 | 57% |
| 11 | sn131 Unidroid | 65.4 | 201 | 723 | rtx4090* | 4 | 70% |
| 12 | sn67 Harnyx | 65.3 | 2.84 | 233 | cpu-small | 120 | 19% |
| 13 | sn111 Claims | 64.7 | 154 | 560 | rtx4090* | 4 | 43% |
| 14 | sn120 Affine | 64.5 | 150 | 150 = | rtx4090* | 10 | 10% |
| 15 | sn107 Minos | 63.3 | 91.97 | 7,864 | cpu-small | 20 | 80% |
| 16 | sn121 sundae_bar | 61.1 | 710 | 710 = | cpu-small | 2 | 50% |
| 17 | sn56 Gradients | 60.9 | 328 | 2,424 | a100-80 | 8 | 40% |
| 18 | sn82 Noah | 59.3 | 62.96 | 179 | rtx4090* | 76 | 4% |
| 19 | sn15 ORO | 58.9 | 1.24 | 5,515 | cpu-small | 45 | 98% |
| 20 | sn127 Zils | 58.5 | 23.44 | 35.20 | rtx4090 | 7 | 81% |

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
| wide (<30%) | 31 |
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 22 |
| captured (>90%) | 36 |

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
| 2026-12-17T10:25 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Credit all verified video duration across  |
| 2026-12-17T10:25 | sn25 | RELEASE | sn25 released v2026.12.16-1126789500 |
| 2026-12-17T10:25 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: protocol, demand: a small-order ed25519 k |
| 2026-12-17T10:25 | sn28 | RELEASE | sn28 released v0.6.14-dev |
| 2026-12-17T10:25 | sn39 | SCORING_COMMIT | sn39 commit touches scoring: take each signed addition once and close  |
| 2026-12-17T10:25 | sn39 | README_TASK_DIFF | sn39 README task/scoring sections changed |
| 2026-12-17T10:25 | sn42 | RELEASE | sn42 released v0.6.60 |
| 2026-12-17T10:25 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.60: the reference miner resea |
| 2026-12-17T10:25 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |
| 2026-12-17T10:25 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8407, reduce redundant waits in valid |
| 2026-12-17T10:25 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-17T10:25 | sn67 | README_TASK_DIFF | sn67 README task/scoring sections changed |
| 2026-12-17T10:25 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2060 from leadpoet/cl |
| 2026-12-17T10:25 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Add V2.3 scoring rules and runtime 508 co |
| 2026-12-17T10:25 | sn82 | README_TASK_DIFF | sn82 README task/scoring sections changed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

