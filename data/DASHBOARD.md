# Subnet watch — dashboard

_snapshot 2026-12-29T01:02:54Z · block 9825143 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 53 of 145

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 145 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **53** | income beats machine cost |
| New events this window | 15 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 88 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 7 | `██` |
| 0.8–0.99 | 5 | `██` |
| ≥0.99 dead | 29 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 110 | 185 | cpu-small | 8 | 20% |
| 2 | sn35 TTedu | 72.6 | 626 | 626 = | cpu-small | 5 | 65% |
| 3 | sn116 Carbon | 69.8 | 704 | 2,859 | rtx4090* | 6 | 44% |
| 4 | sn39 Kokoah | 68.9 | 538 | 1,263 | rtx4090* | 9 | 32% |
| 5 | sn120 Affine | 66.9 | 292 | 1,086 | rtx4090* | 19 | 14% |
| 6 | sn67 Harnyx | 66.7 | 4.41 | 220 | cpu-small | 60 | 21% |
| 7 | sn137 Prexon AI | 63.7 | 115 | 168 | rtx4090* | 4 | 70% |
| 8 | sn107 Minos | 62.8 | 83.05 | 7,111 | cpu-small | 20 | 80% |
| 9 | sn91 cascade | 62.7 | 83.54 | 481 | rtx4090* | 5 | 40% |
| 10 | sn97 Ingot | 61.2 | 54.27 | 1,454 | rtx4090* | 18 | 34% |
| 11 | sn56 Gradients | 60 | 249 | 2,480 | a100-80 | 6 | 34% |
| 12 | sn53 engy | 59.9 | 1,281 | 2,653 | rtx4090 | 6 | 50% |
| 13 | sn2 DaniLabs | 59.9 | 35.60 | 74.53 | rtx4090* | 6 | 80% |
| 14 | sn127 Zils | 59.1 | 27.68 | 96.48 | rtx4090 | 7 | 69% |
| 15 | sn1 Apex | 56.7 | 483 | 492 | rtx4090* | 4 | 52% |
| 16 | sn141 TensorArx | 54 | 5,144 | 5,354 | rtx4090* | 2 | 52% |
| 17 | sn11 TrajectoryRL | 53.6 | 191 | 500 | rtx4090* | 26 | 10% |
| 18 | sn114 bitts.io | 52.4 | 71.91 | 4,685 | cpu-small | 10 | 54% |
| 19 | sn102 ConnitoAI | 51.9 | 115 | 115 = | rtx4090* | 7 | 25% |
| 20 | sn92 REAX | 51.5 | 110 | 728 | rtx4090 | 13 | 60% |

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
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 22 |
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
| 2026-12-29T01:03 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: run-0007: token-level Fisher Gram-matrix j |
| 2026-12-29T01:03 | sn25 | RELEASE | sn25 released v2026.12.28-1136907510 |
| 2026-12-29T01:03 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge main: The validator's authenticatio |
| 2026-12-29T01:03 | sn28 | RELEASE | sn28 released v0.6.24 |
| 2026-12-29T01:03 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-29T01:03 | sn39 | SCORING_COMMIT | sn39 commit touches scoring: document the seven-day skill reward |
| 2026-12-29T01:03 | sn39 | README_TASK_DIFF | sn39 README task/scoring sections changed |
| 2026-12-29T01:03 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Explain how Gavin and Pranav verify Arena |
| 2026-12-29T01:03 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(market): a customer's job needs no ro |
| 2026-12-29T01:03 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dashboard: the actuator flow list shows  |
| 2026-12-29T01:03 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-29T01:03 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Live: match the dashboard to the 1/k_t r |
| 2026-12-29T01:03 | sn128 | SCORING_COMMIT | sn128 commit touches scoring: Merge branch 'main' of https://github.co |
| 2026-12-29T01:03 | sn128 | README_TASK_DIFF | sn128 README task/scoring sections changed |
| 2026-12-29T01:03 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Bound SSH hardware reports and isolate v |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

