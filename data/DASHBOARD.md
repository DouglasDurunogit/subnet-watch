# Subnet watch — dashboard

_snapshot 2026-12-16T06:02:57Z · block 9733054 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 63 of 139

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 139 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **63** | income beats machine cost |
| New events this window | 26 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 23 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 77.9 | 92.88 | 199 | cpu-small | 8 | 24% |
| 2 | sn35 TTedu | 72.6 | 833 | 2,861 | cpu-small | 11 | 24% |
| 3 | sn97 Ingot | 71.4 | 1,132 | 1,132 = | rtx4090* | 3 | 33% |
| 4 | sn3 Teutonic | 70.3 | 823 | 3,318 | rtx4090* | 5 | 50% |
| 5 | sn116 Carbon | 69.6 | 660 | 2,158 | rtx4090* | 8 | 34% |
| 6 | sn114 bitts.io | 69.6 | 397 | 2,041 | cpu-small | 9 | 35% |
| 7 | sn53 engy | 69.4 | 627 | 3,919 | rtx4090 | 12 | 29% |
| 8 | sn1 Apex | 67.9 | 398 | 422 | rtx4090* | 4 | 52% |
| 9 | sn39 Kokoah | 67.4 | 338 | 730 | rtx4090* | 13 | 17% |
| 10 | sn111 Claims | 64.6 | 148 | 539 | rtx4090* | 4 | 43% |
| 11 | sn120 Affine | 64.3 | 143 | 143 = | rtx4090* | 10 | 10% |
| 12 | sn107 Minos | 63.2 | 88.69 | 7,587 | cpu-small | 20 | 80% |
| 13 | sn67 Harnyx | 62.8 | 1.20 | 272 | cpu-small | 134 | 24% |
| 14 | sn56 Gradients | 61.4 | 380 | 2,324 | a100-80 | 8 | 40% |
| 15 | sn121 sundae_bar | 61.1 | 695 | 695 = | cpu-small | 2 | 50% |
| 16 | sn127 Zils | 58.9 | 25.79 | 34.29 | rtx4090 | 8 | 76% |
| 17 | sn117 everyframe.studi | 56.4 | 12.49 | 109 | rtx4090* | 25 | 42% |
| 18 | sn14 Cacheon | 55.6 | 353 | 599 | rtx4090* | 5 | 74% |
| 19 | sn61 RedTeam | 55.1 | 8.91 | 11.57 | rtx4090* | 133 | 1% |
| 20 | sn82 Noah | 54.9 | 35.93 | 218 | rtx4090* | 78 | 5% |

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
| wide (<30%) | 31 |
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 20 |
| captured (>90%) | 35 |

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
| 2026-12-16T06:03 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Reconcile validator worker and signer with |
| 2026-12-16T06:03 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Verify proxied channel receipts and add -- |
| 2026-12-16T06:03 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: validator auto-update |
| 2026-12-16T06:03 | sn12 | RELEASE | sn12 released validator-staging-2026-12-15-49640724019-639-1: fix: mor |
| 2026-12-16T06:03 | sn12 | SCORING_COMMIT | sn12 commit touches scoring: fix: more robust miner EVM collateral cac |
| 2026-12-16T06:03 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge feat/treasury-window-accessor-1215: |
| 2026-12-16T06:03 | sn28 | RELEASE | sn28 released v0.6.13-dev |
| 2026-12-16T06:03 | sn28 | README_TASK_DIFF | sn28 README task/scoring sections changed |
| 2026-12-16T06:03 | sn41 | SCORING_COMMIT | sn41 commit touches scoring: Enabling research requirement in forecast |
| 2026-12-16T06:03 | sn51 | RELEASE | sn51 released executor-v1.218 |
| 2026-12-16T06:03 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8336 - [P4] Retry a stalled validator |
| 2026-12-16T06:03 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-16T06:03 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: docs: receipts rollback line of its own;  |
| 2026-12-16T06:03 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify capacity is unavailable on the fro |
| 2026-12-16T06:03 | sn76 | RELEASE | sn76 released Ormas External Nitro Host Kit 0.0.19.1 (db7004ea0f72) |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

