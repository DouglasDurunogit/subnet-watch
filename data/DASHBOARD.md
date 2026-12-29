# Subnet watch — dashboard

_snapshot 2026-12-29T16:41:41Z · block 9829837 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 52 of 145

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 145 | everything on chain |
| Pays miners at all | 114 | `miner_burn` < 0.99 |
| Ranked | 114 | passed every gate |
| **Positive margin** | **52** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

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
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 31 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 109 | 191 | cpu-small | 8 | 20% |
| 2 | sn35 TTedu | 74 | 949 | 1,346 | cpu-small | 6 | 63% |
| 3 | sn120 Affine | 71.3 | 1,106 | 3,020 | rtx4090* | 7 | 39% |
| 4 | sn116 Carbon | 70.5 | 859 | 2,422 | rtx4090* | 6 | 38% |
| 5 | sn67 Harnyx | 66.6 | 4.33 | 217 | cpu-small | 61 | 21% |
| 6 | sn39 Kokoah | 65.8 | 214 | 810 | rtx4090* | 12 | 20% |
| 7 | sn56 Gradients | 65.4 | 1,240 | 2,445 | a100-80 | 5 | 34% |
| 8 | sn91 cascade | 65.4 | 190 | 519 | rtx4090* | 5 | 40% |
| 9 | sn137 Prexon AI | 63.5 | 108 | 158 | rtx4090* | 4 | 70% |
| 10 | sn53 engy | 61.9 | 2,275 | 8,175 | rtx4090 | 6 | 50% |
| 11 | sn97 Ingot | 60.8 | 54.47 | 1,458 | rtx4090* | 18 | 34% |
| 12 | sn3 Teutonic | 60.1 | 38.06 | 2,112 | rtx4090* | 10 | 52% |
| 13 | sn127 Zils | 60 | 36.52 | 66.35 | rtx4090 | 8 | 62% |
| 14 | sn2 DaniLabs | 59.7 | 33.02 | 72.01 | rtx4090* | 6 | 80% |
| 15 | sn1 Apex | 56.5 | 458 | 464 | rtx4090* | 4 | 54% |
| 16 | sn11 TrajectoryRL | 53.9 | 209 | 545 | rtx4090* | 26 | 10% |
| 17 | sn141 TensorArx | 53.8 | 4,759 | 5,045 | rtx4090* | 2 | 53% |
| 18 | sn28 SayGM | 53.5 | 7.20 | 4,233 | rtx4090* | 137 | 45% |
| 19 | sn114 bitts.io | 53.2 | 87.89 | 5,705 | cpu-small | 10 | 54% |
| 20 | sn107 Minos | 52.3 | 83.41 | 7,142 | cpu-small | 20 | 80% |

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
| dominated (60–90%) | 20 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 108 |
| README keywords (GUESS) | 15 |
| min_compute.yml (curated) | 14 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-29T16:42 | sn25 | RELEASE | sn25 released v2026.12.29-1137533580 |
| 2026-12-29T16:42 | sn51 | RELEASE | sn51 released executor-v1.240 |
| 2026-12-29T16:42 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: VerifyX: a shorter wait for the speed tes |
| 2026-12-29T16:42 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: Affine task IFEval and 15-point  |
| 2026-12-29T16:42 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-29T16:42 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Fold Live tables and compare settled min |
| 2026-12-29T08:14 | sn51 | RELEASE | sn51 released executor-v1.239 |
| 2026-12-29T08:14 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9022 - [P4] Validator: a rented pod k |
| 2026-12-29T08:14 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-29T08:14 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Bind the 1315 evaluation to one original  |
| 2026-12-29T08:14 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: disguise scoring: pre-enforce fixes (dry- |
| 2026-12-29T08:14 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: SN120 sync: pooled z^2 miner weights wit |
| 2026-12-29T08:14 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Validate, normalize and moderate bounded |
| 2026-12-29T01:03 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: run-0007: token-level Fisher Gram-matrix j |
| 2026-12-29T01:03 | sn25 | RELEASE | sn25 released v2026.12.28-1136907510 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

