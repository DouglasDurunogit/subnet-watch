# Subnet watch — dashboard

_snapshot 2026-12-23T15:14:35Z · block 9786202 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 57 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **57** | income beats machine cost |
| New events this window | 12 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 87 | `████████████████████████████` |
| 0–0.2 | 8 | `███` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 11 | `████` |
| ≥0.99 dead | 23 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 110 | 191 | cpu-small | 7 | 21% |
| 2 | sn53 engy | 72.9 | 1,751 | 6,680 | rtx4090 | 6 | 50% |
| 3 | sn121 sundae_bar | 72.9 | 675 | 675 = | cpu-small | 2 | 50% |
| 4 | sn116 Carbon | 68.7 | 495 | 1,408 | rtx4090* | 9 | 24% |
| 5 | sn39 Kokoah | 66.3 | 242 | 896 | rtx4090* | 12 | 21% |
| 6 | sn137 Prexon AI | 66.2 | 241 | 348 | rtx4090* | 4 | 70% |
| 7 | sn67 Harnyx | 64.2 | 1.92 | 99.73 | cpu-small | 133 | 10% |
| 8 | sn91 cascade | 63.9 | 122 | 456 | rtx4090* | 5 | 40% |
| 9 | sn3 Teutonic | 63.4 | 102 | 594 | rtx4090* | 16 | 17% |
| 10 | sn107 Minos | 63.2 | 88.47 | 7,569 | cpu-small | 20 | 80% |
| 11 | sn35 TTedu | 62.1 | 931 | 1,573 | cpu-small | 9 | 27% |
| 12 | sn2 DaniLabs | 62.1 | 70.30 | 82.93 | rtx4090* | 5 | 81% |
| 13 | sn56 Gradients | 61.3 | 366 | 2,593 | a100-80 | 10 | 38% |
| 14 | sn111 Claims | 57.7 | 18.49 | 85.31 | rtx4090* | 4 | 89% |
| 15 | sn97 Ingot | 56.8 | 510 | 1,418 | rtx4090* | 6 | 34% |
| 16 | sn114 bitts.io | 56.6 | 206 | 4,294 | cpu-small | 10 | 54% |
| 17 | sn120 Affine | 56.1 | 4,815 | 4,815 = | cpu-small | 1 | 100% |
| 18 | sn1 Apex | 56 | 397 | 417 | rtx4090* | 4 | 56% |
| 19 | sn82 Noah | 55.3 | 51.04 | 215 | rtx4090* | 79 | 5% |
| 20 | sn23 Trishool | 54.6 | 1,427 | 1,427 = | cpu-small | 1 | 100% |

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
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 21 |
| captured (>90%) | 39 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 107 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-23T15:15 | sn38 | SCORING_COMMIT | sn38 commit touches scoring: Run the validator on a CPU TEE (#33) |
| 2026-12-23T15:15 | sn42 | RELEASE | sn42 released v0.6.66 |
| 2026-12-23T15:15 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.66: the reference miner write |
| 2026-12-23T15:15 | sn51 | RELEASE | sn51 released miner-v1.013 |
| 2026-12-23T15:15 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-6394 - [P4] Validator: one helper-rec |
| 2026-12-23T15:15 | sn71 | BURN_DROP | sn71 burn fell 1.000 -> 0.880 - miners can earn again |
| 2026-12-23T15:15 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Continue five linked Haiku evaluations on |
| 2026-12-23T15:15 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(docker): keep the tasksets' OpenTelem |
| 2026-12-23T15:15 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Document current king fetch, signed URL  |
| 2026-12-23T15:15 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: fix(evaluation): read a measurement's st |
| 2026-12-23T15:15 | sn137 | README_TASK_DIFF | sn137 README task/scoring sections changed |
| 2026-12-23T15:15 | sn142 | README_TASK_DIFF | sn142 README task/scoring sections changed |
| 2026-12-23T07:36 | sn25 | RELEASE | sn25 released v2026.12.22-1131888770 |
| 2026-12-23T07:36 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: miner: the systemd unit test clears the T |
| 2026-12-23T07:36 | sn51 | RELEASE | sn51 released executor-v1.227 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

