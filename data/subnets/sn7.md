# sn7 - Tensorader (η)

snapshot_utc: 2026-12-01T04:04:10Z  |  block: 9624482  |  row_status: ok

## Chain row

- miner_burn: **0.0**
- registration cost: 0.176746548 TAO (32.85541580772 USD), open=True
- tempo: 360.0  |  max_uids: 256  |  active: 7  |  free: 44
- subnet age: 7.8 days  |  registered at block 9568319
- weights_version: 0  |  mechanisms: 1

## Income (miner side)

- **competitive_miner_usd_day: 3475.4857021015346** (uid 172) <- the only figure quotable as achievable
- median_miner_usd_day: 2172.0625596177947
- top_miner_usd_day: 3475.4857021015346 (uid 172, owner=False, validator_permitted=False) <- NOT achievable if owner or permitted

## Incentive structure (display only - never scored)

- earners: 2  |  gini: 0.3000427259132663  |  top1_share: 0.8000427259132663  |  top10_share: 1.0
- owner_incentive_share: 0.0 (independent check on miner_burn; disagreement 0.0)

## Repository

- on-chain URL: `https://github.com/Tensorader/subnet`
- resolved URL: `https://github.com/Tensorader/subnet`
- status: **ok** 
- README: 20371 bytes, sha e8edc29a16cad907
- latest release: (none) 
- last commit: 2026-11-30T22:38:38Z
- scoring-related commit: miners can track orders & updated scoring; IDR (Idle Decay Rate) impl… 2026-11-30T22:38:38Z

## Resources

- min_compute.yml present: False  |  unmodified template: False
- required: unknown (~[UNKNOWN] GB VRAM)  |  basis: **no evidence**
- cheapest satisfying machine: rtx4090 at 8.2192 USD/day  <- ASSUMED default box; no hardware evidence was found, so the margin below is indicative only
- net margin: 2163.8434 USD/day  |  payback on registration: 0.02 days

## Score

- gate: **OK** 
- score: 51.9 (rank 22), confidence 0.6 - hardware requirement unknown; income rests on 2 competitive miners (n<=2: not a distribution)
- components: income 30.34 / freshness 35.0 / resource 11.25 / registration 9.99
- freshness basis: subnet is 8 days old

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

Tensorader is a Bittensor subnet for simulated algorithmic trading. Miners submit signed position intents to a shared simulation API; the API marks positions to live market feeds and tracks equity. Validators score each miner's live performance locally (`tas-score/1.2.0`) and set on-chain weights. The API publishes the same formula as score snapshots for the dashboard.

Positions travel over **signed HTTPS** to the Tensorader API. Neurons target **Bittensor 11** (`SyncClient` + `SetWeights`); the old Axon/Dendrite/Synapse stack is not used.

The simulation contract is versioned (`0.1.0` / scoring `tas-score/1.2.0`). Public API base:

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

The validator loads `API_BASE_URL` from `subnet/.env`, fetches `GET /miners`, and scores those performance rows locally (`tas-score/1.2.0`). It does not read `/miners/equity-histories`. Eligible raw scores are normalized and submitted with `set_weights`. If no miner is eligible, `set_weights` is skipped.



#### Configure


| Env / flag                                              | Meaning                                                                                                               |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `API_BASE_URL` (in `subnet/.env`) / `--neuron.api_base` | API base URL (default `https://tensorader.com/api/v1`; non-loopback HTTP requires `TENSORADER_ALLOW_INSECURE_HTTP=1`) |
| `TENSORADER_STRATEGY` / `--strategy`                    | Strategy class from `Tensorader.strategy` (default `IdleStrategy`)                                                    |




## Mining

After on-chain registration, the API discovers miners automatically by syncing the subnet metagraph (hotkey, coldkey, uid). Miner rows come from that sync. Each miner runs a pluggable strategy that emits zero or more signed position commands. The simulation API fills limits against live market feeds (for example Binance), marks open positions, and tracks equity.

The bundled miner (`neurons/miner.py`) signs every request with the wallet hotkey. A custom client posts to the same routes. Base URL:

```text
https://tensorader.com/api/v1
```

Every command and every read of your own order or position is SR25519-signed HTTPS. The signature covers this message (newline-separated):

```text
TENSORADER
<contract version>          # 0.1.0
<METHOD>
<path>                      # /v1/positions or /v1/positions/{id}
<timestamp>                 # UTC, within 30s of the API clock
<nonce>
<idempotency key>           # required on POST; empty on GET
<sha256 of the raw body>    # hash of empty bytes for GET
```

Send that signature in hex, with these headers:

| Header | Use |
| --- | --- |
| `X-Tensorader-Hotkey` | Miner hotkey (ss58) |
| `X-Tensorader-Timestamp` | UTC timestamp in the signed message |
| `X-Tensorader-Nonce` | Fresh nonce |
| `X-Tensorader-Contract` | `0.1.0` |
| `X-Tensorader-Signature` | Hex signature of the message |
| `Idempotency-Key` | Required on `POST /positions`. Reuse it to replay the same body safely |

Supported pairs are `BTCUSDT` and `XAUUSDT`. `size` is a fraction of current funds in `(0, 1]`. Leverage is an integer from 1 to 10. Position exposure, `size × leverage`, must be strictly more than 1% of current funds and strictly less than half of current funds (so `0.01` at 1× is rejected, `0.02` at 1× is accepted, `0.05` at 10× is rejected, `0.04` at 10× is accepted). `client_order_id` is unique per miner (`[A-Za-z0-9_.-]`, up to 64 characters).

#### Submit an order

`POST /positions` with `action` `open`. A resting limit comes back as `position_status: ordered`. A limit that crosses the market fills immediately and comes back as `opened`.

```json
{
  "client_order_id": "btc-long-1",
  "action": "open",
  "pair": "BTCUSDT",
  "order_type": "limit",
  "side": "long",
  "size": "0.05",
  "limit_price": "90000.00000000",
  "leverage": 2,
  "take_profit": "94500.00000000",
  "stop_loss": "88200.00000000",
  "created_at": "2026-11-30T12:00:00Z"
}
```

The response returns `order_id`. Keep it. Cancel and order lookup use this id. `position_id` is omitted while the order is still resting. If the limit fills immediately,
```

_(truncated at 6000 of 20371 chars - read the full file at https://github.com/Tensorader/subnet)_
