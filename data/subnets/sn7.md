# sn7 - Tensorader (η)

snapshot_utc: 2026-12-05T09:51:09Z  |  block: 9655006  |  row_status: ok

## Chain row

- miner_burn: **0.0**
- registration cost: 0.051847927 TAO (7.5583907980600005 USD), open=True
- tempo: 360.0  |  max_uids: 256  |  active: 133  |  free: 0
- subnet age: 12.0 days  |  registered at block 9568319
- weights_version: 0  |  mechanisms: 1

## Income (miner side)

- **competitive_miner_usd_day: 86.26941577780732** (uid 144) <- the only figure quotable as achievable
- median_miner_usd_day: 6.272019687629776
- top_miner_usd_day: 86.26941577780732 (uid 144, owner=False, validator_permitted=False) <- NOT achievable if owner or permitted

## Incentive structure (display only - never scored)

- earners: 129  |  gini: 0.5919782296376785  |  top1_share: 0.056517023844074116  |  top10_share: 0.36439732995249513
- owner_incentive_share: 0.0 (independent check on miner_burn; disagreement 0.0)

## Repository

- on-chain URL: `https://github.com/Tensorader/subnet`
- resolved URL: `https://github.com/Tensorader/subnet`
- status: **ok** 
- README: 25456 bytes, sha f608ca1c893b9c51
- latest release: (none) 
- last commit: 2026-12-04T05:01:55Z
- scoring-related commit: miners can get order/position id list fromsigned tensorader api endpoint 2026-12-01T19:35:56Z

## Resources

- min_compute.yml present: False  |  unmodified template: False
- required: unknown (~[UNKNOWN] GB VRAM)  |  basis: **no evidence**
- cheapest satisfying machine: rtx4090 at 8.2192 USD/day  <- ASSUMED default box; no hardware evidence was found, so the margin below is indicative only
- net margin: -1.9472 USD/day  |  payback on registration: [UNKNOWN] days

## Score

- gate: **OK** 
- score: 39.3 (rank 45), confidence 0.85 - hardware requirement unknown
- components: income 0.0 / freshness 35.0 / resource 11.25 / registration 0.0
- freshness basis: subnet is 12 days old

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

- [Intro](#intro)
- [Installation](#installation)
- [Mining](#mining)
- [Scoring](#scoring)
- [Disclaimer](#disclaimer)
- [License](#license)

## Intro

Tensorader is a Bittensor subnet for simulated algorithmic trading. Miners submit signed position intents to a shared simulation API; the API marks positions to live market feeds and tracks equity. Validators score each miner's live performance locally (`tas-score/1.5.0`) and set on-chain weights. The API publishes the same formula as score snapshots for the dashboard.

Positions travel over **signed HTTPS** to the Tensorader API. Neurons target **Bittensor 11** (`SyncClient` + `SetWeights`); the old Axon/Dendrite/Synapse stack is not used.

The simulation contract is versioned (`0.1.0` / scoring `tas-score/1.5.0`). Public API base:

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

The validator loads `API_BASE_URL` from `subnet/.env`, fetches `GET /miners`, and scores those performance rows locally (`tas-score/1.5.0`). Eligible raw scores are normalized and submitted with `set_weights`. If no miner is eligible, `set_weights` is skipped.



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

The only supported pair is `BTCUSDT`; any other `pair` is rejected with `invalid_position` (`pair_not_supported`). `size` is a fraction of current funds in `(0, 1]`. Leverage is an integer from 1 to 10. Position exposure, `size × leverage`, must be strictly more than 1% of current funds and strictly less than half of current funds (so `0.01` at 1× is rejected, `0.02` at 1× is accepted, `0.05` at 10× is rejected, `0.04` at 10× is accepted). Every `open` must include `stop_loss`, 2% to 10% (inclusive) away from `limit_price`: below it for a long, above it for a short. An open without `stop_loss`, or with one outside that range, is rejected with `invalid_position`. The bundled `PositionIntent` sets `stop_loss` 5% away when a strategy leaves it empty, and refuses to send one outside the range. `client_order_id` is unique per miner (`[A-Za-z0-9_.-]`, up to 64 characters). If the API has no fresh market price (for example while its exchange feed reconnects), the open is rejected with `price_stale` (503) and nothing is recorded, so resending the same order is safe. Transient errors (`price_stale`, `rate_limited`, `metagraph_unavailable`) carry `retryable: true`, `retry
```

_(truncated at 6000 of 25456 chars - read the full file at https://github.com/Tensorader/subnet)_
