# sn8 - Vanta (θ)

snapshot_utc: 2026-12-21T17:51:04Z  |  block: 9772584  |  row_status: ok

## Chain row

- miner_burn: **0.0**
- registration cost: 0.0005 TAO (0.08296500000000001 USD), open=True
- tempo: 360.0  |  max_uids: 256  |  active: 29  |  free: 0
- subnet age: 1152.1 days  |  registered at block 1477264
- weights_version: 199  |  mechanisms: 1

## Income (miner side)

- **competitive_miner_usd_day: 1.047707581836277** (uid 98) <- the only figure quotable as achievable
- median_miner_usd_day: 0.6984717212241849
- top_miner_usd_day: 21257.98683545807 (uid 117, owner=False, validator_permitted=True) <- NOT achievable if owner or permitted

## Incentive structure (display only - never scored)

- earners: 16  |  gini: 0.9283878040581834  |  top1_share: 0.93005133846718  |  top10_share: 0.9998472069429164
- owner_incentive_share: 0.0 (independent check on miner_burn; disagreement 0.0)

## Repository

- on-chain URL: `https://github.com/taoshidev/vanta-network`
- resolved URL: `https://github.com/taoshidev/vanta-network`
- status: **ok** 
- README: 15609 bytes, sha 20b213356dee1e2a
- latest release: (none) 
- last commit: 2026-12-20T23:58:57Z
- scoring-related commit: Read miners' burns on the collateral node first, and on the archive n… 2026-12-20T07:14:57Z

## Resources

- min_compute.yml present: False  |  unmodified template: False
- required: unknown (~[UNKNOWN] GB VRAM)  |  basis: **no evidence**
- cheapest satisfying machine: rtx4090 at 8.2192 USD/day  <- ASSUMED default box; no hardware evidence was found, so the margin below is indicative only
- net margin: -7.5207 USD/day  |  payback on registration: [UNKNOWN] days

## Score

- gate: **OK** 
- score: 39.3 (rank 56), confidence 0.85 - hardware requirement unknown
- components: income 0.0 / freshness 35.0 / resource 11.25 / registration 0.0
- freshness basis: SCORING_COMMIT 0.7d ago

## On-chain description

> The first decentralized & trustless liquidity and execution engine for prop firms and traders

## README excerpt (evidence for the brief)

