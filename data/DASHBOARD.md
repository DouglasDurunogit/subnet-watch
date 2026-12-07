# Subnet watch — dashboard

_snapshot 2026-12-07T16:24:39Z · block 9671372 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 58 of 134

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 134 | everything on chain |
| Pays miners at all | 112 | `miner_burn` < 0.99 |
| Ranked | 112 | passed every gate |
| **Positive margin** | **58** | income beats machine cost |
| New events this window | 16 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 78 | `████████████████████████████` |
| 0–0.2 | 8 | `███` |
| 0.2–0.4 | 7 | `███` |
| 0.4–0.6 | 4 | `█` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 22 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 79.4 | 134 | 219 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 79.1 | 124 | 149 | cpu-small | 8 | 16% |
| 3 | sn35 TTedu | 77.5 | 2,648 | 4,297 | cpu-small | 6 | 34% |
| 4 | sn3 Teutonic | 72.1 | 1,393 | 2,793 | rtx4090* | 4 | 40% |
| 5 | sn14 Cacheon | 70.1 | 753 | 1,058 | rtx4090* | 5 | 28% |
| 6 | sn1 Apex | 68.1 | 426 | 429 | rtx4090* | 4 | 55% |
| 7 | sn39 Kokoah | 66.6 | 270 | 1,031 | rtx4090* | 11 | 33% |
| 8 | sn67 Harnyx | 66 | 3.64 | 3.64 = | cpu-small | 208 | 0% |
| 9 | sn111 Claims | 64.9 | 160 | 582 | rtx4090* | 4 | 43% |
| 10 | sn107 Minos | 62.1 | 70.22 | 6,025 | cpu-small | 20 | 80% |
| 11 | sn116 Carbon | 61.6 | 2,112 | 2,112 = | rtx4090* | 5 | 25% |
| 12 | sn98 NeverPlayAlone | 60.2 | 542 | 542 = | cpu-small | 1 | 100% |
| 13 | sn53 engy | 58.5 | 841 | 3,369 | rtx4090 | 8 | 39% |
| 14 | sn28 SayGM | 58.4 | 25.30 | 456 | rtx4090* | 120 | 25% |
| 15 | sn127 Zils | 57.2 | 15.40 | 31.17 | rtx4090 | 7 | 84% |
| 16 | sn4 Targon | 56.7 | 15,992 | 15,992 = | rtx4090* | 2 | 68% |
| 17 | sn11 TrajectoryRL | 56.5 | 458 | 1,537 | rtx4090* | 7 | 36% |
| 18 | sn120 Affine | 55.1 | 8,326 | 8,326 = | rtx4090* | 2 | 50% |
| 19 | sn76 Ormas | 53.7 | 4.75 | 17.81 | rtx4090* | 5 | 95% |
| 20 | sn38 ChronoLLM | 52.1 | 55.61 | 206 | cpu-small | 7 | 52% |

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
| concentrated (30–60%) | 30 |
| dominated (60–90%) | 21 |
| captured (>90%) | 31 |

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
| 2026-12-07T16:25 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Add support for coldkeys in evaluation dis |
| 2026-12-07T16:25 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: validators burn mining emission for mining |
| 2026-12-07T16:25 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Notice of December 7: the epoch 8 late-bi |
| 2026-12-07T16:25 | sn42 | RELEASE | sn42 released v0.6.42 |
| 2026-12-07T16:25 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.41: a miner asks for the verd |
| 2026-12-07T16:25 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |
| 2026-12-07T16:25 | sn51 | RELEASE | sn51 released validator-v2026.12.07 |
| 2026-12-07T16:25 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: Validator: unattended Sysbox upgrade on h |
| 2026-12-07T16:25 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Add preference and distillation tasks to  |
| 2026-12-07T16:25 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-07T16:25 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Backfill verified Inkling correction arch |
| 2026-12-07T16:25 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #705 from reliquadotai |
| 2026-12-07T16:25 | sn92 | RELEASE | sn92 released Yardstick near-top ranking Kit (7 December reporting upd |
| 2026-12-07T16:25 | sn94 | SCORING_COMMIT | sn94 commit touches scoring: Fail closed in CVM hardware attestation v |
| 2026-12-07T16:25 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Exclude delayed self-traffic rewards and |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

