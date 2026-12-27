# Subnet watch — dashboard

_snapshot 2026-12-27T01:59:22Z · block 9811026 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 55 of 144

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 144 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **55** | income beats machine cost |
| New events this window | 5 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 89 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 28 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 79.1 | 123 | 172 | cpu-small | 8 | 17% |
| 2 | sn35 TTedu | 72 | 517 | 517 = | cpu-small | 9 | 54% |
| 3 | sn116 Carbon | 70.6 | 889 | 2,609 | rtx4090* | 7 | 37% |
| 4 | sn120 Affine | 70.2 | 782 | 1,146 | rtx4090* | 10 | 14% |
| 5 | sn137 Prexon AI | 66 | 230 | 332 | rtx4090* | 4 | 70% |
| 6 | sn56 Gradients | 65.6 | 1,317 | 2,595 | a100-80 | 5 | 34% |
| 7 | sn67 Harnyx | 64.4 | 2.02 | 312 | cpu-small | 99 | 28% |
| 8 | sn107 Minos | 63 | 87.29 | 7,470 | cpu-small | 20 | 80% |
| 9 | sn91 cascade | 62.9 | 90.72 | 519 | rtx4090* | 5 | 43% |
| 10 | sn53 engy | 61.4 | 1,968 | 8,734 | rtx4090 | 6 | 50% |
| 11 | sn3 Teutonic | 61 | 49.49 | 1,956 | rtx4090* | 11 | 42% |
| 12 | sn127 Zils | 58.8 | 25.14 | 43.91 | rtx4090 | 7 | 80% |
| 13 | sn39 Kokoah | 55.8 | 376 | 1,001 | rtx4090* | 10 | 22% |
| 14 | sn23 Trishool | 55 | 1,642 | 1,642 = | cpu-small | 1 | 100% |
| 15 | sn1 Apex | 54.7 | 265 | 509 | rtx4090* | 4 | 61% |
| 16 | sn141 TensorArx | 54.5 | 6,368 | 7,893 | rtx4090* | 2 | 62% |
| 17 | sn81 Reliquary | 53.6 | 4.70 | 44.55 | rtx4090* | 21 | 90% |
| 18 | sn11 TrajectoryRL | 53.4 | 183 | 481 | rtx4090* | 26 | 10% |
| 19 | sn82 Noah | 53.1 | 59.78 | 197 | rtx4090* | 80 | 4% |
| 20 | sn135 Layer 1 | 53 | 3,345 | 3,345 = | rtx4090* | 2 | 79% |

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
| wide (<30%) | 25 |
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 22 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 109 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-27T01:59 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3: bound scorer host-RAM undo patches to |
| 2026-12-27T01:59 | sn61 | RELEASE | sn61 released 4.12.5 |
| 2026-12-27T01:59 | sn61 | SCORING_COMMIT | sn61 commit touches scoring: fix: move bot_virus challenge to inactive |
| 2026-12-27T01:59 | sn70 | RELEASE | sn70 released mech0-routerarena-v5.5 |
| 2026-12-27T01:59 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Index frozen sales offers once per verifi |
| 2026-12-26T22:45 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3: raise scorer patch cache to 64 GiB so |
| 2026-12-26T22:45 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Clarify the ranked evaluation grant rules |
| 2026-12-26T22:45 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: lane B + lane D: encrypt private uploads  |
| 2026-12-26T22:45 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dashboard: closed challenges leave the S |
| 2026-12-26T22:45 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |
| 2026-12-26T18:48 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Add head reset (type=reset), reset_block f |
| 2026-12-26T18:48 | sn76 | SCORING_COMMIT | sn76 commit touches scoring: docs: align CONTRACT.md and FAQ.md reward |
| 2026-12-26T18:48 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Validator guide: add sentinel-chat-v9 to  |
| 2026-12-26T18:48 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: feat(market): a miner holds what it deliv |
| 2026-12-26T18:48 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dashboard: Updates page names the two ne |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

