# Subnet watch — dashboard

_snapshot 2026-12-31T12:10:33Z · block 9841749 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 50 of 146

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 146 | everything on chain |
| Pays miners at all | 113 | `miner_burn` < 0.99 |
| Ranked | 112 | passed every gate |
| **Positive margin** | **50** | income beats machine cost |
| New events this window | 8 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 4 | `█` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 33 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 112 | 183 | cpu-small | 7 | 22% |
| 2 | sn129 Microtensor | 75.8 | 1,610 | 1,610 = | cpu-small | 1 | 100% |
| 3 | sn53 engy | 71.4 | 1,141 | 2,456 | rtx4090 | 7 | 41% |
| 4 | sn67 Harnyx | 71.4 | 17.04 | 188 | cpu-small | 35 | 20% |
| 5 | sn120 Affine | 69.7 | 673 | 2,074 | rtx4090* | 9 | 31% |
| 6 | sn116 Carbon | 68.9 | 541 | 2,661 | rtx4090* | 7 | 47% |
| 7 | sn39 Kokoah | 67.9 | 393 | 966 | rtx4090* | 8 | 28% |
| 8 | sn56 Gradients | 64.9 | 1,097 | 2,167 | a100-80 | 5 | 34% |
| 9 | sn91 cascade | 64.9 | 162 | 447 | rtx4090* | 5 | 40% |
| 10 | sn3 Teutonic | 62 | 66.56 | 1,078 | rtx4090* | 11 | 31% |
| 11 | sn127 Zils | 59.8 | 34.48 | 62.95 | rtx4090 | 8 | 62% |
| 12 | sn2 DaniLabs | 59.1 | 28.07 | 70.53 | rtx4090* | 6 | 81% |
| 13 | sn35 TTedu | 56 | 154 | 154 = | cpu-small | 5 | 40% |
| 14 | sn1 Apex | 55.3 | 324 | 412 | rtx4090* | 4 | 58% |
| 15 | sn97 Ingot | 54.9 | 8.43 | 1,288 | rtx4090* | 20 | 34% |
| 16 | sn5 Hone | 54.5 | 12.14 | 29.27 | rtx4090* | 245 | 1% |
| 17 | sn141 TensorArx | 53.4 | 4,023 | 5,150 | rtx4090* | 2 | 64% |
| 18 | sn114 bitts.io | 52.8 | 79.44 | 5,182 | cpu-small | 10 | 54% |
| 19 | sn107 Minos | 51.7 | 71.37 | 6,133 | cpu-small | 20 | 80% |
| 20 | sn102 ConnitoAI | 51.5 | 102 | 102 = | rtx4090* | 7 | 25% |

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
| wide (<30%) | 24 |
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
| 2026-12-30T23:37 | sn6 | README_TASK_DIFF | sn6 README task/scoring sections changed |
| 2026-12-30T23:37 | sn53 | SCORING_COMMIT | sn53 commit touches scoring: Merge pull request #79 from hanlinai/perf |
| 2026-12-30T23:37 | sn76 | BURN_DROP | sn76 burn fell 0.999 -> 0.655 - miners can earn again |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

