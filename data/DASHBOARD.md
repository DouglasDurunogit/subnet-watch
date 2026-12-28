# Subnet watch — dashboard

_snapshot 2026-12-28T00:06:41Z · block 9817662 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 50 of 145

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 145 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **50** | income beats machine cost |
| New events this window | 8 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 92 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 7 | `██` |
| 0.8–0.99 | 5 | `██` |
| ≥0.99 dead | 29 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.8 | 115 | 181 | cpu-small | 8 | 18% |
| 2 | sn35 TTedu | 71 | 382 | 382 = | cpu-small | 8 | 68% |
| 3 | sn116 Carbon | 70.4 | 844 | 3,174 | rtx4090* | 7 | 44% |
| 4 | sn67 Harnyx | 69.1 | 9.14 | 338 | cpu-small | 61 | 31% |
| 5 | sn91 cascade | 66.3 | 245 | 468 | rtx4090* | 5 | 40% |
| 6 | sn56 Gradients | 65.5 | 1,312 | 2,586 | a100-80 | 5 | 34% |
| 7 | sn137 Prexon AI | 64.7 | 155 | 225 | rtx4090* | 4 | 70% |
| 8 | sn107 Minos | 63 | 87.06 | 7,450 | cpu-small | 20 | 80% |
| 9 | sn53 engy | 60.3 | 1,429 | 2,958 | rtx4090 | 6 | 50% |
| 10 | sn127 Zils | 58.7 | 24.76 | 43.31 | rtx4090 | 7 | 80% |
| 11 | sn39 Kokoah | 55.2 | 316 | 1,431 | rtx4090* | 10 | 32% |
| 12 | sn23 Trishool | 54.7 | 1,506 | 1,506 = | cpu-small | 1 | 100% |
| 13 | sn141 TensorArx | 54.5 | 6,261 | 7,635 | rtx4090* | 2 | 61% |
| 14 | sn1 Apex | 54.5 | 249 | 497 | rtx4090* | 4 | 62% |
| 15 | sn34 Yugos | 53.7 | 4,628 | 4,628 = | rtx4090* | 2 | 84% |
| 16 | sn11 TrajectoryRL | 53.7 | 201 | 525 | rtx4090* | 26 | 10% |
| 17 | sn120 Affine | 53.5 | 4,233 | 5,525 | rtx4090* | 2 | 65% |
| 18 | sn135 Layer 1 | 53 | 3,392 | 3,392 = | rtx4090* | 2 | 77% |
| 19 | sn82 Noah | 52.4 | 48.85 | 159 | rtx4090* | 80 | 4% |
| 20 | sn114 bitts.io | 52.3 | 69.08 | 4,782 | cpu-small | 10 | 54% |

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
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 23 |
| captured (>90%) | 37 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 110 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-28T00:07 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3 Run 6: resume epochs stuck in evaluati |
| 2026-12-28T00:07 | sn25 | RELEASE | sn25 released v2026.12.27-1136121590 |
| 2026-12-28T00:07 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2389 from leadpoet/co |
| 2026-12-28T00:07 | sn71 | README_TASK_DIFF | sn71 README task/scoring sections changed |
| 2026-12-28T00:07 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: docs(subnet): shorten the tokenomics page |
| 2026-12-28T00:07 | sn90 | README_TASK_DIFF | sn90 README task/scoring sections changed |
| 2026-12-28T00:07 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Diversify Qwen3.8 verifier pairs and req |
| 2026-12-28T00:07 | sn142 | SCORING_COMMIT | sn142 commit touches scoring: fix(scoring): enforce clinical_overtake_ |
| 2026-12-27T20:08 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3 Run 6: restore full validator.py with  |
| 2026-12-27T20:08 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify every Arena participant at the cha |
| 2026-12-27T20:08 | sn76 | RELEASE | sn76 released ormas-subnet v0.0.8 |
| 2026-12-27T20:08 | sn76 | SCORING_COMMIT | sn76 commit touches scoring: release: v0.0.8 — sync 2026-12-27.1 (sha2 |
| 2026-12-27T20:08 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: feat(market): the cheapest miners that fi |
| 2026-12-27T20:08 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Show projected training rewards per day  |
| 2026-12-27T20:08 | sn120 | README_TASK_DIFF | sn120 README task/scoring sections changed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

