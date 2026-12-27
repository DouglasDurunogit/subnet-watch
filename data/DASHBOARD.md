# Subnet watch — dashboard

_snapshot 2026-12-27T08:42:30Z · block 9813041 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 53 of 144

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 144 | everything on chain |
| Pays miners at all | 114 | `miner_burn` < 0.99 |
| Ranked | 114 | passed every gate |
| **Positive margin** | **53** | income beats machine cost |
| New events this window | 5 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 88 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 30 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 79 | 123 | 181 | cpu-small | 8 | 18% |
| 2 | sn35 TTedu | 72.7 | 639 | 639 = | cpu-small | 8 | 55% |
| 3 | sn120 Affine | 70.3 | 802 | 1,094 | rtx4090* | 10 | 13% |
| 4 | sn116 Carbon | 68.9 | 529 | 2,434 | rtx4090* | 9 | 33% |
| 5 | sn3 Teutonic | 66.2 | 240 | 2,845 | rtx4090* | 8 | 60% |
| 6 | sn56 Gradients | 65.6 | 1,336 | 2,632 | a100-80 | 5 | 34% |
| 7 | sn137 Prexon AI | 64.4 | 144 | 209 | rtx4090* | 4 | 70% |
| 8 | sn67 Harnyx | 64.4 | 2.05 | 314 | cpu-small | 99 | 28% |
| 9 | sn107 Minos | 63.1 | 89.12 | 7,625 | cpu-small | 20 | 80% |
| 10 | sn91 cascade | 62.7 | 84.72 | 487 | rtx4090* | 5 | 40% |
| 11 | sn53 engy | 59.1 | 993 | 3,036 | rtx4090 | 6 | 50% |
| 12 | sn127 Zils | 58.8 | 25.51 | 44.48 | rtx4090 | 7 | 80% |
| 13 | sn28 SayGM | 57.1 | 17.72 | 862 | rtx4090* | 139 | 9% |
| 14 | sn39 Kokoah | 56.8 | 498 | 1,499 | rtx4090* | 10 | 32% |
| 15 | sn23 Trishool | 55 | 1,628 | 1,628 = | cpu-small | 1 | 100% |
| 16 | sn141 TensorArx | 54.6 | 6,704 | 6,974 | rtx4090* | 2 | 52% |
| 17 | sn1 Apex | 54.5 | 253 | 500 | rtx4090* | 4 | 63% |
| 18 | sn61 RedTeam | 54.2 | 7.84 | 90.21 | rtx4090* | 89 | 5% |
| 19 | sn81 Reliquary | 53.6 | 4.61 | 27.80 | rtx4090* | 18 | 90% |
| 20 | sn11 TrajectoryRL | 53.4 | 183 | 479 | rtx4090* | 26 | 10% |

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
| dominated (60–90%) | 21 |
| captured (>90%) | 37 |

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
| 2026-12-26T22:45 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Clarify the ranked evaluation grant rules |
| 2026-12-26T22:45 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: lane B + lane D: encrypt private uploads  |
| 2026-12-26T22:45 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Dashboard: closed challenges leave the S |
| 2026-12-26T22:45 | sn116 | README_TASK_DIFF | sn116 README task/scoring sections changed |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

