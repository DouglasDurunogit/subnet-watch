# Subnet watch — dashboard

_snapshot 2026-12-30T18:07:22Z · block 9836334 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 49 of 146

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 146 | everything on chain |
| Pays miners at all | 114 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **49** | income beats machine cost |
| New events this window | 4 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 32 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.1 | 96.86 | 166 | cpu-small | 8 | 20% |
| 2 | sn35 TTedu | 74 | 946 | 1,342 | cpu-small | 8 | 31% |
| 3 | sn67 Harnyx | 70.9 | 14.91 | 167 | cpu-small | 35 | 18% |
| 4 | sn116 Carbon | 70 | 730 | 2,141 | rtx4090* | 6 | 38% |
| 5 | sn39 Kokoah | 68 | 402 | 853 | rtx4090* | 9 | 25% |
| 6 | sn91 cascade | 65.4 | 190 | 455 | rtx4090* | 5 | 42% |
| 7 | sn56 Gradients | 64.9 | 1,072 | 2,119 | a100-80 | 5 | 34% |
| 8 | sn120 Affine | 64.3 | 134 | 2,544 | rtx4090* | 14 | 38% |
| 9 | sn53 engy | 60.4 | 1,492 | 2,335 | rtx4090 | 6 | 50% |
| 10 | sn127 Zils | 59.4 | 30.88 | 56.95 | rtx4090 | 8 | 62% |
| 11 | sn2 DaniLabs | 59.3 | 29.33 | 36.91 | rtx4090* | 7 | 80% |
| 12 | sn3 Teutonic | 58.2 | 21.35 | 991 | rtx4090* | 16 | 28% |
| 13 | sn1 Apex | 55.8 | 369 | 406 | rtx4090* | 4 | 54% |
| 14 | sn97 Ingot | 54.7 | 8.18 | 1,265 | rtx4090* | 20 | 34% |
| 15 | sn141 TensorArx | 53.3 | 3,896 | 5,614 | rtx4090* | 2 | 72% |
| 16 | sn114 bitts.io | 52.6 | 75.96 | 4,997 | cpu-small | 10 | 54% |
| 17 | sn102 ConnitoAI | 51.9 | 117 | 117 = | rtx4090* | 6 | 25% |
| 18 | sn107 Minos | 51.7 | 71.21 | 6,095 | cpu-small | 20 | 80% |
| 19 | sn92 REAX | 51 | 93.62 | 93.62 = | rtx4090 | 8 | 90% |
| 20 | sn108 ChipForge | 50.5 | 77.11 | 161 | rtx4090* | 4 | 58% |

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
| wide (<30%) | 22 |
| concentrated (30–60%) | 25 |
| dominated (60–90%) | 21 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 109 |
| README keywords (GUESS) | 15 |
| min_compute.yml (curated) | 14 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-30T18:07 | sn25 | RELEASE | sn25 released v2026.12.30-1138333630 |
| 2026-12-30T18:07 | sn42 | RELEASE | sn42 released v0.6.70 |
| 2026-12-30T18:07 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: validator: chain calls on their own threa |
| 2026-12-30T18:07 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9244 - [P2] Validator: command output |
| 2026-12-30T10:35 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9019 - [P1] Validator keeps the last  |
| 2026-12-30T10:35 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Log eval progress and running scores for  |
| 2026-12-30T10:35 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-30T10:35 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: lane B: memory-bounded reply scoring + re |
| 2026-12-30T02:57 | sn25 | RELEASE | sn25 released v2026.12.29-1137904310 |
| 2026-12-30T02:57 | sn51 | RELEASE | sn51 released executor-v1.241 |
| 2026-12-30T02:57 | sn70 | RELEASE | sn70 released validator-v0.17.3 |
| 2026-12-30T02:57 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: 0.17.3: validators approve relay image 4  |
| 2026-12-30T02:57 | sn76 | BURN_DROP | sn76 burn fell 1.000 -> 0.859 - miners can earn again |
| 2026-12-30T02:57 | sn91 | README_TASK_DIFF | sn91 README task/scoring sections changed |
| 2026-12-30T02:57 | sn146 | NEW_SUBNET | NEW SUBNET sn146 "glagolitic_kako" first seen |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

