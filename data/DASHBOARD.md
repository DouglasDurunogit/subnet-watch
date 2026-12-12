# Subnet watch — dashboard

_snapshot 2026-12-12T05:46:43Z · block 9704178 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 67 of 137

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 137 | everything on chain |
| Pays miners at all | 120 | `miner_burn` < 0.99 |
| Ranked | 120 | passed every gate |
| **Positive margin** | **67** | income beats machine cost |
| New events this window | 18 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 86 | `████████████████████████████` |
| 0–0.2 | 9 | `███` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 7 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 17 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 77.9 | 92.26 | 186 | cpu-small | 8 | 23% |
| 2 | sn3 Teutonic | 73.2 | 1,937 | 3,234 | rtx4090* | 3 | 50% |
| 3 | sn116 Carbon | 72.8 | 1,728 | 3,465 | rtx4090* | 3 | 50% |
| 4 | sn120 Affine | 72.5 | 1,570 | 1,570 = | rtx4090* | 10 | 10% |
| 5 | sn53 engy | 69.6 | 657 | 4,108 | rtx4090 | 12 | 29% |
| 6 | sn1 Apex | 68.1 | 416 | 417 | rtx4090* | 4 | 52% |
| 7 | sn39 Kokoah | 64.9 | 163 | 1,132 | rtx4090* | 15 | 29% |
| 8 | sn67 Harnyx | 63 | 1.15 | 355 | cpu-small | 121 | 35% |
| 9 | sn107 Minos | 62.8 | 80.52 | 6,897 | cpu-small | 20 | 80% |
| 10 | sn56 Gradients | 61.4 | 376 | 2,298 | a100-80 | 8 | 40% |
| 11 | sn15 ORO | 60.5 | 1.55 | 3.48 | cpu-small | 55 | 98% |
| 12 | sn7 Tensorader | 60.2 | 39.70 | 122 | rtx4090* | 21 | 11% |
| 13 | sn82 Noah | 59.6 | 52.01 | 211 | rtx4090* | 80 | 4% |
| 14 | sn28 SayGM | 57.5 | 19.39 | 823 | rtx4090* | 130 | 29% |
| 15 | sn76 Ormas | 57.3 | 15.77 | 15.93 | rtx4090* | 4 | 94% |
| 16 | sn4 Targon | 56.6 | 15,519 | 15,519 = | rtx4090* | 4 | 69% |
| 17 | sn127 Zils | 56.5 | 12.15 | 25.75 | rtx4090 | 7 | 84% |
| 18 | sn117 everyframe.studi | 56.4 | 12.69 | 98.31 | rtx4090* | 28 | 48% |
| 19 | sn92 REAX | 55.6 | 14.52 | 298 | rtx4090 | 122 | 29% |
| 20 | sn135 Layer 1 | 55.4 | 9,231 | 16,942 | rtx4090* | 2 | 92% |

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
| wide (<30%) | 34 |
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 21 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 103 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-12T05:47 | sn1 | RELEASE | sn1 released v4.8.2 |
| 2026-12-12T05:47 | sn15 | RELEASE | sn15 released v3.0.12: feat(validator): cost cutoff on by default (COS |
| 2026-12-12T05:47 | sn15 | SCORING_COMMIT | sn15 commit touches scoring: feat(validator): cost cutoff on by defaul |
| 2026-12-12T05:47 | sn25 | RELEASE | sn25 released v2026.12.11-1122102120 |
| 2026-12-12T05:47 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Merge pull request #7 from Komms-protocol |
| 2026-12-12T05:47 | sn28 | RELEASE | sn28 released v0.6.12-dev |
| 2026-12-12T05:47 | sn32 | SCORING_COMMIT | sn32 commit touches scoring: humanizer/: sync with the evaluator (Cher |
| 2026-12-12T05:47 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-12T05:47 | sn39 | SCORING_COMMIT | sn39 commit touches scoring: document modify and trading from a miner' |
| 2026-12-12T05:47 | sn42 | RELEASE | sn42 released v0.6.47 |
| 2026-12-12T05:47 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7998 - Validator: a reboot goes on wh |
| 2026-12-12T05:47 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(orders): one engine dtype per miner;  |
| 2026-12-12T05:47 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Preserve applied weights after miner regi |
| 2026-12-12T05:47 | sn82 | README_TASK_DIFF | sn82 README task/scoring sections changed |
| 2026-12-12T05:47 | sn92 | RELEASE | sn92 released REAX Yardstick — unresolved paired rank-direction summar |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

