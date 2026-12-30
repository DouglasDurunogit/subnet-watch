# Subnet watch — dashboard

_snapshot 2026-12-30T10:35:27Z · block 9833943 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 53 of 146

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 146 | everything on chain |
| Pays miners at all | 114 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **53** | income beats machine cost |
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
| 1 | sn42 CADmind | 78.3 | 101 | 172 | cpu-small | 8 | 20% |
| 2 | sn35 TTedu | 74.1 | 971 | 1,378 | cpu-small | 8 | 31% |
| 3 | sn67 Harnyx | 71 | 15.36 | 171 | cpu-small | 35 | 18% |
| 4 | sn116 Carbon | 70.1 | 769 | 2,256 | rtx4090* | 6 | 38% |
| 5 | sn39 Kokoah | 68 | 412 | 875 | rtx4090* | 9 | 25% |
| 6 | sn56 Gradients | 65 | 1,101 | 2,175 | a100-80 | 5 | 34% |
| 7 | sn91 cascade | 64.9 | 165 | 453 | rtx4090* | 5 | 40% |
| 8 | sn120 Affine | 64.3 | 137 | 2,608 | rtx4090* | 14 | 38% |
| 9 | sn53 engy | 60.7 | 1,611 | 2,521 | rtx4090 | 6 | 50% |
| 10 | sn97 Ingot | 60.7 | 46.53 | 1,273 | rtx4090* | 18 | 34% |
| 11 | sn127 Zils | 59.5 | 31.04 | 57.22 | rtx4090 | 8 | 62% |
| 12 | sn2 DaniLabs | 59.2 | 28.81 | 47.24 | rtx4090* | 7 | 81% |
| 13 | sn3 Teutonic | 58.4 | 22.74 | 1,038 | rtx4090* | 16 | 28% |
| 14 | sn1 Apex | 55.9 | 380 | 418 | rtx4090* | 4 | 54% |
| 15 | sn28 SayGM | 55.1 | 10.33 | 1,212 | rtx4090* | 139 | 14% |
| 16 | sn141 TensorArx | 53.4 | 4,000 | 5,444 | rtx4090* | 2 | 68% |
| 17 | sn114 bitts.io | 52.8 | 79.05 | 5,137 | cpu-small | 10 | 54% |
| 18 | sn102 ConnitoAI | 52.1 | 125 | 125 = | rtx4090* | 6 | 25% |
| 19 | sn107 Minos | 51.8 | 73.56 | 6,308 | cpu-small | 20 | 80% |
| 20 | sn92 REAX | 51.2 | 101 | 101 = | rtx4090 | 8 | 90% |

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
| wide (<30%) | 23 |
| concentrated (30–60%) | 25 |
| dominated (60–90%) | 22 |
| captured (>90%) | 37 |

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
| 2026-12-29T22:28 | sn38 | SCORING_COMMIT | sn38 commit touches scoring: Run the validator with a certificate the  |
| 2026-12-29T22:28 | sn70 | BURN_DROP | sn70 burn fell 1.000 -> 0.834 - miners can earn again |
| 2026-12-29T22:28 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Register measured Finney runtime 604 and  |
| 2026-12-29T22:28 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

