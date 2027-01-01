# Subnet watch — dashboard

_snapshot 2027-01-01T01:21:03Z · block 9845702 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 50 of 146

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 146 | everything on chain |
| Pays miners at all | 113 | `miner_burn` < 0.99 |
| Ranked | 112 | passed every gate |
| **Positive margin** | **50** | income beats machine cost |
| New events this window | 3 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 89 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 4 | `█` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 7 | `██` |
| ≥0.99 dead | 33 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 111 | 179 | cpu-small | 7 | 22% |
| 2 | sn116 Carbon | 72.6 | 1,625 | 1,835 | rtx4090* | 5 | 32% |
| 3 | sn53 engy | 71.4 | 1,118 | 2,407 | rtx4090 | 7 | 41% |
| 4 | sn39 Kokoah | 67.8 | 379 | 932 | rtx4090* | 8 | 28% |
| 5 | sn120 Affine | 67.4 | 346 | 984 | rtx4090* | 15 | 15% |
| 6 | sn3 Teutonic | 67 | 304 | 1,232 | rtx4090* | 8 | 35% |
| 7 | sn67 Harnyx | 66.5 | 4.13 | 205 | cpu-small | 111 | 23% |
| 8 | sn91 cascade | 64.6 | 151 | 415 | rtx4090* | 5 | 40% |
| 9 | sn35 TTedu | 60 | 510 | 911 | cpu-small | 7 | 34% |
| 10 | sn56 Gradients | 59.4 | 211 | 1,949 | a100-80 | 5 | 34% |
| 11 | sn1 Apex | 55 | 294 | 420 | rtx4090* | 4 | 57% |
| 12 | sn97 Ingot | 54.3 | 6.66 | 1,263 | rtx4090* | 21 | 34% |
| 13 | sn5 Hone | 54.1 | 11.60 | 28.95 | rtx4090* | 245 | 1% |
| 14 | sn102 ConnitoAI | 53.8 | 206 | 206 = | rtx4090* | 4 | 25% |
| 15 | sn141 TensorArx | 53.3 | 3,779 | 4,913 | rtx4090* | 2 | 65% |
| 16 | sn114 bitts.io | 52.7 | 76.73 | 5,017 | cpu-small | 10 | 54% |
| 17 | sn107 Minos | 51.5 | 68.72 | 5,898 | cpu-small | 20 | 80% |
| 18 | sn92 REAX | 51.1 | 96.19 | 96.68 | rtx4090 | 8 | 90% |
| 19 | sn129 Microtensor | 50 | n/a | n/a | cpu-small | 1 | 100% |
| 20 | sn133 signet | 50 | n/a | n/a | cpu-small | 1 | 100% |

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
| wide (<30%) | 22 |
| concentrated (30–60%) | 24 |
| dominated (60–90%) | 22 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 109 |
| README keywords (GUESS) | 15 |
| min_compute.yml (curated) | 14 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2027-01-01T01:21 | sn25 | RELEASE | sn25 released v2026.12.31-1139544630 |
| 2027-01-01T01:21 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: 0.17.3: v6 validators load a polluted bac |
| 2027-01-01T01:21 | sn136 | BURN_DROP | sn136 burn fell 0.992 -> 0.988 - miners can earn again |
| 2026-12-31T20:03 | sn25 | README_TASK_DIFF | sn25 README task/scoring sections changed |
| 2026-12-31T20:03 | sn32 | SCORING_COMMIT | sn32 commit touches scoring: validator: pin the detector leaderboard's |
| 2026-12-31T20:03 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9270 - [P2] Validator: a failed delet |
| 2026-12-31T12:10 | sn26 | RELEASE | sn26 released Pocket 0.1.2 for macOS |
| 2026-12-31T12:10 | sn28 | RELEASE | sn28 released v0.6.25-dev |
| 2026-12-31T12:10 | sn28 | SCORING_COMMIT | sn28 commit touches scoring: Verify Chutes sek8s v1.6 workload-bound e |
| 2026-12-31T12:10 | sn51 | RELEASE | sn51 released executor-v1.242 |
| 2026-12-31T12:10 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9293 - Validator: the log of a slow i |
| 2026-12-31T12:10 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-31T12:10 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: fix(laneb): harden the judge-pod transpor |
| 2026-12-31T12:10 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Patch gateway, provider, registry and TL |
| 2026-12-31T03:55 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Merge the validator's repair for votes an |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

