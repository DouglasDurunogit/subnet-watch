# Subnet watch — dashboard

_snapshot 2026-12-31T20:03:08Z · block 9844112 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 50 of 146

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 146 | everything on chain |
| Pays miners at all | 112 | `miner_burn` < 0.99 |
| Ranked | 111 | passed every gate |
| **Positive margin** | **50** | income beats machine cost |
| New events this window | 3 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 88 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 34 | `███████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 109 | 181 | cpu-small | 7 | 22% |
| 2 | sn129 Microtensor | 75.7 | 1,555 | 1,555 = | cpu-small | 1 | 100% |
| 3 | sn53 engy | 71.4 | 1,119 | 2,409 | rtx4090 | 7 | 41% |
| 4 | sn67 Harnyx | 71 | 15.36 | 97.03 | cpu-small | 36 | 20% |
| 5 | sn116 Carbon | 69.4 | 619 | 3,478 | rtx4090* | 5 | 59% |
| 6 | sn120 Affine | 69.1 | 571 | 1,719 | rtx4090* | 9 | 26% |
| 7 | sn39 Kokoah | 67.8 | 381 | 937 | rtx4090* | 8 | 28% |
| 8 | sn3 Teutonic | 66.9 | 296 | 1,272 | rtx4090* | 8 | 36% |
| 9 | sn56 Gradients | 64.9 | 1,086 | 2,146 | a100-80 | 5 | 34% |
| 10 | sn91 cascade | 64.8 | 158 | 436 | rtx4090* | 5 | 40% |
| 11 | sn127 Zils | 59.7 | 33.49 | 61.29 | rtx4090 | 8 | 62% |
| 12 | sn2 DaniLabs | 59.2 | 28.70 | 67.10 | rtx4090* | 6 | 80% |
| 13 | sn35 TTedu | 56 | 156 | 156 = | cpu-small | 5 | 40% |
| 14 | sn1 Apex | 55.2 | 309 | 437 | rtx4090* | 4 | 57% |
| 15 | sn97 Ingot | 54.4 | 6.74 | 1,270 | rtx4090* | 21 | 34% |
| 16 | sn5 Hone | 54.1 | 11.80 | 29.02 | rtx4090* | 245 | 1% |
| 17 | sn141 TensorArx | 53.3 | 3,913 | 5,716 | rtx4090* | 2 | 73% |
| 18 | sn114 bitts.io | 52.7 | 77.47 | 5,065 | cpu-small | 10 | 54% |
| 19 | sn107 Minos | 51.6 | 69.30 | 5,947 | cpu-small | 20 | 80% |
| 20 | sn102 ConnitoAI | 51.4 | 99.29 | 99.29 = | rtx4090* | 7 | 25% |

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
| concentrated (30–60%) | 23 |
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
| 2026-12-31T20:03 | sn25 | README_TASK_DIFF | sn25 README task/scoring sections changed |
| 2026-12-31T20:03 | sn32 | SCORING_COMMIT | sn32 commit touches scoring: validator: pin the detector leaderboard's |
| 2026-12-31T20:03 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9270 - [P2] Validator: a failed delet |
| 2026-12-31T12:10 | sn26 | RELEASE | sn26 released Pocket 0.1.2 for macOS |
| 2026-12-31T12:10 | sn28 | RELEASE | sn28 released v0.6.25-dev |
| 2026-12-31T12:10 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Verify Chutes sek8s v1.6 workload-bound e |
| 2026-12-31T12:10 | sn51 | RELEASE | sn51 released executor-v1.242 |
| 2026-12-31T12:10 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9293 - Validator: the log of a slow i |
| 2026-12-31T12:10 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-31T12:10 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: fix(laneb): harden the judge-pod transpor |
| 2026-12-31T12:10 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Patch gateway, provider, registry and TL |
| 2026-12-31T03:55 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge the validator's repair for votes an |
| 2026-12-31T03:55 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: disguise real-data guard: the challenger  |
| 2026-12-31T03:55 | sn91 | README_TASK_DIFF | sn91 README task/scoring sections changed |
| 2026-12-30T23:37 | sn5 | SCORING_COMMIT | sn5 commit touches scoring: Do not score a round that no miner passed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

