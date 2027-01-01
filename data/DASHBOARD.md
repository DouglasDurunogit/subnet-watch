# Subnet watch — dashboard

_snapshot 2027-01-01T16:56:45Z · block 9850381 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 49 of 147

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 147 | everything on chain |
| Pays miners at all | 114 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **49** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 3 | `█` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 33 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.5 | 107 | 190 | cpu-small | 7 | 24% |
| 2 | sn116 Carbon | 72.6 | 1,602 | 1,810 | rtx4090* | 5 | 32% |
| 3 | sn53 engy | 72.3 | 1,470 | 2,364 | rtx4090 | 7 | 41% |
| 4 | sn120 Affine | 68.3 | 441 | 1,369 | rtx4090* | 9 | 22% |
| 5 | sn39 Kokoah | 67.4 | 340 | 891 | rtx4090* | 7 | 27% |
| 6 | sn3 Teutonic | 66.8 | 283 | 1,151 | rtx4090* | 8 | 33% |
| 7 | sn11 TrajectoryRL | 66.5 | 260 | 602 | rtx4090* | 21 | 12% |
| 8 | sn67 Harnyx | 66.4 | 4.09 | 203 | cpu-small | 111 | 23% |
| 9 | sn56 Gradients | 64.7 | 1,025 | 1,993 | a100-80 | 5 | 32% |
| 10 | sn91 cascade | 64.7 | 151 | 418 | rtx4090* | 5 | 40% |
| 11 | sn35 TTedu | 61.2 | 729 | 1,301 | cpu-small | 7 | 43% |
| 12 | sn32 ItsAI | 60.3 | 40.82 | 433 | rtx4090* | 5 | 45% |
| 13 | sn1 Apex | 54.6 | 263 | 428 | rtx4090* | 4 | 59% |
| 14 | sn102 ConnitoAI | 53.8 | 205 | 205 = | rtx4090* | 4 | 25% |
| 15 | sn5 Hone | 53.8 | 11.56 | 28.63 | rtx4090* | 246 | 1% |
| 16 | sn141 TensorArx | 53.2 | 3,648 | 4,306 | rtx4090* | 2 | 59% |
| 17 | sn114 bitts.io | 52.7 | 76.46 | 4,990 | cpu-small | 10 | 54% |
| 18 | sn107 Minos | 51.5 | 68.13 | 5,849 | cpu-small | 20 | 80% |
| 19 | sn97 Ingot | 51.4 | 2.74 | 390 | rtx4090* | 21 | 34% |
| 20 | sn92 REAX | 50.8 | 90.64 | 93.39 | rtx4090 | 8 | 91% |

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
| wide (<30%) | 26 |
| concentrated (30–60%) | 21 |
| dominated (60–90%) | 21 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 110 |
| README keywords (GUESS) | 15 |
| min_compute.yml (curated) | 14 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2027-01-01T16:57 | sn11 | RELEASE | sn11 released v1.1.0 |
| 2027-01-01T16:57 | sn11 | SCORING_COMMIT | sn11 commit touches scoring: Validator v1.1.0: accepts rails v3 (the m |
| 2027-01-01T16:57 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: classification task in text roun |
| 2027-01-01T16:57 | sn83 | RELEASE | sn83 released v0.0.18 |
| 2027-01-01T16:57 | sn142 | SCORING_COMMIT | sn142 commit touches scoring: feat(sdk): retrain reference miner proto |
| 2027-01-01T16:57 | sn147 | NEW_SUBNET | NEW SUBNET sn147 "glagolitic_ljudije" first seen |
| 2027-01-01T08:43 | sn70 | RELEASE | sn70 released validator-v0.17.4 |
| 2027-01-01T08:43 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: fix(integrity): signed / miner-visible in |
| 2027-01-01T01:21 | sn25 | RELEASE | sn25 released v2026.12.31-1139544630 |
| 2027-01-01T01:21 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: 0.17.3: v6 validators load a polluted bac |
| 2027-01-01T01:21 | sn136 | BURN_DROP | sn136 burn fell 0.992 -> 0.988 - miners can earn again |
| 2026-12-31T20:03 | sn25 | README_TASK_DIFF | sn25 README task/scoring sections changed |
| 2026-12-31T20:03 | sn32 | SCORING_COMMIT | sn32 commit touches scoring: validator: pin the detector leaderboard's |
| 2026-12-31T20:03 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9270 - [P2] Validator: a failed delet |
| 2026-12-31T12:10 | sn26 | RELEASE | sn26 released Pocket 0.1.2 for macOS |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

