# Subnet watch — dashboard

_snapshot 2026-11-30T13:24:07Z · block 9620081 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 58 of 131

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 131 | everything on chain |
| Pays miners at all | 110 | `miner_burn` < 0.99 |
| Ranked | 110 | passed every gate |
| **Positive margin** | **58** | income beats machine cost |
| New events this window | 14 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 77 | `████████████████████████████` |
| 0–0.2 | 5 | `██` |
| 0.2–0.4 | 3 | `█` |
| 0.4–0.6 | 7 | `███` |
| 0.6–0.8 | 9 | `███` |
| 0.8–0.99 | 9 | `███` |
| ≥0.99 dead | 21 | `████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 81.4 | 226 | 226 = | cpu-small | 5 | 20% |
| 2 | sn107 Minos | 76.8 | 83.92 | 7,183 | cpu-small | 20 | 80% |
| 3 | sn35 TTedu | 76.7 | 2,127 | 2,127 = | cpu-small | 3 | 70% |
| 4 | sn116 Carbon | 74.9 | 3,213 | 3,213 = | rtx4090* | 3 | 47% |
| 5 | sn121 sundae_bar | 73.7 | 863 | 863 = | cpu-small | 2 | 50% |
| 6 | sn14 Cacheon | 72.8 | 1,706 | 2,660 | rtx4090* | 3 | 58% |
| 7 | sn53 engy | 69.1 | 574 | 2,924 | rtx4090 | 8 | 49% |
| 8 | sn61 RedTeam | 67.4 | 338 | 886 | rtx4090* | 5 | 40% |
| 9 | sn111 Claims | 65.7 | 206 | 742 | rtx4090* | 4 | 43% |
| 10 | sn39 Kokoah | 65.1 | 174 | 289 | rtx4090* | 9 | 47% |
| 11 | sn124 Swarm | 64.3 | 142 | 784 | rtx4090* | 10 | 33% |
| 12 | sn15 ORO | 63.9 | 4.62 | 7,763 | cpu-small | 73 | 95% |
| 13 | sn67 Harnyx | 63.7 | 1.59 | 444 | cpu-small | 91 | 36% |
| 14 | sn66 conjectures | 61.8 | 62.69 | 824 | rtx4090* | 4 | 82% |
| 15 | sn3 Teutonic | 60.7 | 1,643 | 3,294 | rtx4090* | 4 | 40% |
| 16 | sn7 Tensorader | 60.3 | 45.03 | 612 | rtx4090* | 35 | 11% |
| 17 | sn127 Zils | 58.4 | 22.34 | 42.70 | rtx4090 | 6 | 86% |
| 18 | sn120 Affine | 57.2 | 19,798 | 19,798 = | rtx4090* | 1 | 100% |
| 19 | sn25 UR | 54.9 | 7.24 | 40.92 | rtx4090* | 12 | 45% |
| 20 | sn38 ChronoLLM | 54.2 | 101 | 256 | cpu-small | 6 | 53% |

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
| concentrated (30–60%) | 31 |
| dominated (60–90%) | 23 |
| captured (>90%) | 28 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 99 |
| README keywords (GUESS) | 12 |
| min_compute.yml (curated) | 12 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-11-30T13:24 | sn14 | SCORING_COMMIT | sn14 commit touches scoring: docs: verify the eval-cost wallet before  |
| 2026-11-30T13:24 | sn27 | SCORING_COMMIT | sn27 commit touches scoring: Merge pull request #3 from Komms-protocol |
| 2026-11-30T13:24 | sn32 | SCORING_COMMIT | sn32 commit touches scoring: humanizer/: sync with the evaluator (Cher |
| 2026-11-30T13:24 | sn35 | SCORING_COMMIT | sn35 commit touches scoring: The changelog and the guides: a reward on |
| 2026-11-30T13:24 | sn51 | RELEASE | sn51 released executor-v1.204 |
| 2026-11-30T13:24 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7229 - [P4] Validation: an unproven n |
| 2026-11-30T13:24 | sn70 | RELEASE | sn70 released validator-v0.10.0 |
| 2026-11-30T13:24 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Merge pull request #1486 from leadpoet/pe |
| 2026-11-30T13:24 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Merge pull request #614 from reliquadotai |
| 2026-11-30T13:24 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: feat(bench): joint multivariate scoring f |
| 2026-11-30T13:24 | sn116 | RELEASE | sn116 released archive/pre-overhaul-2026-11-30 |
| 2026-11-30T13:24 | sn127 | RELEASE | sn127 released Release acb7f22 |
| 2026-11-30T13:24 | sn129 | SCORING_COMMIT | sn129 commit touches scoring: Pin validator build 85 (#249) |
| 2026-11-30T13:24 | sn131 | NEW_SUBNET | NEW SUBNET sn131 "ssa" first seen |
| 2026-11-30T02:52 | sn11 | RELEASE | sn11 released v1.0.1 |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

