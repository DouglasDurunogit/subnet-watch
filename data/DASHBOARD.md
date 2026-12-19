# Subnet watch — dashboard

_snapshot 2026-12-19T17:45:57Z · block 9758159 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 64 of 140

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 140 | everything on chain |
| Pays miners at all | 121 | `miner_burn` < 0.99 |
| Ranked | 121 | passed every gate |
| **Positive margin** | **64** | income beats machine cost |
| New events this window | 3 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 93 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 19 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 111 | 223 | cpu-small | 8 | 22% |
| 2 | sn35 TTedu | 74.2 | 1,268 | 2,283 | cpu-small | 11 | 24% |
| 3 | sn121 sundae_bar | 73.4 | 781 | 781 = | cpu-small | 2 | 50% |
| 4 | sn97 Ingot | 72.3 | 1,484 | 1,484 = | rtx4090* | 3 | 33% |
| 5 | sn3 Teutonic | 70.9 | 960 | 960 = | rtx4090* | 5 | 50% |
| 6 | sn116 Carbon | 70.8 | 947 | 2,543 | rtx4090* | 6 | 36% |
| 7 | sn120 Affine | 69.1 | 221 | 2,294 | cpu-small | 107 | 9% |
| 8 | sn137 Prexon AI | 67.4 | 344 | 494 | rtx4090* | 4 | 70% |
| 9 | sn53 engy | 67.3 | 335 | 8,087 | rtx4090 | 9 | 57% |
| 10 | sn39 Kokoah | 65.1 | 172 | 1,464 | rtx4090* | 14 | 28% |
| 11 | sn91 cascade | 64 | 123 | 460 | rtx4090* | 5 | 40% |
| 12 | sn107 Minos | 63.8 | 102 | 8,749 | cpu-small | 20 | 80% |
| 13 | sn67 Harnyx | 63.7 | 1.68 | 260 | cpu-small | 138 | 22% |
| 14 | sn56 Gradients | 61.7 | 414 | 2,587 | a100-80 | 8 | 38% |
| 15 | sn127 Zils | 59.6 | 32.23 | 40.32 | rtx4090 | 6 | 84% |
| 16 | sn82 Noah | 59 | 65.43 | 187 | rtx4090* | 79 | 4% |
| 17 | sn117 everyframe.studi | 59 | 28.14 | 146 | rtx4090* | 29 | 10% |
| 18 | sn114 bitts.io | 58.7 | 356 | 544 | cpu-small | 9 | 34% |
| 19 | sn54 Yanez | 57.1 | 0.38 | 861 | a4000 | 171 | 50% |
| 20 | sn1 Apex | 56.6 | 470 | 501 | rtx4090* | 4 | 53% |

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
| wide (<30%) | 30 |
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 24 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 105 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-19T17:46 | sn25 | RELEASE | sn25 released v2026.12.19-1128867900 |
| 2026-12-19T17:46 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2104 from leadpoet/cl |
| 2026-12-19T17:46 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Qwen4-35B-A3B on its own software stack,  |
| 2026-12-19T13:08 | sn61 | RELEASE | sn61 released 4.12.3 |
| 2026-12-19T13:08 | sn61 | SCORING_COMMIT | sn61 commit touches scoring: Merge remote-tracking branch 'origin/dev' |
| 2026-12-19T13:08 | sn90 | README_TASK_DIFF | sn90 README task/scoring sections changed |
| 2026-12-19T13:08 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Hub: accept DeepSeek 1214 miners reporti |
| 2026-12-19T07:01 | sn25 | RELEASE | sn25 released v2026.12.18-1128571400 |
| 2026-12-19T07:01 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge fix/sn-wallet-challenge-bound-1218: |
| 2026-12-19T07:01 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2102 from leadpoet/co |
| 2026-12-19T01:29 | sn25 | RELEASE | sn25 released v2026.12.18-1128403250 |
| 2026-12-19T01:29 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-19T01:29 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Validate customer parameters before disp |
| 2026-12-18T22:16 | sn28 | RELEASE | sn28 released v0.6.18 |
| 2026-12-18T22:16 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: feat(evaluation): cap each source file a |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

