# Subnet watch — dashboard

_snapshot 2026-12-23T20:49:58Z · block 9787879 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 56 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **56** | income beats machine cost |
| New events this window | 8 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 88 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 10 | `███` |
| ≥0.99 dead | 26 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 109 | 177 | cpu-small | 8 | 19% |
| 2 | sn35 TTedu | 74.1 | 980 | 1,654 | cpu-small | 9 | 27% |
| 3 | sn34 Yugos | 68.7 | 503 | 4,333 | rtx4090* | 3 | 85% |
| 4 | sn116 Carbon | 68.3 | 440 | 1,426 | rtx4090* | 11 | 22% |
| 5 | sn137 Prexon AI | 66.4 | 256 | 369 | rtx4090* | 4 | 70% |
| 6 | sn39 Kokoah | 66.4 | 254 | 941 | rtx4090* | 12 | 21% |
| 7 | sn91 cascade | 65.4 | 190 | 520 | rtx4090* | 5 | 43% |
| 8 | sn67 Harnyx | 64.4 | 2.06 | 101 | cpu-small | 135 | 9% |
| 9 | sn3 Teutonic | 64.1 | 128 | 962 | rtx4090* | 18 | 26% |
| 10 | sn107 Minos | 63.3 | 93.07 | 7,959 | cpu-small | 20 | 80% |
| 11 | sn56 Gradients | 61.4 | 387 | 2,730 | a100-80 | 10 | 38% |
| 12 | sn53 engy | 61.2 | 1,847 | 7,047 | rtx4090 | 6 | 50% |
| 13 | sn114 bitts.io | 61.2 | 675 | 4,531 | cpu-small | 10 | 54% |
| 14 | sn98 NeverPlayAlone | 60.2 | 535 | 535 = | cpu-small | 1 | 100% |
| 15 | sn111 Claims | 57.9 | 19.90 | 90.24 | rtx4090* | 4 | 89% |
| 16 | sn97 Ingot | 57 | 533 | 1,482 | rtx4090* | 6 | 34% |
| 17 | sn28 SayGM | 56.8 | 16.32 | 738 | rtx4090* | 136 | 10% |
| 18 | sn1 Apex | 56.1 | 403 | 480 | rtx4090* | 4 | 54% |
| 19 | sn81 Reliquary | 55.9 | 9.99 | 20.78 | rtx4090* | 17 | 90% |
| 20 | sn82 Noah | 55.7 | 54.10 | 226 | rtx4090* | 79 | 5% |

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
| concentrated (30–60%) | 25 |
| dominated (60–90%) | 21 |
| captured (>90%) | 39 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 108 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-23T20:50 | sn35 | SCORING_COMMIT | sn35 commit touches scoring: The dataset keeps the lectures a decision |
| 2026-12-23T20:50 | sn42 | RELEASE | sn42 released v0.6.67 |
| 2026-12-23T20:50 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.67: the validators judge with |
| 2026-12-23T20:50 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: 1117: Verify four zero-send Sales 1000 Ha |
| 2026-12-23T20:50 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dashboard: no equal-share percentages (t |
| 2026-12-23T20:50 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-23T20:50 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Make small miner score differences visib |
| 2026-12-23T20:50 | sn135 | SCORING_COMMIT | sn135 commit touches scoring: Audit guide, ledger verify script and B3 |
| 2026-12-23T15:15 | sn38 | SCORING_COMMIT | sn38 commit touches scoring: Run the validator on a CPU TEE (#33) |
| 2026-12-23T15:15 | sn42 | RELEASE | sn42 released v0.6.66 |
| 2026-12-23T15:15 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.66: the reference miner write |
| 2026-12-23T15:15 | sn51 | RELEASE | sn51 released miner-v1.013 |
| 2026-12-23T15:15 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-6394 - [P4] Validator: one helper-rec |
| 2026-12-23T15:15 | sn71 | BURN_DROP | sn71 burn fell 1.000 -> 0.880 - miners can earn again |
| 2026-12-23T15:15 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Continue five linked Haiku evaluations on |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

