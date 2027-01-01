# Subnet watch — dashboard

_snapshot 2027-01-01T22:40:37Z · block 9852100 · run_status **ok**_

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
| New events this window | 2 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 3 | `█` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 2 | `█` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 8 | `██` |
| ≥0.99 dead | 33 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.2 | 100 | 171 | cpu-small | 7 | 23% |
| 2 | sn116 Carbon | 72.4 | 1,508 | 1,796 | rtx4090* | 5 | 34% |
| 3 | sn53 engy | 72.2 | 1,428 | 2,296 | rtx4090 | 7 | 41% |
| 4 | sn120 Affine | 69.9 | 716 | 1,299 | rtx4090* | 9 | 22% |
| 5 | sn3 Teutonic | 67.5 | 349 | 1,150 | rtx4090* | 8 | 35% |
| 6 | sn39 Kokoah | 67.2 | 320 | 839 | rtx4090* | 7 | 27% |
| 7 | sn67 Harnyx | 66.4 | 4.03 | 246 | cpu-small | 118 | 29% |
| 8 | sn56 Gradients | 64.5 | 970 | 1,888 | a100-80 | 5 | 32% |
| 9 | sn91 cascade | 64.5 | 143 | 394 | rtx4090* | 5 | 40% |
| 10 | sn35 TTedu | 62.4 | 1,025 | 1,830 | cpu-small | 8 | 26% |
| 11 | sn81 Reliquary | 60.8 | 46.43 | 60.17 | rtx4090* | 5 | 90% |
| 12 | sn32 ItsAI | 60.1 | 38.24 | 410 | rtx4090* | 5 | 45% |
| 13 | sn11 Stator | 57.7 | 18.44 | 52.52 | rtx4090* | 22 | 90% |
| 14 | sn5 Hone | 53.6 | 10.52 | 26.84 | rtx4090* | 246 | 1% |
| 15 | sn141 TensorArx | 53.1 | 3,454 | 4,907 | rtx4090* | 2 | 71% |
| 16 | sn114 bitts.io | 52.5 | 72.99 | 4,767 | cpu-small | 10 | 54% |
| 17 | sn102 ConnitoAI | 51.8 | 112 | 112 = | rtx4090* | 6 | 25% |
| 18 | sn107 Minos | 51.3 | 64.47 | 5,539 | cpu-small | 20 | 80% |
| 19 | sn92 REAX | 50.6 | 85.53 | 88.14 | rtx4090 | 8 | 91% |
| 20 | sn97 Ingot | 50.6 | 2.17 | 369 | rtx4090* | 21 | 34% |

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
| concentrated (30–60%) | 18 |
| dominated (60–90%) | 22 |
| captured (>90%) | 39 |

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
| 2027-01-01T22:41 | sn11 | SCORING_COMMIT | sn11 commit touches scoring: Rails v3: the miners' pool is 10% of the  |
| 2027-01-01T22:41 | sn83 | RELEASE | sn83 released v0.0.19 |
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

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

