# Subnet watch — dashboard

_snapshot 2026-11-29T13:14:42Z · block 9612834 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 53 of 130

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 130 | everything on chain |
| Pays miners at all | 108 | `miner_burn` < 0.99 |
| Ranked | 108 | passed every gate |
| **Positive margin** | **53** | income beats machine cost |
| New events this window | 12 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 72 | `████████████████████████████` |
| 0–0.2 | 7 | `███` |
| 0.2–0.4 | 4 | `██` |
| 0.4–0.6 | 8 | `███` |
| 0.6–0.8 | 7 | `███` |
| 0.8–0.99 | 10 | `████` |
| ≥0.99 dead | 22 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 81.4 | 223 | 223 = | cpu-small | 5 | 20% |
| 2 | sn107 Minos | 76.8 | 83.22 | 7,124 | cpu-small | 20 | 80% |
| 3 | sn35 TTedu | 75.9 | 1,648 | 1,791 | cpu-small | 3 | 70% |
| 4 | sn116 Carbon | 74.4 | 2,723 | 2,723 = | rtx4090* | 3 | 44% |
| 5 | sn121 sundae_bar | 73.3 | 767 | 767 = | cpu-small | 2 | 55% |
| 6 | sn53 engy | 68.9 | 533 | 2,718 | rtx4090 | 8 | 49% |
| 7 | sn61 RedTeam | 68.4 | 459 | 868 | rtx4090* | 4 | 40% |
| 8 | sn39 Kokoah | 66.2 | 241 | 979 | rtx4090* | 8 | 48% |
| 9 | sn111 Claims | 65.6 | 203 | 729 | rtx4090* | 4 | 43% |
| 10 | sn15 ORO | 65.4 | 4.89 | 7,543 | cpu-small | 81 | 94% |
| 11 | sn124 Swarm | 64.7 | 158 | 1,248 | rtx4090* | 10 | 33% |
| 12 | sn67 Harnyx | 63.4 | 1.38 | 492 | cpu-small | 85 | 40% |
| 13 | sn66 conjectures | 61.8 | 63.95 | 799 | rtx4090* | 4 | 81% |
| 14 | sn3 Teutonic | 60.7 | 1,610 | 3,228 | rtx4090* | 4 | 40% |
| 15 | sn56 Gradients | 60.2 | 269 | 2,335 | a100-80 | 9 | 33% |
| 16 | sn28 SayGM | 59 | 29.65 | 1,198 | rtx4090* | 116 | 14% |
| 17 | sn127 Zils | 58.3 | 21.93 | 42.05 | rtx4090 | 6 | 88% |
| 18 | sn120 Affine | 57.1 | 19,108 | 19,108 = | rtx4090* | 1 | 100% |
| 19 | sn25 UR | 55.5 | 8.93 | 35.73 | rtx4090* | 11 | 45% |
| 20 | sn38 ChronoLLM | 54.2 | 99.08 | 252 | cpu-small | 6 | 53% |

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
| concentrated (30–60%) | 30 |
| dominated (60–90%) | 22 |
| captured (>90%) | 29 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 98 |
| README keywords (GUESS) | 12 |
| min_compute.yml (curated) | 12 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-11-29T13:15 | sn25 | RELEASE | sn25 released v2026.11.28-1111314070 |
| 2026-11-29T13:15 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Support managed SAE submissions in the pu |
| 2026-11-29T13:15 | sn42 | RELEASE | sn42 released v0.6.29 |
| 2026-11-29T13:15 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: release 0.6.29: one change request per pa |
| 2026-11-29T13:15 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |
| 2026-11-29T13:15 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-11-29T13:15 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Keep verified packs when only non-exporta |
| 2026-11-29T13:15 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: feat(customer-env): agentic examples play |
| 2026-11-29T13:15 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: Lane D T7: measure 32k–128k on the eval h |
| 2026-11-29T13:15 | sn93 | SCORING_COMMIT | sn93 commit touches scoring: fix(validator): bound the unpaid cap base |
| 2026-11-29T13:15 | sn107 | MECHANISM_ADDED | sn107 now runs 2 incentive mechanisms (was 1) |
| 2026-11-29T13:15 | sn107 | SCORING_COMMIT | sn107 commit touches scoring: Merge pull request #44 from minos-protoc |
| 2026-11-29T03:58 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: feat(miner): review the ServeAxon call at |
| 2026-11-29T03:58 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Incoming change: place shares that reward |
| 2026-11-29T03:58 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1414 from leadpoet/au |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

