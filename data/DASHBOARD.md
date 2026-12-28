# Subnet watch — dashboard

_snapshot 2026-12-28T06:19:35Z · block 9819527 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 51 of 145

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 145 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **51** | income beats machine cost |
| New events this window | 7 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 29 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 112 | 180 | cpu-small | 8 | 19% |
| 2 | sn120 Affine | 73 | 1,810 | 4,290 | rtx4090* | 4 | 52% |
| 3 | sn35 TTedu | 70.6 | 343 | 343 = | cpu-small | 8 | 68% |
| 4 | sn116 Carbon | 70.3 | 817 | 3,071 | rtx4090* | 7 | 44% |
| 5 | sn67 Harnyx | 69.1 | 8.95 | 48.73 | cpu-small | 61 | 31% |
| 6 | sn91 cascade | 66.2 | 242 | 463 | rtx4090* | 5 | 41% |
| 7 | sn56 Gradients | 65.5 | 1,287 | 2,536 | a100-80 | 5 | 34% |
| 8 | sn137 Prexon AI | 64.2 | 136 | 197 | rtx4090* | 4 | 70% |
| 9 | sn2 DaniLabs | 62.9 | 88.93 | 90.16 | rtx4090* | 5 | 80% |
| 10 | sn107 Minos | 62.9 | 85.58 | 7,326 | cpu-small | 20 | 80% |
| 11 | sn53 engy | 60.2 | 1,408 | 2,915 | rtx4090 | 6 | 50% |
| 12 | sn127 Zils | 57.5 | 17.07 | 32.25 | rtx4090 | 8 | 80% |
| 13 | sn28 SayGM | 57 | 17.26 | 1,368 | rtx4090* | 140 | 15% |
| 14 | sn3 Teutonic | 56.6 | 12.72 | 2,401 | rtx4090* | 18 | 56% |
| 15 | sn39 Kokoah | 56.5 | 463 | 1,395 | rtx4090* | 9 | 32% |
| 16 | sn23 Trishool | 54.9 | 1,563 | 1,563 = | cpu-small | 1 | 100% |
| 17 | sn141 TensorArx | 54.4 | 6,038 | 7,731 | rtx4090* | 2 | 64% |
| 18 | sn1 Apex | 54.3 | 237 | 500 | rtx4090* | 4 | 63% |
| 19 | sn34 Yugos | 53.7 | 4,599 | 4,599 = | rtx4090* | 2 | 85% |
| 20 | sn11 TrajectoryRL | 53.7 | 199 | 521 | rtx4090* | 26 | 10% |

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
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 22 |
| captured (>90%) | 37 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 110 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-28T06:19 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: NO-TICKET - [P2] Validator: a file open o |
| 2026-12-28T06:19 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: drop the text-task sentences fro |
| 2026-12-28T06:19 | sn70 | RELEASE | sn70 released validator-v0.17.2 |
| 2026-12-28T06:19 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: 0.17.2: v6 miners and followers read the  |
| 2026-12-28T06:19 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Validate each captured exchange before ad |
| 2026-12-28T06:19 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: brand: consolidate scientific ML & physi |
| 2026-12-28T06:19 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Recognize reviewed confirmed verifier fa |
| 2026-12-28T00:07 | sn3 | SCORING_COMMIT | sn3 commit touches scoring: SN3 Run 6: resume epochs stuck in evaluati |
| 2026-12-28T00:07 | sn25 | RELEASE | sn25 released v2026.12.27-1136121590 |
| 2026-12-28T00:07 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2389 from leadpoet/co |
| 2026-12-28T00:07 | sn71 | README_TASK_DIFF | sn71 README task/scoring sections changed |
| 2026-12-28T00:07 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: docs(subnet): shorten the tokenomics page |
| 2026-12-28T00:07 | sn90 | README_TASK_DIFF | sn90 README task/scoring sections changed |
| 2026-12-28T00:07 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Diversify Qwen3.8 verifier pairs and req |
| 2026-12-28T00:07 | sn142 | SCORING_COMMIT | sn142 commit touches scoring: fix(scoring): enforce clinical_overtake_ |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

