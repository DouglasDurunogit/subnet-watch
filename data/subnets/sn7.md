# sn7 - Tensorader (η)

snapshot_utc: 2026-11-30T02:52:26Z  |  block: 9616923  |  row_status: ok

## Chain row

- miner_burn: **0.0**
- registration cost: 0.467863966 TAO (87.13030638818 USD), open=True
- tempo: 360.0  |  max_uids: 256  |  active: 6  |  free: 63
- subnet age: 6.8 days  |  registered at block 9568319
- weights_version: 0  |  mechanisms: 1

## Income (miner side)

- **competitive_miner_usd_day: 6900.291000770217** (uid 102) <- the only figure quotable as achievable
- median_miner_usd_day: 6900.291000770217
- top_miner_usd_day: 6900.291000770217 (uid 102, owner=False, validator_permitted=False) <- NOT achievable if owner or permitted

## Incentive structure (display only - never scored)

- earners: 1  |  gini: 0.0  |  top1_share: 1.0  |  top10_share: 1.0
- owner_incentive_share: 0.0 (independent check on miner_burn; disagreement 0.0)

## Repository

- on-chain URL: `https://github.com/Tensorader/subnet`
- resolved URL: `https://github.com/Tensorader/subnet`
- status: **ok** 
- README: 11315 bytes, sha 0323d5d0bede39fd
- latest release: (none) 
- last commit: 2026-11-29T21:45:45Z
- scoring-related commit: update validator 2026-11-29T16:56:21Z

## Resources

- min_compute.yml present: False  |  unmodified template: False
- required: unknown (~[UNKNOWN] GB VRAM)  |  basis: **no evidence**
- cheapest satisfying machine: rtx4090 at 8.2192 USD/day  <- ASSUMED default box; no hardware evidence was found, so the margin below is indicative only
- net margin: 6892.0718 USD/day  |  payback on registration: 0.01 days

## Score

- gate: **OK** 
- score: 54.7 (rank 19), confidence 0.6 - hardware requirement unknown; income rests on 1 competitive miner (n<=2: not a distribution)
- components: income 34.91 / freshness 35.0 / resource 11.25 / registration 10.0
- freshness basis: subnet is 7 days old

## On-chain description

> Decentralized AI Trading Intelligence

## README excerpt (evidence for the brief)

```markdown
<div align="center">

<img src="Tensorader/assets/logo.png" alt="Tensorader" width="160" height="160" />

# Tensorader - Decentralized AI Trading Intelligence 
[Website](https://tensorader.com)
</div>

---

- [Intro](#Intro)
- [Installation](#installation)
- [Mining](#Mining)
- [Scoring](#Scoring)
- [Disclaimer](#Disclaimer)
- [License](#license)

## Intro

Tensorader is a Bittensor subnet for simulated algorithmic trading. Miners submit signed position intents to a shared simulation API; the API marks positions to live market feeds, tracks equity, and publishes score snapshots. Validators consume those snapshots and set on-chain weights.

Positions travel over **signed HTTPS** to the Tensorader API. Neurons target **Bittensor 11** (`SyncClient` + `SetWeights`); the old Axon/Dendrite/Synapse stack is not used.

The simulation contract is versioned (`0.1.0` / scoring `tas-score/1.0.0`). Public API base:

```text
https://tensorader.com/api/v1
```

Please reference the monorepo overview and API contracts in the parent [Tensorader](https://github.com/tensorader/subnet) repository for domain semantics.

## Installation

For first-time miners, please follow the [Bittensor mining guide](https://www.bittensor.com/docs/guides/mining) to create a wallet and register a hotkey.

Please avoid using the root account, and make sure Python 3.10+ is available as command `python` under a regular user account. Ubuntu 22.04 is recommended; other OSes can work with minimum tweaks.

#### Setup

```bash
sudo apt update
sudo apt install npm -y
sudo npm install pm2 -g

git clone https://github.com/Tensorader/subnet
cd subnet

make install
# or: python -m venv .venv && . .venv/bin/activate && pip install -e .
```

#### Miner

```bash
# optional
. .venv/bin/activate
#
export PYTHONPATH=neurons:.

