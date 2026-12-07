# Subnet watch — dashboard

_snapshot 2026-12-07T04:41:31Z · block 9667858 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 61 of 134

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 134 | everything on chain |
| Pays miners at all | 113 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **61** | income beats machine cost |
| New events this window | 9 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 81 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 7 | `██` |
| 0.4–0.6 | 4 | `█` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 21 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 79 | 123 | 154 | cpu-small | 8 | 17% |
| 2 | sn129 Microtensor | 78.8 | 116 | 190 | cpu-small | 8 | 30% |
| 3 | sn133 signet | 77.3 | 2,543 | 2,543 = | cpu-small | 1 | 100% |
| 4 | sn35 TTedu | 73.5 | 811 | 811 = | cpu-small | 5 | 41% |
| 5 | sn3 Teutonic | 72.1 | 1,397 | 1,397 = | rtx4090* | 4 | 40% |
| 6 | sn14 Cacheon | 69.5 | 637 | 966 | rtx4090* | 5 | 28% |
| 7 | sn1 Apex | 68.3 | 441 | 444 | rtx4090* | 4 | 53% |
| 8 | sn67 Harnyx | 66.1 | 3.65 | 237 | cpu-small | 112 | 25% |
| 9 | sn111 Claims | 64.9 | 161 | 584 | rtx4090* | 4 | 43% |
| 10 | sn39 Kokoah | 64.3 | 136 | 720 | rtx4090* | 12 | 43% |
| 11 | sn107 Minos | 62.1 | 70.19 | 6,023 | cpu-small | 20 | 80% |
| 12 | sn56 Gradients | 61.9 | 443 | 2,231 | a100-80 | 8 | 37% |
| 13 | sn28 SayGM | 58.6 | 26.63 | 494 | rtx4090* | 114 | 29% |
| 14 | sn53 engy | 58.5 | 839 | 5,307 | rtx4090 | 8 | 39% |
| 15 | sn127 Zils | 57.1 | 15.06 | 30.59 | rtx4090 | 7 | 84% |
| 16 | sn120 Affine | 56.8 | 16,721 | 16,721 = | rtx4090* | 1 | 100% |
| 17 | sn4 Targon | 56.7 | 16,046 | 16,046 = | rtx4090* | 2 | 68% |
| 18 | sn11 TrajectoryRL | 56.5 | 457 | 1,532 | rtx4090* | 7 | 36% |
| 19 | sn76 Ormas | 53.9 | 5.20 | 18.45 | rtx4090* | 5 | 95% |
| 20 | sn116 Carbon | 52.9 | 3,219 | 3,219 = | rtx4090* | 2 | 50% |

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
| wide (<30%) | 27 |
| concentrated (30–60%) | 30 |
| dominated (60–90%) | 23 |
| captured (>90%) | 31 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 100 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-07T04:42 | sn25 | RELEASE | sn25 released v2026.12.6-1118133970 |
| 2026-12-07T04:42 | sn46 | BURN_DROP | sn46 burn fell 0.998 -> 0.000 - miners can earn again |
| 2026-12-07T04:42 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: HOLD DAH-6812 - [P4] Validator port probe |
| 2026-12-07T04:42 | sn63 | README_TASK_DIFF | sn63 README task/scoring sections changed |
| 2026-12-07T04:42 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-07T04:42 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify the full standing charge before tr |
| 2026-12-07T04:42 | sn117 | SCORING_COMMIT | sn117 commit touches scoring: Verify Vivix credential discovery includ |
| 2026-12-07T04:42 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Miner Params: queue drop-at-turn field |
| 2026-12-07T04:42 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Stage wallet-neutral open routing and re |
| 2026-12-06T23:31 | sn25 | RELEASE | sn25 released v2026.12.6-1117866130 |
| 2026-12-06T23:31 | sn42 | RELEASE | sn42 released v0.6.38 |
| 2026-12-06T23:31 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: validator: a review bundle in state faile |
| 2026-12-06T23:31 | sn63 | SCORING_COMMIT | sn63 commit touches scoring: Added Breaking BTC Challenge |
| 2026-12-06T23:31 | sn71 | BURN_DROP | sn71 burn fell 1.000 -> 0.705 - miners can earn again |
| 2026-12-06T23:31 | sn76 | RELEASE | sn76 released Ormas subnet SDK 0.0.7 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

