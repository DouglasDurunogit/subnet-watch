# Subnet watch — dashboard

_snapshot 2026-12-29T08:14:33Z · block 9827302 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 54 of 145

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 145 | everything on chain |
| Pays miners at all | 115 | `miner_burn` < 0.99 |
| Ranked | 115 | passed every gate |
| **Positive margin** | **54** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 86 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 30 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 112 | 189 | cpu-small | 8 | 20% |
| 2 | sn35 TTedu | 72.8 | 655 | 655 = | cpu-small | 5 | 72% |
| 3 | sn116 Carbon | 71 | 1,009 | 2,798 | rtx4090* | 5 | 44% |
| 4 | sn67 Harnyx | 66.7 | 4.42 | 221 | cpu-small | 59 | 21% |
| 5 | sn39 Kokoah | 65.9 | 215 | 815 | rtx4090* | 12 | 20% |
| 6 | sn56 Gradients | 65.4 | 1,252 | 2,469 | a100-80 | 5 | 34% |
| 7 | sn91 cascade | 64.7 | 152 | 562 | rtx4090* | 5 | 40% |
| 8 | sn137 Prexon AI | 63.7 | 115 | 168 | rtx4090* | 4 | 70% |
| 9 | sn120 Affine | 63.4 | 104 | 957 | rtx4090* | 37 | 12% |
| 10 | sn107 Minos | 62.8 | 83.11 | 7,116 | cpu-small | 20 | 80% |
| 11 | sn3 Teutonic | 62.5 | 79.49 | 1,728 | rtx4090* | 11 | 42% |
| 12 | sn97 Ingot | 61.2 | 54.38 | 1,456 | rtx4090* | 18 | 34% |
| 13 | sn53 engy | 60.1 | 1,338 | 2,770 | rtx4090 | 6 | 50% |
| 14 | sn2 DaniLabs | 59.8 | 34.63 | 77.63 | rtx4090* | 6 | 80% |
| 15 | sn127 Zils | 58.9 | 25.92 | 67.63 | rtx4090 | 6 | 74% |
| 16 | sn28 SayGM | 56.8 | 16.45 | 744 | rtx4090* | 140 | 9% |
| 17 | sn1 Apex | 56.6 | 468 | 478 | rtx4090* | 4 | 54% |
| 18 | sn141 TensorArx | 54 | 5,050 | 5,353 | rtx4090* | 2 | 53% |
| 19 | sn11 TrajectoryRL | 53.6 | 192 | 503 | rtx4090* | 26 | 10% |
| 20 | sn114 bitts.io | 52.6 | 75.28 | 4,901 | cpu-small | 10 | 54% |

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
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-29T08:14 | sn51 | RELEASE | sn51 released executor-v1.239 |
| 2026-12-29T08:14 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9022 - [P4] Validator: a rented pod k |
| 2026-12-29T08:14 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-29T08:14 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Bind the 1315 evaluation to one original  |
| 2026-12-29T08:14 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: disguise scoring: pre-enforce fixes (dry- |
| 2026-12-29T08:14 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: SN120 sync: pooled z^2 miner weights wit |
| 2026-12-29T08:14 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Validate, normalize and moderate bounded |
| 2026-12-29T01:03 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: run-0007: token-level Fisher Gram-matrix j |
| 2026-12-29T01:03 | sn25 | RELEASE | sn25 released v2026.12.28-1136907510 |
| 2026-12-29T01:03 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge main: The validator's authenticatio |
| 2026-12-29T01:03 | sn28 | RELEASE | sn28 released v0.6.24 |
| 2026-12-29T01:03 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-29T01:03 | sn39 | SCORING_COMMIT | sn39 commit touches scoring: document the seven-day skill reward |
| 2026-12-29T01:03 | sn39 | README_TASK_DIFF | sn39 README task/scoring sections changed |
| 2026-12-29T01:03 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Explain how Gavin and Pranav verify Arena |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

