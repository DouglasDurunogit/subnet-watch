# Subnet watch — dashboard

_snapshot 2026-12-10T22:27:55Z · block 9694788 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 61 of 136

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 136 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **61** | income beats machine cost |
| New events this window | 24 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 86 | `████████████████████████████` |
| 0–0.2 | 8 | `███` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 17 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78 | 94.79 | 184 | cpu-small | 8 | 22% |
| 2 | sn3 Teutonic | 73.2 | 1,914 | 3,195 | rtx4090* | 3 | 50% |
| 3 | sn116 Carbon | 72.6 | 1,623 | 3,255 | rtx4090* | 3 | 50% |
| 4 | sn120 Affine | 72.4 | 1,524 | 1,524 = | rtx4090* | 10 | 10% |
| 5 | sn97 Ingot | 71.3 | 1,103 | 1,103 = | rtx4090* | 3 | 33% |
| 6 | sn53 engy | 68.2 | 430 | 3,077 | rtx4090 | 12 | 29% |
| 7 | sn102 ConnitoAI | 64.8 | 156 | 162 | rtx4090* | 6 | 25% |
| 8 | sn67 Harnyx | 64.7 | 2.30 | 127 | cpu-small | 137 | 14% |
| 9 | sn107 Minos | 62.8 | 80.16 | 6,866 | cpu-small | 20 | 80% |
| 10 | sn56 Gradients | 61.4 | 379 | 2,081 | a100-80 | 8 | 37% |
| 11 | sn121 sundae_bar | 61 | 673 | 673 = | cpu-small | 2 | 50% |
| 12 | sn15 ORO | 60.5 | 1.53 | 3.97 | cpu-small | 57 | 97% |
| 13 | sn82 Noah | 59.5 | 47.66 | 191 | rtx4090* | 80 | 4% |
| 14 | sn127 Zils | 56.8 | 13.44 | 27.90 | rtx4090 | 8 | 81% |
| 15 | sn4 Targon | 56.6 | 15,269 | 15,269 = | rtx4090* | 3 | 69% |
| 16 | sn1 Apex | 56.2 | 421 | 421 | rtx4090* | 4 | 51% |
| 17 | sn23 Trishool | 55.2 | 1,733 | 1,733 = | cpu-small | 1 | 100% |
| 18 | sn92 REAX | 55 | 12.91 | 349 | rtx4090 | 227 | 5% |
| 19 | sn28 SayGM | 54.6 | 8.90 | 593 | rtx4090* | 133 | 31% |
| 20 | sn135 Layer 1 | 54.2 | 5,705 | 9,903 | rtx4090* | 2 | 87% |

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
| wide (<30%) | 32 |
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 23 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 102 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-10T22:28 | sn7 | SCORING_COMMIT | sn7 commit touches scoring: miners can get closed positions with signe |
| 2026-12-10T22:28 | sn7 | README_TASK_DIFF | sn7 README task/scoring sections changed |
| 2026-12-10T22:28 | sn9 | RELEASE | sn9 released v4.14.3 |
| 2026-12-10T22:28 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge fix/miner-self-register-1210: a sig |
| 2026-12-10T22:28 | sn28 | RELEASE | sn28 released v0.6.11-dev |
| 2026-12-10T22:28 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Validate container environment values at  |
| 2026-12-10T22:28 | sn41 | SCORING_COMMIT | sn41 commit touches scoring: Merge pull request #72 from corvxai/valid |
| 2026-12-10T22:28 | sn51 | RELEASE | sn51 released executor-v1.215 |
| 2026-12-10T22:28 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7623 - [P2] Validator: map the new ho |
| 2026-12-10T22:28 | sn53 | SCORING_COMMIT | sn53 commit touches scoring: Merge pull request #75 from hanlinai/fix/ |
| 2026-12-10T22:28 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-10T22:28 | sn70 | RELEASE | sn70 released validator-v0.15.0 (Protocol v5.4) |
| 2026-12-10T22:28 | sn70 | README_TASK_DIFF | sn70 README task/scoring sections changed |
| 2026-12-10T22:28 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Sign and verify SN71 weights on Finney ru |
| 2026-12-10T22:28 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Move the TAO Gateway code to an archive b |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

