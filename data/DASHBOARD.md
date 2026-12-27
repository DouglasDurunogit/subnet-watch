# Subnet watch — dashboard

_snapshot 2026-12-27T15:42:45Z · block 9815143 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 52 of 144

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 144 | everything on chain |
| Pays miners at all | 115 | `miner_burn` < 0.99 |
| Ranked | 115 | passed every gate |
| **Positive margin** | **52** | income beats machine cost |
| New events this window | 4 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 90 | `████████████████████████████` |
| 0–0.2 | 3 | `█` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 29 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.9 | 119 | 183 | cpu-small | 8 | 18% |
| 2 | sn35 TTedu | 73 | 704 | 704 = | cpu-small | 8 | 62% |
| 3 | sn120 Affine | 70.4 | 827 | 1,105 | rtx4090* | 10 | 13% |
| 4 | sn116 Carbon | 69.7 | 678 | 3,305 | rtx4090* | 8 | 44% |
| 5 | sn56 Gradients | 65.6 | 1,331 | 2,623 | a100-80 | 5 | 34% |
| 6 | sn137 Prexon AI | 64.4 | 141 | 205 | rtx4090* | 4 | 70% |
| 7 | sn3 Teutonic | 64.4 | 137 | 1,392 | rtx4090* | 12 | 30% |
| 8 | sn67 Harnyx | 64.4 | 2.04 | 313 | cpu-small | 99 | 28% |
| 9 | sn107 Minos | 63 | 89.00 | 7,615 | cpu-small | 20 | 80% |
| 10 | sn91 cascade | 62.7 | 85.94 | 494 | rtx4090* | 5 | 42% |
| 11 | sn2 DaniLabs | 60.3 | 39.97 | 95.61 | rtx4090* | 5 | 82% |
| 12 | sn53 engy | 59 | 980 | 2,996 | rtx4090 | 6 | 50% |
| 13 | sn127 Zils | 58.8 | 25.40 | 44.32 | rtx4090 | 7 | 80% |
| 14 | sn39 Kokoah | 56.7 | 492 | 1,480 | rtx4090* | 10 | 32% |
| 15 | sn23 Trishool | 55 | 1,622 | 1,622 = | cpu-small | 1 | 100% |
| 16 | sn61 RedTeam | 54.7 | 7.95 | 90.74 | rtx4090* | 89 | 5% |
| 17 | sn141 TensorArx | 54.6 | 6,558 | 9,183 | rtx4090* | 2 | 70% |
| 18 | sn1 Apex | 54.3 | 237 | 484 | rtx4090* | 4 | 64% |
| 19 | sn11 TrajectoryRL | 53.5 | 190 | 499 | rtx4090* | 26 | 10% |
| 20 | sn135 Layer 1 | 53.1 | 3,488 | 3,488 = | rtx4090* | 2 | 78% |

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
| concentrated (30–60%) | 25 |
| dominated (60–90%) | 23 |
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
| 2026-12-27T15:43 | sn42 | RELEASE | sn42 released v0.6.69 |
| 2026-12-27T15:43 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.69: the validator's own spot  |
| 2026-12-27T15:43 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Require blinded Chat controls before grad |
| 2026-12-27T15:43 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: ops(entry-key): pin the validator's entry |
| 2026-12-27T08:43 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3: scorer slots only take unscored heads |
| 2026-12-27T08:43 | sn25 | RELEASE | sn25 released v2026.12.26-1135523790 |
| 2026-12-27T08:43 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2368 from leadpoet/co |
| 2026-12-27T08:43 | sn71 | README_TASK_DIFF | sn71 README task/scoring sections changed |
| 2026-12-27T08:43 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Route ZDR overflow to approved same-mode |
| 2026-12-27T01:59 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3: bound scorer host-RAM undo patches to |
| 2026-12-27T01:59 | sn61 | RELEASE | sn61 released 4.12.5 |
| 2026-12-27T01:59 | sn61 | SCORING_COMMIT | sn61 commit touches scoring: fix: move bot_virus challenge to inactive |
| 2026-12-27T01:59 | sn70 | RELEASE | sn70 released mech0-routerarena-v5.5 |
| 2026-12-27T01:59 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Index frozen sales offers once per verifi |
| 2026-12-26T22:45 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3: raise scorer patch cache to 64 GiB so |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

