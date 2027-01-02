# Subnet watch — dashboard

_snapshot 2027-01-02T10:12:18Z · block 9855558 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 49 of 147

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 147 | everything on chain |
| Pays miners at all | 114 | `miner_burn` < 0.99 |
| Ranked | 113 | passed every gate |
| **Positive margin** | **49** | income beats machine cost |
| New events this window | 1 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 89 | `████████████████████████████` |
| 0–0.2 | 4 | `█` |
| 0.2–0.4 | 6 | `██` |
| 0.4–0.6 | 2 | `█` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 33 | `██████████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.2 | 98.54 | 168 | cpu-small | 7 | 22% |
| 2 | sn53 engy | 72.3 | 1,473 | 2,369 | rtx4090 | 7 | 41% |
| 3 | sn116 Carbon | 72.3 | 1,467 | 1,747 | rtx4090* | 5 | 34% |
| 4 | sn120 Affine | 68.2 | 432 | 1,827 | rtx4090* | 10 | 31% |
| 5 | sn39 Kokoah | 67.4 | 343 | 762 | rtx4090* | 8 | 25% |
| 6 | sn67 Harnyx | 66.2 | 3.80 | 260 | cpu-small | 118 | 31% |
| 7 | sn56 Gradients | 64.5 | 967 | 1,881 | a100-80 | 5 | 32% |
| 8 | sn3 Teutonic | 61.6 | 58.95 | 1,201 | rtx4090* | 8 | 37% |
| 9 | sn35 TTedu | 60.5 | 585 | 1,094 | cpu-small | 10 | 25% |
| 10 | sn11 Stator | 57.8 | 18.62 | 52.87 | rtx4090* | 21 | 90% |
| 11 | sn81 Reliquary | 56 | 10.57 | 17.50 | rtx4090* | 6 | 90% |
| 12 | sn141 TensorArx | 53 | 3,361 | 4,573 | rtx4090* | 2 | 68% |
| 13 | sn5 Hone | 52.9 | 10.50 | 26.66 | rtx4090* | 246 | 1% |
| 14 | sn114 bitts.io | 52.6 | 75.51 | 4,929 | cpu-small | 10 | 54% |
| 15 | sn102 ConnitoAI | 51.8 | 111 | 111 = | rtx4090* | 6 | 25% |
| 16 | sn107 Minos | 51.3 | 64.26 | 5,521 | cpu-small | 20 | 80% |
| 17 | sn92 REAX | 50.8 | 88.33 | 88.33 = | rtx4090 | 8 | 90% |
| 18 | sn97 Ingot | 50.7 | 2.14 | 368 | rtx4090* | 21 | 34% |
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
| wide (<30%) | 23 |
| concentrated (30–60%) | 22 |
| dominated (60–90%) | 23 |
| captured (>90%) | 38 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 110 |
| README keywords (GUESS) | 15 |
| min_compute.yml (curated) | 14 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2027-01-02T10:12 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-9336 - [P3] Validator: the rented Sys |
| 2027-01-02T02:57 | sn76 | RELEASE | sn76 released v0.0.10 — 512 MiB Graded verifier catalog (sha256:4d4b43 |
| 2027-01-02T02:57 | sn76 | SCORING_COMMIT | sn76 commit touches scoring: release: v0.0.10 — sync 512 MiB Graded ve |
| 2027-01-01T22:41 | sn11 | SCORING_COMMIT | sn11 commit touches scoring: Rails v3: the miners' pool is 10% of the  |
| 2027-01-01T22:41 | sn83 | RELEASE | sn83 released v0.0.19 |
| 2027-01-01T16:57 | sn11 | RELEASE | sn11 released v1.1.0 |
| 2027-01-01T16:57 | sn11 | SCORING_COMMIT | sn11 commit touches scoring: Validator v1.1.0: accepts rails v3 (the m |
| 2027-01-01T16:57 | sn56 | SCORING_COMMIT | sn56 commit touches scoring: Roadmap: classification task in text roun |
| 2027-01-01T16:57 | sn83 | RELEASE | sn83 released v0.0.18 |
| 2027-01-01T16:57 | sn142 | SCORING_COMMIT | sn142 commit touches scoring: feat(sdk): retrain reference miner proto |
| 2027-01-01T16:57 | sn147 | NEW_SUBNET | NEW SUBNET sn147 "glagolitic_ljudije" first seen |
| 2027-01-01T08:43 | sn70 | RELEASE | sn70 released validator-v0.17.4 |
| 2027-01-01T08:43 | sn91 | SCORING_COMMIT | sn91 commit touches scoring: fix(integrity): signed / miner-visible in |
| 2027-01-01T01:21 | sn25 | RELEASE | sn25 released v2026.12.31-1139544630 |
| 2027-01-01T01:21 | sn70 | SCORING_COMMIT | sn70 commit touches scoring: 0.17.3: v6 validators load a polluted bac |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

