# Subnet watch — dashboard

_snapshot 2026-12-14T15:32:18Z · block 9721502 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 65 of 138

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 138 | everything on chain |
| Pays miners at all | 118 | `miner_burn` < 0.99 |
| Ranked | 118 | passed every gate |
| **Positive margin** | **65** | income beats machine cost |
| New events this window | 14 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 89 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 10 | `███` |
| ≥0.99 dead | 20 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.1 | 97.06 | 202 | cpu-small | 8 | 23% |
| 2 | sn3 Teutonic | 73.4 | 2,060 | 3,439 | rtx4090* | 3 | 50% |
| 3 | sn35 TTedu | 73.2 | 971 | 2,484 | cpu-small | 10 | 32% |
| 4 | sn120 Affine | 72.8 | 1,735 | 1,735 = | rtx4090* | 10 | 10% |
| 5 | sn97 Ingot | 71.5 | 1,170 | 1,170 = | rtx4090* | 3 | 33% |
| 6 | sn116 Carbon | 71.1 | 1,018 | 5,122 | rtx4090* | 4 | 63% |
| 7 | sn53 engy | 69.7 | 691 | 4,314 | rtx4090 | 12 | 29% |
| 8 | sn1 Apex | 68.1 | 418 | 436 | rtx4090* | 4 | 54% |
| 9 | sn39 Kokoah | 67.1 | 315 | 673 | rtx4090* | 16 | 21% |
| 10 | sn111 Claims | 64.8 | 156 | 566 | rtx4090* | 4 | 43% |
| 11 | sn107 Minos | 63 | 85.82 | 7,346 | cpu-small | 20 | 80% |
| 12 | sn67 Harnyx | 63 | 1.16 | 389 | cpu-small | 109 | 33% |
| 13 | sn98 NeverPlayAlone | 60.2 | 542 | 542 = | cpu-small | 1 | 100% |
| 14 | sn127 Zils | 59.1 | 27.62 | 34.70 | rtx4090 | 6 | 84% |
| 15 | sn15 ORO | 58.6 | 1.33 | 3.64 | cpu-small | 45 | 98% |
| 16 | sn82 Noah | 56.9 | 38.26 | 233 | rtx4090* | 80 | 5% |
| 17 | sn14 Cacheon | 56.7 | 494 | 2,825 | rtx4090* | 5 | 74% |
| 18 | sn132 kitani | 56.6 | 90.50 | 932 | a100-80 | 24 | 24% |
| 19 | sn23 Trishool | 55.3 | 1,798 | 1,798 = | cpu-small | 1 | 100% |
| 20 | sn135 Layer 1 | 55.1 | 8,074 | 14,633 | rtx4090* | 2 | 91% |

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
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 24 |
| captured (>90%) | 36 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 103 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-14T15:32 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: Show scored documents during dynamic MINI  |
| 2026-12-14T15:32 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Merge pull request #9 from Komms-protocol |
| 2026-12-14T15:32 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8288, replay validator incentives fro |
| 2026-12-14T15:32 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: docs: miner policy forbids reversing task |
| 2026-12-14T15:32 | sn61 | SCORING_COMMIT | sn61 commit touches scoring: docs: correct challenge status and remove |
| 2026-12-14T15:32 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-14T15:32 | sn67 | README_TASK_DIFF | sn67 README task/scoring sections changed |
| 2026-12-14T15:32 | sn70 | RELEASE | sn70 released validator-v0.16.0 |
| 2026-12-14T15:32 | sn75 | SCORING_COMMIT | sn75 commit touches scoring: fix(fees): refund validator-gated calls o |
| 2026-12-14T15:32 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(control): exhaust an episode order's  |
| 2026-12-14T15:32 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: dashboard: split two hardware systems in |
| 2026-12-14T15:32 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Recognize parallel vLLM workers and dire |
| 2026-12-14T15:32 | sn137 | SCORING_COMMIT | sn137 commit touches scoring: feat: score Qwen4 heads on speed alone a |
| 2026-12-14T15:32 | sn137 | README_TASK_DIFF | sn137 README task/scoring sections changed |
| 2026-12-14T00:48 | sn21 | SCORING_COMMIT | sn21 commit touches scoring: test(miner stop): a stop committed in the |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

