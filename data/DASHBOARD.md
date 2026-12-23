# Subnet watch — dashboard

_snapshot 2026-12-23T07:36:22Z · block 9783911 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 55 of 142

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 142 | everything on chain |
| Pays miners at all | 119 | `miner_burn` < 0.99 |
| Ranked | 119 | passed every gate |
| **Positive margin** | **55** | income beats machine cost |
| New events this window | 6 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 91 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 4 | `█` |
| 0.8–0.99 | 10 | `███` |
| ≥0.99 dead | 23 | `███████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.7 | 113 | 185 | cpu-small | 7 | 20% |
| 2 | sn121 sundae_bar | 72.9 | 681 | 681 = | cpu-small | 2 | 50% |
| 3 | sn116 Carbon | 68.8 | 512 | 974 | rtx4090* | 10 | 16% |
| 4 | sn53 engy | 67.2 | 322 | 3,102 | rtx4090 | 9 | 57% |
| 5 | sn137 Prexon AI | 66.4 | 253 | 365 | rtx4090* | 4 | 70% |
| 6 | sn39 Kokoah | 66.3 | 244 | 904 | rtx4090* | 12 | 21% |
| 7 | sn67 Harnyx | 64.3 | 1.99 | 104 | cpu-small | 134 | 10% |
| 8 | sn91 cascade | 64 | 125 | 465 | rtx4090* | 5 | 40% |
| 9 | sn107 Minos | 63.2 | 89.67 | 7,649 | cpu-small | 20 | 80% |
| 10 | sn3 Teutonic | 62.9 | 89.22 | 525 | rtx4090* | 16 | 15% |
| 11 | sn2 DaniLabs | 61.5 | 57.31 | 70.23 | rtx4090* | 5 | 81% |
| 12 | sn56 Gradients | 61.3 | 372 | 2,618 | a100-80 | 10 | 38% |
| 13 | sn97 Ingot | 60 | 1,325 | 1,417 | rtx4090* | 4 | 34% |
| 14 | sn35 TTedu | 58.5 | 324 | 324 = | cpu-small | 7 | 29% |
| 15 | sn111 Claims | 57.7 | 18.75 | 86.20 | rtx4090* | 4 | 89% |
| 16 | sn28 SayGM | 57.2 | 18.26 | 388 | rtx4090* | 136 | 11% |
| 17 | sn114 bitts.io | 56.7 | 214 | 4,451 | cpu-small | 10 | 54% |
| 18 | sn1 Apex | 56.2 | 415 | 435 | rtx4090* | 4 | 55% |
| 19 | sn82 Noah | 55.4 | 53.36 | 223 | rtx4090* | 79 | 5% |
| 20 | sn23 Trishool | 54.6 | 1,438 | 1,438 = | cpu-small | 1 | 100% |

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
| concentrated (30–60%) | 29 |
| dominated (60–90%) | 20 |
| captured (>90%) | 40 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 107 |
| README keywords (GUESS) | 14 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-23T07:36 | sn25 | RELEASE | sn25 released v2026.12.22-1131888770 |
| 2026-12-23T07:36 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: miner: the systemd unit test clears the T |
| 2026-12-23T07:36 | sn51 | RELEASE | sn51 released executor-v1.227 |
| 2026-12-23T07:36 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-8729 - [P4] Validator: power limit, d |
| 2026-12-23T07:36 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-23T07:36 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Verify private error receipts and reject  |
| 2026-12-23T01:17 | sn34 | SCORING_COMMIT | sn34 commit touches scoring: Resolve Sybil Chat and namespaced model I |
| 2026-12-23T01:17 | sn42 | RELEASE | sn42 released v0.6.65 |
| 2026-12-23T01:17 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: validator: the gate takes a spot check's  |
| 2026-12-23T01:17 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #2171 from leadpoet/co |
| 2026-12-23T01:17 | sn120 | SCORING_COMMIT | sn120 commit touches scoring: Align miner documentation with continuou |
| 2026-12-23T01:17 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Keep sparse-traffic eligibility for one  |
| 2026-12-23T01:17 | sn142 | SCORING_COMMIT | sn142 commit touches scoring: fix(security): isolate miner venv, harde |
| 2026-12-22T20:49 | sn28 | RELEASE | sn28 released v0.6.21 |
| 2026-12-22T20:49 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Render Phala's managed init script into t |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

