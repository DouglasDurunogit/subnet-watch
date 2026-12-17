# Subnet watch — dashboard

_snapshot 2026-12-17T16:49:43Z · block 9743477 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 61 of 139

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 139 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **61** | income beats machine cost |
| New events this window | 13 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 7 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 20 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.4 | 104 | 200 | cpu-small | 8 | 22% |
| 2 | sn35 TTedu | 72.1 | 745 | 1,203 | cpu-small | 10 | 28% |
| 3 | sn3 Teutonic | 70.5 | 866 | 3,488 | rtx4090* | 5 | 50% |
| 4 | sn116 Carbon | 68.6 | 491 | 4,736 | rtx4090* | 7 | 69% |
| 5 | sn114 bitts.io | 68.2 | 272 | 409 | cpu-small | 9 | 35% |
| 6 | sn1 Apex | 68 | 405 | 429 | rtx4090* | 4 | 55% |
| 7 | sn39 Kokoah | 67.4 | 344 | 936 | rtx4090* | 12 | 20% |
| 8 | sn53 engy | 67 | 310 | 2,986 | rtx4090 | 9 | 57% |
| 9 | sn137 Prexon AI | 67 | 302 | 435 | rtx4090* | 4 | 70% |
| 10 | sn131 Unidroid | 65.5 | 209 | 751 | rtx4090* | 4 | 70% |
| 11 | sn67 Harnyx | 65.4 | 2.90 | 237 | cpu-small | 121 | 19% |
| 12 | sn111 Claims | 64.8 | 156 | 566 | rtx4090* | 4 | 43% |
| 13 | sn120 Affine | 64.6 | 152 | 152 = | rtx4090* | 10 | 10% |
| 14 | sn107 Minos | 63.4 | 92.59 | 7,917 | cpu-small | 20 | 80% |
| 15 | sn56 Gradients | 60.9 | 333 | 2,457 | a100-80 | 8 | 40% |
| 16 | sn2 DaniLabs | 60.3 | 40.84 | 198 | rtx4090* | 4 | 80% |
| 17 | sn82 Noah | 59.7 | 63.29 | 180 | rtx4090* | 76 | 4% |
| 18 | sn15 ORO | 58.2 | 1.20 | 3.30 | cpu-small | 45 | 98% |
| 19 | sn127 Zils | 57.9 | 19.27 | 35.75 | rtx4090 | 8 | 78% |
| 20 | sn23 Trishool | 54.9 | 1,572 | 1,572 = | cpu-small | 1 | 100% |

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
| wide (<30%) | 30 |
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 23 |
| captured (>90%) | 35 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 105 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-17T16:50 | sn25 | RELEASE | sn25 released v2026.12.17-1127213230 |
| 2026-12-17T16:50 | sn28 | RELEASE | sn28 released v0.6.15-dev |
| 2026-12-17T16:50 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Add AMD SEV-SNP verification of KubeTEE A |
| 2026-12-17T16:50 | sn28 | README_TASK_DIFF | sn28 README task/scoring sections changed |
| 2026-12-17T16:50 | sn42 | RELEASE | sn42 released v0.6.61 |
| 2026-12-17T16:50 | sn51 | RELEASE | sn51 released executor-v1.219 |
| 2026-12-17T16:50 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8287 - [P4] Validator: fail a create  |
| 2026-12-17T16:50 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-17T16:50 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Register 90 isolated sales workflow evalu |
| 2026-12-17T16:50 | sn75 | RELEASE | sn75 released testnet/v5/step7-92035 |
| 2026-12-17T16:50 | sn76 | RELEASE | sn76 released External Nitro Host Kit 0.0.19.2 (78e4ea5d2308, E2BIG st |
| 2026-12-17T16:50 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: feat(models): one model registry for ever |
| 2026-12-17T16:50 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Pause existing challenges while readmitt |
| 2026-12-17T10:25 | sn2 | SCORING_COMMIT | sn2 commit touches scoring: Credit all verified video duration across  |
| 2026-12-17T10:25 | sn25 | RELEASE | sn25 released v2026.12.16-1126789500 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

