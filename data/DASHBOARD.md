# Subnet watch — dashboard

_snapshot 2026-12-20T19:15:58Z · block 9765809 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 59 of 141

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 141 | everything on chain |
| Pays miners at all | 120 | `miner_burn` < 0.99 |
| Ranked | 120 | passed every gate |
| **Positive margin** | **59** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 92 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 21 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 112 | 212 | cpu-small | 8 | 22% |
| 2 | sn97 Ingot | 72.3 | 1,459 | 1,459 = | rtx4090* | 3 | 33% |
| 3 | sn116 Carbon | 70.9 | 971 | 1,333 | rtx4090* | 7 | 19% |
| 4 | sn3 Teutonic | 67.3 | 332 | 1,353 | rtx4090* | 5 | 50% |
| 5 | sn53 engy | 67.1 | 319 | 3,067 | rtx4090 | 9 | 57% |
| 6 | sn137 Prexon AI | 66.7 | 278 | 400 | rtx4090* | 4 | 70% |
| 7 | sn39 Kokoah | 65 | 165 | 846 | rtx4090* | 15 | 19% |
| 8 | sn67 Harnyx | 64.2 | 2.02 | 241 | cpu-small | 132 | 21% |
| 9 | sn2 DaniLabs | 63.6 | 110 | 120 | rtx4090* | 4 | 80% |
| 10 | sn107 Minos | 63.6 | 99.22 | 8,478 | cpu-small | 20 | 80% |
| 11 | sn35 TTedu | 62 | 917 | 1,298 | cpu-small | 10 | 25% |
| 12 | sn56 Gradients | 61.6 | 400 | 2,505 | a100-80 | 8 | 38% |
| 13 | sn108 ChipForge | 61.3 | 55.22 | 317 | rtx4090* | 4 | 50% |
| 14 | sn127 Zils | 59.4 | 30.81 | 38.61 | rtx4090 | 6 | 84% |
| 15 | sn82 Noah | 59.3 | 63.43 | 183 | rtx4090* | 79 | 4% |
| 16 | sn114 bitts.io | 58.6 | 342 | 527 | cpu-small | 9 | 34% |
| 17 | sn54 Yanez | 57.6 | 0.43 | 833 | a4000 | 146 | 50% |
| 18 | sn1 Apex | 56.3 | 429 | 485 | rtx4090* | 4 | 53% |
| 19 | sn135 Layer 1 | 55.1 | 8,145 | 13,054 | rtx4090* | 2 | 80% |
| 20 | sn23 Trishool | 54.8 | 1,523 | 1,523 = | cpu-small | 1 | 100% |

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
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 25 |
| captured (>90%) | 37 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 106 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-20T19:16 | sn28 | RELEASE | sn28 released v0.6.19-dev |
| 2026-12-20T19:16 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Add a Bedrock Runtime setup checklist for |
| 2026-12-20T19:16 | sn28 | README_TASK_DIFF | sn28 README task/scoring sections changed |
| 2026-12-20T19:16 | sn74 | BURN_DROP | sn74 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-20T19:16 | sn90 | RELEASE | sn90 released v1.7.1 |
| 2026-12-20T19:16 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: release(validator): v1.7.1: dashboard nam |
| 2026-12-20T14:54 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: Affine model compression task (# |
| 2026-12-20T14:54 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Pin both independently verified vault rec |
| 2026-12-20T14:54 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dual-Rail fees, miner side: signer gamma |
| 2026-12-20T14:54 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-20T08:39 | sn21 | RELEASE | sn21 released SN21 training data v9 (windows 2026-10-19 to 2026-11-01) |
| 2026-12-20T08:39 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2109 from leadpoet/cl |
| 2026-12-20T08:39 | sn129 | SCORING_COMMIT | sn129 commit touches scoring: Score pages by their components when the |
| 2026-12-20T02:26 | sn108 | BURN_DROP | sn108 burn fell 1.000 -> 0.519 - miners can earn again |
| 2026-12-19T23:36 | sn12 | RELEASE | sn12 released validator-staging-2026-12-19-50548791863-640-1: fix: acc |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

