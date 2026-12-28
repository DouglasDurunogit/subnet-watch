# Subnet watch — dashboard

_snapshot 2026-12-28T17:04:26Z · block 9822751 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 52 of 145

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 145 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **52** | income beats machine cost |
| New events this window | 19 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 88 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 5 | `██` |
| 0.4–0.6 | 5 | `██` |
| 0.6–0.8 | 7 | `██` |
| 0.8–0.99 | 6 | `██` |
| ≥0.99 dead | 29 | `█████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 110 | 184 | cpu-small | 8 | 19% |
| 2 | sn120 Affine | 72.7 | 1,661 | 3,473 | rtx4090* | 5 | 44% |
| 3 | sn35 TTedu | 71 | 386 | 439 | cpu-small | 9 | 63% |
| 4 | sn116 Carbon | 69.8 | 690 | 2,415 | rtx4090* | 5 | 37% |
| 5 | sn67 Harnyx | 69 | 8.79 | 47.92 | cpu-small | 61 | 31% |
| 6 | sn34 Yugos | 68.8 | 525 | 4,526 | rtx4090* | 3 | 85% |
| 7 | sn91 cascade | 66.1 | 234 | 448 | rtx4090* | 5 | 40% |
| 8 | sn137 Prexon AI | 64.1 | 129 | 188 | rtx4090* | 4 | 70% |
| 9 | sn107 Minos | 62.9 | 84.15 | 7,204 | cpu-small | 20 | 80% |
| 10 | sn97 Ingot | 61.2 | 53.08 | 1,426 | rtx4090* | 18 | 34% |
| 11 | sn53 engy | 60 | 1,297 | 2,686 | rtx4090 | 6 | 50% |
| 12 | sn127 Zils | 59.1 | 27.62 | 96.37 | rtx4090 | 7 | 69% |
| 13 | sn28 SayGM | 58.3 | 24.55 | 754 | rtx4090* | 140 | 8% |
| 14 | sn39 Kokoah | 57.1 | 548 | 1,287 | rtx4090* | 9 | 32% |
| 15 | sn3 Teutonic | 56.4 | 12.00 | 1,802 | rtx4090* | 18 | 44% |
| 16 | sn2 DaniLabs | 56.2 | 11.06 | 88.03 | rtx4090* | 6 | 81% |
| 17 | sn141 TensorArx | 54.3 | 5,738 | 8,265 | rtx4090* | 2 | 72% |
| 18 | sn1 Apex | 54.1 | 223 | 458 | rtx4090* | 4 | 65% |
| 19 | sn11 TrajectoryRL | 53.6 | 193 | 505 | rtx4090* | 26 | 10% |
| 20 | sn135 Layer 1 | 53.2 | 3,608 | 3,608 = | rtx4090* | 2 | 76% |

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
| wide (<30%) | 21 |
| concentrated (30–60%) | 26 |
| dominated (60–90%) | 26 |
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
| 2026-12-28T17:04 | sn21 | SCORING_COMMIT | sn21 commit touches scoring: docs(rewards): the operator-run miners ar |
| 2026-12-28T17:04 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: The validator's authentication and proof  |
| 2026-12-28T17:04 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: docs: miner docs and reference prompts fo |
| 2026-12-28T17:04 | sn51 | RELEASE | sn51 released miner-v1.014 |
| 2026-12-28T17:04 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9023 - [P2] Validator: a good node ke |
| 2026-12-28T17:04 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Miner docs: current validator hotkey (#15 |
| 2026-12-28T17:04 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-28T17:04 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Bind 1252 to its original batch and verif |
| 2026-12-28T17:04 | sn76 | RELEASE | sn76 released v0.0.9 — Non-fatal verifying progress heartbeats |
| 2026-12-28T17:04 | sn76 | SCORING_COMMIT | sn76 commit touches scoring: release: v0.0.9 — make renew=False verify |
| 2026-12-28T17:04 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: fix(market): one engine counts once, what |
| 2026-12-28T17:04 | sn90 | SCORING_COMMIT | sn90 commit touches scoring: docs: correct the validator, release and  |
| 2026-12-28T17:04 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: scoring: treat near-zero-target channels  |
| 2026-12-28T17:04 | sn93 | BURN_DROP | sn93 burn fell 1.000 -> 0.020 - miners can earn again |
| 2026-12-28T17:04 | sn97 | SCORING_COMMIT | sn97 commit touches scoring: feat(web): a Models page; benchmark score |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

