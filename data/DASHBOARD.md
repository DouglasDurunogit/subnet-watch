# Subnet watch — dashboard

_snapshot 2026-12-17T03:26:33Z · block 9739461 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 62 of 139

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 139 | everything on chain |
| Pays miners at all | 120 | `miner_burn` < 0.99 |
| Ranked | 120 | passed every gate |
| **Positive margin** | **62** | income beats machine cost |
| New events this window | 8 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 8 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 10 | `███` |
| ≥0.99 dead | 19 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.3 | 102 | 186 | cpu-small | 8 | 21% |
| 2 | sn97 Ingot | 71.5 | 1,173 | 1,173 = | rtx4090* | 3 | 33% |
| 3 | sn3 Teutonic | 70.4 | 829 | 3,340 | rtx4090* | 5 | 50% |
| 4 | sn116 Carbon | 70.2 | 789 | 3,003 | rtx4090* | 6 | 42% |
| 5 | sn35 TTedu | 69.6 | 396 | 939 | cpu-small | 10 | 25% |
| 6 | sn114 bitts.io | 68.4 | 293 | 440 | cpu-small | 9 | 35% |
| 7 | sn1 Apex | 67.8 | 388 | 413 | rtx4090* | 4 | 54% |
| 8 | sn39 Kokoah | 67.6 | 365 | 788 | rtx4090* | 13 | 17% |
| 9 | sn53 engy | 66.7 | 283 | 2,733 | rtx4090 | 9 | 57% |
| 10 | sn131 Unidroid | 65.5 | 204 | 736 | rtx4090* | 4 | 70% |
| 11 | sn67 Harnyx | 65.1 | 2.64 | 208 | cpu-small | 120 | 19% |
| 12 | sn111 Claims | 64.6 | 150 | 545 | rtx4090* | 4 | 43% |
| 13 | sn120 Affine | 64.5 | 146 | 146 = | rtx4090* | 10 | 10% |
| 14 | sn107 Minos | 63.5 | 94.51 | 8,079 | cpu-small | 20 | 80% |
| 15 | sn2 DaniLabs | 62 | 67.34 | 112 | rtx4090* | 4 | 83% |
| 16 | sn121 sundae_bar | 61 | 690 | 690 = | cpu-small | 2 | 50% |
| 17 | sn56 Gradients | 60.8 | 318 | 2,355 | a100-80 | 8 | 40% |
| 18 | sn82 Noah | 58.6 | 61.08 | 174 | rtx4090* | 76 | 4% |
| 19 | sn15 ORO | 58.5 | 1.14 | 5,352 | cpu-small | 48 | 98% |
| 20 | sn127 Zils | 58.3 | 21.84 | 33.01 | rtx4090 | 7 | 81% |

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
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 23 |
| captured (>90%) | 37 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 105 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-17T03:26 | sn54 | SCORING_COMMIT | sn54 commit touches scoring: BioWallet Miner Setup |
| 2026-12-17T03:26 | sn54 | README_TASK_DIFF | sn54 README task/scoring sections changed |
| 2026-12-17T03:26 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-17T03:26 | sn71 | BURN_DROP | sn71 burn fell 1.000 -> 0.611 - miners can earn again |
| 2026-12-17T03:26 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Bind eight evaluation-only workflow roste |
| 2026-12-17T03:26 | sn76 | BURN_DROP | sn76 burn fell 0.996 -> 0.971 - miners can earn again |
| 2026-12-17T03:26 | sn111 | SCORING_COMMIT | sn111 commit touches scoring: Fix Qwen validator schema transport |
| 2026-12-17T03:26 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Verify signed DeepSeek assignments indep |
| 2026-12-16T23:25 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Merge pull request #7 from DaniLabsAI/dan/ |
| 2026-12-16T23:25 | sn24 | RELEASE | sn24 released ms.cpp v1.0.0 — Headless CLI (Apple Silicon M5/M6, RTX 5 |
| 2026-12-16T23:25 | sn25 | RELEASE | sn25 released v2026.12.16-1126618010 |
| 2026-12-16T23:25 | sn42 | RELEASE | sn42 released v0.6.57 |
| 2026-12-16T23:25 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.57: the reference miner sweep |
| 2026-12-16T23:25 | sn70 | RELEASE | sn70 released validator-v0.16.1 |
| 2026-12-16T23:25 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Pin staged single-turn domain evaluations |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