```markdown
<p align="center">
  <a href="https://www.vantanetwork.io">
    <img width="385" alt="Vanta Network logo" src="https://www.taoshi.io/white-black.png">
  </a>
</p>

<div align='center'>

[![Discord Chat](https://img.shields.io/discord/1454234235677184004.svg)](https://discord.gg/vantatrading)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

</div>

<p align="center">
  <a href="https://www.vantanetwork.io">Vanta Network</a>
  ·
  <a href="https://www.vantatrading.io">Vanta Trading</a>
  ·
  <a href="#get-started">Installation</a>
  ·  
  <a href="https://www.vantanetwork.io/dashboard">Dashboard</a>
  ·
  <a href="https://x.com/VantaNetworkSN8">Twitter</a>
    ·
  <a href="https://www.bittensor.com">Bittensor</a>
</p>

---

<details>
  <summary>Table of contents</summary>
  <ol>
    <li><a href="#vanta-network">Vanta Network</a></li>
    <li><a href="#features">Features</a></li>
    <li><a href="#how-does-it-work">How does it work?</a></li>
    <li><a href="#eliminations">Eliminations</a></li>
    <li><a href="#network-terms">Network Terms</a></li>
    <li>
      <a href="#get-started">Get Started</a>
    </li>
    <li><a href="#building-a-strategy">Building a Strategy</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>

  </ol>
</details>

---

<details id='bittensor'>
  <summary>What is Bittensor?</summary>

Bittensor is a mining network, similar to Bitcoin, that includes built-in incentives designed to encourage computers to provide access to machine learning models in an efficient and censorship-resistant manner. Bittensor is comprised of Subnets, Miners, and Validators.

> Explain Like I'm Five

Bittensor is an API that connects machine learning models and incentivizes correctness through the power of the blockchain.

### Subnets

Subnets are decentralized networks of machines that collaborate to train and serve machine learning models.

### Miners

Miners run machine learning models. They send signals to the Validators.

### Validators

Validators recieve trade signals from Miners. Validators ensure trades are valid, store them, and track portfolio returns. 

</details>

<br />
<br />

# Vanta Network

**Decentralized prop trading on Bittensor Subnet 8.** Vanta Network, built by Taoshi, runs simulated
funded trading accounts. Validators evaluate every account by the open-source rules in this
repository, and rewards are paid on chain to the traders who perform. No approvals, no
middleman: a wallet is all it takes to start.

- **Traders (miners)** send LONG, SHORT and FLAT orders across 1,000+ markets (crypto, forex,
  equities, commodities and indices, including Hyperliquid perps) through the Vanta API, CLI
  or terminal.
- **Validators** price every order against live market data and track each account's positions,
  fees, drawdown and performance. An account that breaks a risk limit is eliminated.
- **Evaluation and funding:** a one-step challenge (10% profit target on equity, no time limit)
  leads to a funded account of up to \$100,000, with promotion to a pro account of up to \$1,000,000.
- **Prop firms and platforms (entities)** run many accounts under their own brand through the
  entity API ([Entity Miner docs](docs/entity_miner.md)).
- **Rewards** follow each account's realized performance, set weekly from the previous week's PnL
  and scaled by penalties.

> Trading and capital on Vanta Network are simulated. Rewards are not guaranteed. Nothing here is
> financial advice.

# Features

🛠️&nbsp;Open Source Strategy Building Techniques (In Our Taoshi Community)<br>
🫰&nbsp;Signals From a <a href="https://github.com/taoshidev/vanta-network/blob/main/vali_objects/trade_pair.py#L46"> Variety of Asset Classes</a> - Forex, Crypto, Equities, and Commodities<br>
📈&nbsp;<a href="https://tokenomics.taoshi.io">Millions of $ Funding</a> to Top Traders<br>
💪&nbsp;Innovative Trader Performance Metrics that Identify the Best Traders<br>
🔎&nbsp;<a href="https://www.vantanetwork.io/dashboard">Trading + Metrics Visualization Dashboard</a><br>
🔎&nbsp;Maximum <a href="https://www.vantanetwork.io/transparency">Transparency</a> for all updates

## How does it work?

Every account trades simulated capital under the same open-source rules. Validators price each order, charge realistic fees
and slippage, and eliminate any account that breaks its drawdown limits. The accounts that earn the most within those limits
earn the most rewards.

### Rules

1. Miners can submit LONG, SHORT, or FLAT signal for Forex, Crypto, Equities, or Commodities trade pairs into the network during market hours. Crypto, commodities and other Hyperliquid perps trade 24/7, forex trades Sunday 17:00 to Friday 17:00 ET, and equities trade 09:30–16:00 ET with limit-only night (21:00–04:00 ET, Sunday to Thursday nights), pre-market (04:00–09:30 ET) and after-hours (16:00–20:00 ET) sessions. <a href="https://github.com/taoshidev/vanta-network/blob/main/docs/miner.md#market-hours-and-order-types">Market hours and order types</a> · <a href="https://github.com/taoshidev/vanta-network/blob/main/vali_objects/trade_pair.py#L125">Currently supported trade pairs</a>
2. Miners are eliminated if they are detected as plagiarising other miners, if they exceed a 5% intraday drawdown from the day's opening equity, an 8% end-of-day drawdown from their highest-ever end-of-day equity (high-water mark), or if they go 60 days without submitting a single order (more info in the "Eliminations" section).
3. There is a fee for leaving positions open "carry fee". The fee is equal to 10.95%/3% per year for a 1x leverage position (crypto/forex respectively); equities instead pay a 3%/yr stock-borrow fee (short) or 6.6%/yr margin interest on the borrowed amount (long). Positions in Hyperliquid-sourced trade pairs (most crypto pairs, commodities, indices, and some equities) pay live Hyperliquid funding rates instead of the flat rates above <a href="h
```

_(truncated at 6000 of 15609 chars - read the full file at https://github.com/taoshidev/vanta-network)_
