# Subnet watch — dashboard

_snapshot 2026-12-10T05:58:28Z · block 9689841 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 64 of 136

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 136 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **64** | income beats machine cost |
| New events this window | 22 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 88 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 4 | `█` |
| 0.6–0.8 | 6 | `██` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 17 | `█████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.3 | 102 | 196 | cpu-small | 8 | 23% |
| 2 | sn133 signet | 76.9 | 2,244 | 2,244 = | cpu-small | 1 | 100% |
| 3 | sn116 Carbon | 73.3 | 1,995 | 1,995 = | rtx4090* | 4 | 25% |
| 4 | sn3 Teutonic | 73.3 | 1,990 | 3,322 | rtx4090* | 3 | 50% |
| 5 | sn120 Affine | 72.5 | 1,582 | 1,582 = | rtx4090* | 10 | 10% |
| 6 | sn97 Ingot | 71.5 | 1,151 | 1,151 = | rtx4090* | 3 | 33% |
| 7 | sn53 engy | 68.3 | 443 | 3,168 | rtx4090 | 12 | 29% |
| 8 | sn102 ConnitoAI | 67.1 | 310 | 310 = | rtx4090* | 4 | 25% |
| 9 | sn67 Harnyx | 64.9 | 2.50 | 135 | cpu-small | 134 | 14% |
| 10 | sn39 Kokoah | 64.5 | 143 | 782 | rtx4090* | 16 | 21% |
| 11 | sn107 Minos | 62.9 | 83.34 | 7,136 | cpu-small | 20 | 80% |
| 12 | sn15 ORO | 61.8 | 1.99 | 5,664 | cpu-small | 55 | 97% |
| 13 | sn56 Gradients | 61.5 | 395 | 2,166 | a100-80 | 8 | 37% |
| 14 | sn14 Cacheon | 60.9 | 48.41 | 71.09 | rtx4090* | 5 | 94% |
| 15 | sn7 Tensorader | 60.7 | 48.57 | 88.03 | rtx4090* | 21 | 7% |
| 16 | sn127 Zils | 57 | 14.61 | 29.84 | rtx4090 | 7 | 84% |
| 17 | sn4 Targon | 56.7 | 15,855 | 15,855 = | rtx4090* | 3 | 69% |
| 18 | sn1 Apex | 56.2 | 414 | 427 | rtx4090* | 4 | 54% |
| 19 | sn23 Trishool | 55.5 | 1,916 | 1,916 = | cpu-small | 1 | 100% |
| 20 | sn28 SayGM | 55.2 | 10.48 | 1,350 | rtx4090* | 131 | 27% |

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
| wide (<30%) | 33 |
| concentrated (30–60%) | 24 |
| dominated (60–90%) | 24 |
| captured (>90%) | 35 |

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
| 2026-12-10T05:58 | sn15 | RELEASE | sn15 released v3.0.11 |
| 2026-12-10T05:58 | sn15 | SCORING_COMMIT | sn15 commit touches scoring: feat(validator): count run model spend at |
| 2026-12-10T05:58 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge fix/server-fixture-inert-validator- |
| 2026-12-10T05:58 | sn34 | SCORING_COMMIT | sn34 commit touches scoring: Merge pull request #67 from BitMind-AI/do |
| 2026-12-10T05:58 | sn37 | SCORING_COMMIT | sn37 commit touches scoring: Keep finalized miner reads working across |
| 2026-12-10T05:58 | sn37 | README_TASK_DIFF | sn37 README task/scoring sections changed |
| 2026-12-10T05:58 | sn42 | RELEASE | sn42 released v0.6.45 |
| 2026-12-10T05:58 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: validator: every job has 360 minutes, and |
| 2026-12-10T05:58 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7852 - [P2] Validator port probes sta |
| 2026-12-10T05:58 | sn55 | SCORING_COMMIT | sn55 commit touches scoring: feat(rd): public example panel and catalo |
| 2026-12-10T05:58 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-10T05:58 | sn70 | RELEASE | sn70 released validator-v0.14.0 (Protocol v5.3) |
| 2026-12-10T05:58 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Cache verified content-addressed objects  |
| 2026-12-10T05:58 | sn72 | BURN_DROP | sn72 burn fell 1.000 -> 0.825 - miners can earn again |
| 2026-12-10T05:58 | sn111 | SCORING_COMMIT | sn111 commit touches scoring: Apply keyed response envelopes consisten |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

