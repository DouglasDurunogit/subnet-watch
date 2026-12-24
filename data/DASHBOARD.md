# Subnet watch — dashboard

_snapshot 2026-12-24T01:22:46Z · block 9789243 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 54 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 117 | `miner_burn` < 0.99 |
| Ranked | 117 | passed every gate |
| **Positive margin** | **54** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 87 | `████████████████████████████` |
| 0–0.2 | 8 | `███` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 3 | `█` |
| 0.8–0.99 | 10 | `███` |
| ≥0.99 dead | 25 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.5 | 108 | 177 | cpu-small | 8 | 19% |
| 2 | sn35 TTedu | 73.1 | 717 | 1,211 | cpu-small | 10 | 34% |
| 3 | sn116 Carbon | 69.1 | 566 | 1,437 | rtx4090* | 10 | 22% |
| 4 | sn34 Yugos | 68.7 | 504 | 4,343 | rtx4090* | 3 | 85% |
| 5 | sn120 Affine | 68.1 | 420 | 1,428 | rtx4090* | 10 | 29% |
| 6 | sn39 Kokoah | 66.4 | 255 | 943 | rtx4090* | 12 | 21% |
| 7 | sn91 cascade | 65.2 | 178 | 488 | rtx4090* | 5 | 40% |
| 8 | sn3 Teutonic | 63.4 | 103 | 1,381 | rtx4090* | 18 | 37% |
| 9 | sn107 Minos | 63.3 | 92.42 | 7,904 | cpu-small | 20 | 80% |
| 10 | sn67 Harnyx | 62.1 | 1.34 | 109 | cpu-small | 130 | 10% |
| 11 | sn2 DaniLabs | 61.8 | 64.33 | 70.67 | rtx4090* | 5 | 80% |
| 12 | sn56 Gradients | 61.5 | 391 | 2,756 | a100-80 | 10 | 38% |
| 13 | sn53 engy | 60.9 | 1,705 | 2,668 | rtx4090 | 6 | 50% |
| 14 | sn111 Claims | 57.9 | 19.95 | 90.43 | rtx4090* | 4 | 89% |
| 15 | sn97 Ingot | 57.1 | 552 | 1,534 | rtx4090* | 6 | 34% |
| 16 | sn114 bitts.io | 56.3 | 194 | 4,545 | cpu-small | 10 | 54% |
| 17 | sn1 Apex | 56 | 396 | 482 | rtx4090* | 4 | 54% |
| 18 | sn82 Noah | 55.8 | 54.17 | 196 | rtx4090* | 79 | 4% |
| 19 | sn23 Trishool | 54.7 | 1,498 | 1,498 = | cpu-small | 1 | 100% |
| 20 | sn102 ConnitoAI | 54.5 | 251 | 251 = | rtx4090* | 4 | 25% |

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
| wide (<30%) | 26 |
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 20 |
| captured (>90%) | 40 |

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
| 2026-12-24T01:23 | sn30 | RELEASE | sn30 released v0.1.5 — Treasury emission routing, protocol 2046 |
| 2026-12-24T01:23 | sn30 | SCORING_COMMIT | sn30 commit touches scoring: docs(mainnet): stop the old validator wit |
| 2026-12-24T01:23 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2196 from leadpoet/co |
| 2026-12-24T01:23 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Show cumulative miner earnings in TAO an |
| 2026-12-24T01:23 | sn120 | README_TASK_DIFF | sn120 README task/scoring sections changed |
| 2026-12-24T01:23 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Let verified operators opt individual ho |
| 2026-12-23T20:50 | sn35 | SCORING_COMMIT | sn35 commit touches scoring: The dataset keeps the lectures a decision |
| 2026-12-23T20:50 | sn42 | RELEASE | sn42 released v0.6.67 |
| 2026-12-23T20:50 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.67: the validators judge with |
| 2026-12-23T20:50 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: 1117: Verify four zero-send Sales 1000 Ha |
| 2026-12-23T20:50 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dashboard: no equal-share percentages (t |
| 2026-12-23T20:50 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-23T20:50 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Make small miner score differences visib |
| 2026-12-23T20:50 | sn135 | SCORING_COMMIT | sn135 commit touches scoring: Audit guide, ledger verify script and B3 |
| 2026-12-23T15:15 | sn38 | SCORING_COMMIT | sn38 commit touches scoring: Run the validator on a CPU TEE (#33) |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

