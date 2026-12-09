# Subnet watch — dashboard

_snapshot 2026-12-09T15:34:32Z · block 9685521 · run_status **ok**_

> Numbers here are quotable. Income is always `competitive_miner_usd_day` —
> the best miner that is neither the owner nor validator-permitted.

## The one number

# 63 of 135

subnets are worth looking at: not 100% burned, registration open, and the
competitive miner out-earns the cheapest machine that meets the requirement.

| | count | meaning |
|---|---:|---|
| Total subnets | 135 | everything on chain |
| Pays miners at all | 116 | `miner_burn` < 0.99 |
| Ranked | 116 | passed every gate |
| **Positive margin** | **63** | income beats machine cost |
| New events this window | 15 | see ALARMS.md |

![viability funnel](charts/funnel.svg)

## Where miner emission goes

The distribution is bimodal — subnets either burn nothing or burn everything.
There is very little middle ground, which is why burn is a gate and not a score.

| miner_burn | subnets | |
|---|---:|---|
| 0 (none) | 87 | `████████████████████████████` |
| 0–0.2 | 6 | `██` |
| 0.2–0.4 | 4 | `█` |
| 0.4–0.6 | 6 | `██` |
| 0.6–0.8 | 5 | `██` |
| 0.8–0.99 | 8 | `███` |
| ≥0.99 dead | 19 | `██████` |

![burn distribution](charts/burn.svg)

## Top 20

| # | subnet | score | net $/day (median) | ceiling $/day | machine | earners | top-1 share |
|---:|---|---:|---:|---:|---|---:|---:|
| 1 | sn42 CADmind | 78.6 | 109 | 185 | cpu-small | 8 | 21% |
| 2 | sn129 Microtensor | 76 | 1,715 | 1,715 = | cpu-small | 1 | 100% |
| 3 | sn116 Carbon | 74.2 | 2,557 | 2,557 = | rtx4090* | 4 | 25% |
| 4 | sn3 Teutonic | 73.4 | 2,075 | 3,465 | rtx4090* | 3 | 50% |
| 5 | sn97 Ingot | 71.5 | 1,176 | 1,176 = | rtx4090* | 3 | 33% |
| 6 | sn53 engy | 68.4 | 469 | 3,356 | rtx4090 | 12 | 29% |
| 7 | sn1 Apex | 68.2 | 429 | 450 | rtx4090* | 4 | 53% |
| 8 | sn14 Cacheon | 67.3 | 331 | 2,728 | rtx4090* | 5 | 72% |
| 9 | sn39 Kokoah | 66.4 | 255 | 1,207 | rtx4090* | 12 | 33% |
| 10 | sn107 Minos | 63 | 85.41 | 7,311 | cpu-small | 20 | 80% |
| 11 | sn67 Harnyx | 62.4 | 0.85 | 338 | cpu-small | 126 | 36% |
| 12 | sn56 Gradients | 61.9 | 439 | 2,211 | a100-80 | 8 | 37% |
| 13 | sn15 ORO | 61.7 | 1.97 | 4.56 | cpu-small | 57 | 97% |
| 14 | sn121 sundae_bar | 61.1 | 701 | 701 = | cpu-small | 2 | 50% |
| 15 | sn7 Tensorader | 60.6 | 47.16 | 130 | rtx4090* | 21 | 10% |
| 16 | sn127 Zils | 57.2 | 15.31 | 31.00 | rtx4090 | 7 | 84% |
| 17 | sn120 Affine | 56.7 | 16,274 | 16,274 = | rtx4090* | 1 | 100% |
| 18 | sn4 Targon | 56.7 | 16,144 | 16,144 = | rtx4090* | 3 | 69% |
| 19 | sn23 Trishool | 55.6 | 1,956 | 1,956 = | cpu-small | 1 | 100% |
| 20 | sn61 RedTeam | 55.4 | 9.87 | 13.06 | rtx4090* | 111 | 1% |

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
| wide (<30%) | 29 |
| concentrated (30–60%) | 27 |
| dominated (60–90%) | 24 |
| captured (>90%) | 34 |

## Hardware evidence quality

Most subnets do not state a requirement anywhere machine-readable, so their
margin assumes a default box. Treat those as indicative.

| basis | subnets |
|---|---:|
| no evidence | 101 |
| README keywords (GUESS) | 13 |
| min_compute.yml (curated) | 13 |
| code-submission (validator runs it) | 8 |

## Recent changes (last 7 days)

| when | subnet | class | what |
|---|---|---|---|
| 2026-12-09T15:35 | sn23 | BURN_DROP | sn23 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-09T15:35 | sn25 | RELEASE | sn25 released v2026.12.8-1119934620 |
| 2026-12-09T15:35 | sn25 | SCORING_COMMIT | sn25 commit touches scoring: Add cli/operatorlist: the owner's tool to |
| 2026-12-09T15:35 | sn42 | RELEASE | sn42 released v0.6.44 |
| 2026-12-09T15:35 | sn42 | SCORING_COMMIT | sn42 commit touches scoring: miner: a model provider's error is never  |
| 2026-12-09T15:35 | sn51 | RELEASE | sn51 released lium-protocol-v2.20.0 |
| 2026-12-09T15:35 | sn51 | SCORING_COMMIT | sn51 commit touches scoring: DAH-7308 - [P1] Validator: a gone pod con |
| 2026-12-09T15:35 | sn67 | SCORING_COMMIT | sn67 commit touches scoring: chore(validator): bump repo-owned validat |
| 2026-12-09T15:35 | sn71 | SCORING_COMMIT | sn71 commit touches scoring: Exempt evaluation route sets from P8 corr |
| 2026-12-09T15:35 | sn78 | SCORING_COMMIT | sn78 commit touches scoring: Docs: subnet 78 on mainnet, testnet 554 k |
| 2026-12-09T15:35 | sn81 | SCORING_COMMIT | sn81 commit touches scoring: Retry validated payout extrinsics after a |
| 2026-12-09T15:35 | sn111 | SCORING_COMMIT | sn111 commit touches scoring: Use parallel verification with the stand |
| 2026-12-09T15:35 | sn116 | SCORING_COMMIT | sn116 commit touches scoring: Enable SN116 Carbon-JAX v3 challenges in |
| 2026-12-09T15:35 | sn130 | BURN_DROP | sn130 burn fell 1.000 -> 0.000 - miners can earn again |
| 2026-12-09T15:35 | sn132 | SCORING_COMMIT | sn132 commit touches scoring: Merge pull request #16 from kitani-inc/c |

---

_Regenerated every sweep. Charts are SVG and follow the same numbers._