pm2 start neurons/miner.py \
    --name tensorader-miner -- \
    --netuid 7 \
    --wallet.name {coldkey} \
    --wallet.hotkey {hotkey} \
    --strategy DemoLimitStrategy
    # --subtensor.network test
```



#### Validator

```bash
# optional
. .venv/bin/activate
#
export PYTHONPATH=neurons:.

pm2 start neurons/validator.py \
    --name tensorader-validator -- \
    --netuid 7 \
    --wallet.name {coldkey} \
    --wallet.hotkey {hotkey}
    # --subtensor.network test
```



#### Configure


| Env / flag                                              | Meaning                                                                                                               |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `API_BASE_URL` (in `subnet/.env`) / `--neuron.api_base` | API base URL (default `https://tensorader.com/api/v1`; non-loopback HTTP requires `TENSORADER_ALLOW_INSECURE_HTTP=1`) |
| `TENSORADER_STRATEGY` / `--strategy`                    | Strategy class from `Tensorader.strategy` (default `IdleStrategy`)                                                    |




## Mining

After on-chain registration, the API discovers miners automatically by syncing the subnet metagraph (hotkey, coldkey, uid). Miners do **not** call `/miners/register`. They periodically run a pluggable strategy that emits zero or more position intents (open / close) over SR25519-signed HTTPS; fill and PnL are computed inside the simulation API against market feeds (e.g. Binance).

Strategies live under `Tensorader/strategy/`, one module per class. Select a strategy by class name:

```bash
python neurons/miner.py \
    --netuid 7 \
    --wallet.name {coldkey} \
    --wallet.hotkey {hotkey} \
    --strategy <STRATEGY>
```


| Class               | Module                   | Behavior                                             |
| ------------------- | ------------------------ | ---------------------------------------------------- |
| `IdleStrategy`      | `strategy/idle.py`       | Safe default — never opens positions                 |
| `DemoLimitStrategy` | `strategy/demo_limit.py` | BTC long at Binance mid, 2x leverage, TP +5%, SL −2% |


Add a new strategy by creating `Tensorader/strategy/<name>.py` with a `*Strategy` class that implements `next_intents(context)`. It is discovered automatically; pass the class name to `--strategy`. An unknown name logs an error and exits.

One machine can run multiple miners with different hotkeys (separate processes / wallets).

#### Testnet

Testnet can be used for connection testing (`--subtensor.network test`). Point `API_BASE_URL` in `subnet/.env` at a reachable simulation API. Strategy quality is evaluated from API score snapshots, not from Synapse responses.

## Scoring

There is no single “best” trading style. The API stores miner actions, status, and 1m equity OHLC histories. Validators fetch `/miners/equity-histories` (OHLC bars plus pnl%, max risk / drawdown, registration time, and related account fields), score locally (`scoring_version = tas-score/1.0.0`), bind by `miner_uid` (fallback: hotkey), then set on-chain weights. The API syncs resulting metagraph incentives back into Mongo as each miner’s `weight`. If scoring finds **zero eligible miners**, validators **skip** `set_weights` (safe no-weight policy).

Each miner receives a non-negative **raw** score from the retained 1m equity closes (the API keeps at most 30 days). **Bₜ** is the close of bar t, **B₀** the oldest close in that series, and **Bₙ** the latest. If the history is empty, the series is `[I, E]`, where **I** is initial funds (default 10 000) and **E** is current equity.

Daily inputs collapse those closes to UTC days. **Dᵢ** is the last close of each UTC day, and

```math
rᵢ = (Dᵢ − Dᵢ₋₁) / Dᵢ₋₁     (0 when Dᵢ₋₁ = 0)
```

With fewer than two distinct days, the return list is empty.

```math
pnl₃₀ = (Bₙ − B₀) / B₀          (0 when B₀ = 0)

dd₃₀  = max over t of (Pₜ − Bₜ) / Pₜ
Pₜ = max of closes up to t; a non-positive peak is skipped

G⁺ = Σ max(rᵢ, 0),    G⁻ = Σ |min(rᵢ, 0)|

pf₃₀ = G⁺ / G⁻         
```

_(truncated at 6000 of 11315 chars - read the full file at https://github.com/Tensorader/subnet)_
