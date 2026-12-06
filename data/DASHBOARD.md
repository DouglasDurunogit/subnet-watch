# Subnet watch — dashboard

_snapshot 2026-12-06T17:21:30Z · block 9664458 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 56 of 134

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 134 | everything on chain |
| Pays miners at all | 112 | `miner_burn` < 0.99 |
| Ranked | 112 | passed every gate |
| **Positive margin** | **56** | income beats machine cost |
| New events this window | 10 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 80 | `████████████████████████████` |
| 0–0.2 | 7 | `██` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 4 | `█` |
| 0.6–0.8 | 7 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 22 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn129 Microtensor | 79.8 | 151 | 259 | cpu-small | 8 | 30% |
| 2 | sn42 CADmind | 79 | 123 | 157 | cpu-small | 8 | 17% |
| 3 | sn35 TTedu | 74.1 | 980 | 980 = | cpu-small | 5 | 48% |
| 4 | sn3 Teutonic | 72.1 | 1,410 | 1,410 = | rtx4090* | 4 | 40% |
| 5 | sn14 Cacheon | 69.5 | 644 | 976 | rtx4090* | 5 | 28% |
| 6 | sn11 TrajectoryRL | 68.4 | 466 | 1,571 | rtx4090* | 7 | 36% |
| 7 | sn1 Apex | 67.9 | 390 | 450 | rtx4090* | 4 | 54% |
| 8 | sn67 Harnyx | 66.1 | 3.69 | 242 | cpu-small | 112 | 25% |
| 9 | sn39 Kokoah | 65.3 | 184 | 705 | rtx4090* | 12 | 44% |
| 10 | sn111 Claims | 64.9 | 163 | 592 | rtx4090* | 4 | 43% |
| 11 | sn107 Minos | 62.2 | 71.19 | 6,108 | cpu-small | 20 | 80% |
| 12 | sn56 Gradients | 61.9 | 448 | 2,258 | a100-80 | 8 | 37% |
| 13 | sn28 SayGM | 59.6 | 35.39 | 662 | rtx4090* | 129 | 7% |
| 14 | sn53 engy | 58.5 | 845 | 5,274 | rtx4090 | 8 | 39% |
| 15 | sn127 Zils | 57.2 | 15.33 | 31.04 | rtx4090 | 7 | 84% |
| 16 | sn120 Affine | 56.8 | 16,922 | 16,922 = | rtx4090* | 1 | 100% |
| 17 | sn4 Targon | 56.7 | 16,222 | 16,222 = | rtx4090* | 2 | 68% |
| 18 | sn76 Ormas | 54.6 | 6.64 | 6.75 | rtx4090* | 4 | 97% |
| 19 | sn116 Carbon | 53 | 3,302 | 3,302 = | rtx4090* | 2 | 50% |
| 20 | sn124 Swarm | 52.1 | 131 | 928 | rtx4090* | 13 | 30% |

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
| wide (<30%) | 28 |
| concentrated (30–60%) | 28 |
| dominated (60–90%) | 24 |
| captured (>90%) | 30 |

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
| 2026-12-06T17:21 | sn25 | RELEASE | sn25 released v2026.12.6-1117746850 |
| 2026-12-06T17:21 | sn42 | RELEASE | sn42 released v0.6.37 |
| 2026-12-06T17:21 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: miner: a final pass before the submit, an |
| 2026-12-06T17:21 | sn42 | README_TASK_DIFF | sn42 README task/scoring sections changed |
| 2026-12-06T17:21 | sn70 | BURN_DROP | sn70 burn fell 1.000 -> 0.787 - miners can earn again |
| 2026-12-06T17:21 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Validator: --no-reward-hotkey keeps a min |
| 2026-12-06T17:21 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(contracts): a task with nobody under  |
| 2026-12-06T17:21 | sn92 | SCORING_COMMIT | sn92 commit touches scoring: Verify D1 recipe and source pins in Forec |
| 2026-12-06T17:21 | sn93 | SCORING_COMMIT | sn93 commit touches scoring: feat(validator): run the prompt-injection |
| 2026-12-06T17:21 | sn129 | SCORING_COMMIT | sn129 commit touches scoring: Grade without the probe, scale uncapped  |
| 2026-12-06T08:17 | sn25 | RELEASE | sn25 released v2026.12.5-1117331940 |
| 2026-12-06T08:17 | sn82 | SCORING_COMMIT | sn82 commit touches scoring: Keep validator score evidence under the c |
| 2026-12-06T08:17 | sn92 | SCORING_COMMIT | sn92 commit touches scoring: Document benchmark-family fidelity in the |
| 2026-12-06T08:17 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Mark v1 miner docs outdated; label the z |
| 2026-12-06T08:17 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Normalize Qwen4 reasoning effort before  |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

