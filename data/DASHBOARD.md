# Subnet watch — dashboard

_snapshot 2026-11-29T21:24:34Z · block 9615284 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 56 of 130

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 130 | everything on chain |
| Pays miners at all | 109 | `miner_burn` < 0.99 |
| Ranked | 109 | passed every gate |
| **Positive margin** | **56** | income beats machine cost |
| New events this window | 10 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 73 | `████████████████████████████` |
| 0–0.2 | 7 | `███` |
| 0.2–0.4 | 4 | `██` |
| 0.4–0.6 | 8 | `███` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 11 | `████` |
| ≥0.99 dead | 21 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 81.5 | 227 | 227 = | cpu-small | 5 | 20% |
| 2 | sn107 Minos | 76.9 | 85.20 | 7,298 | cpu-small | 20 | 80% |
| 3 | sn35 TTedu | 76.3 | 1,889 | 1,889 = | cpu-small | 3 | 70% |
| 4 | sn116 Carbon | 74.3 | 2,644 | 2,644 = | rtx4090* | 3 | 44% |
| 5 | sn121 sundae_bar | 73.7 | 866 | 866 = | cpu-small | 2 | 50% |
| 6 | sn53 engy | 72.1 | 1,389 | 7,080 | rtx4090 | 8 | 49% |
| 7 | sn61 RedTeam | 67.4 | 340 | 891 | rtx4090* | 5 | 40% |
| 8 | sn39 Kokoah | 65.9 | 220 | 396 | rtx4090* | 9 | 47% |
| 9 | sn111 Claims | 65.7 | 207 | 747 | rtx4090* | 4 | 43% |
| 10 | sn15 ORO | 65.7 | 5.03 | 7,722 | cpu-small | 81 | 94% |
| 11 | sn124 Swarm | 64.7 | 162 | 1,275 | rtx4090* | 10 | 33% |
| 12 | sn67 Harnyx | 63.5 | 1.43 | 504 | cpu-small | 85 | 40% |
| 13 | sn66 conjectures | 61.9 | 65.58 | 817 | rtx4090* | 4 | 81% |
| 14 | sn3 Teutonic | 60.8 | 1,651 | 1,651 = | rtx4090* | 4 | 40% |
| 15 | sn56 Gradients | 60.3 | 276 | 2,391 | a100-80 | 9 | 33% |
| 16 | sn71 Leadpoet | 59.4 | 30.24 | 34.58 | rtx4090* | 7 | 87% |
| 17 | sn28 SayGM | 59.3 | 32.95 | 1,226 | rtx4090* | 120 | 18% |
| 18 | sn127 Zils | 58.4 | 22.64 | 43.20 | rtx4090 | 5 | 90% |
| 19 | sn120 Affine | 57.2 | 19,650 | 19,650 = | rtx4090* | 1 | 100% |
| 20 | sn25 UR | 56.9 | 14.01 | 48.03 | rtx4090* | 11 | 45% |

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
| wide (<30%) | 25 |
| concentrated (30–60%) | 32 |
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
| 2026-11-29T21:24 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Merge pull request #2 from Komms-protocol |
| 2026-11-29T21:24 | sn42 | RELEASE | sn42 released v0.6.30 |
| 2026-11-29T21:24 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |
| 2026-11-29T21:24 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7077 - [P2] Validator: never wipe a v |
| 2026-11-29T21:24 | sn70 | RELEASE | sn70 released validator-v0.9.0 |
| 2026-11-29T21:24 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: walk: miner guide as a new miner follows  |
| 2026-11-29T21:24 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1445 from leadpoet/fi |
| 2026-11-29T21:24 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: build(sandbox): pin reliquary-sandbox ab6 |
| 2026-11-29T21:24 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: docs(attestation): record verified Intel- |
| 2026-11-29T21:24 | sn120 | RELEASE | sn120 released v2-live-cac896e4 |
| 2026-11-29T13:15 | sn25 | RELEASE | sn25 released v2026.11.28-1111314070 |
| 2026-11-29T13:15 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Support managed SAE submissions in the pu |
| 2026-11-29T13:15 | sn42 | RELEASE | sn42 released v0.6.29 |
| 2026-11-29T13:15 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.29: one change request per pa |
| 2026-11-29T13:15 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

