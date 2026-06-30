# presigate-freqtrade

A pre-execution condition gate for [Freqtrade](https://www.freqtrade.io) strategies.

Before every entry order, this integration calls the hosted [Presigate API](https://presigate.com/api/gate) to evaluate live market conditions — regime, microstructure, sentiment, and data trust — and returns `ACT`, `HOLD`, or `ESCALATE`. Your strategy enforces or observes the verdict via Freqtrade's `confirm_trade_entry()` hook.

**Scope: BTC/USDT only.** Multi-asset requires per-asset microstructure baselines — tracked as a follow-up.

---

## Honest framing

This integration is in **shadow mode by default**. The gate never blocks trades during shadow observation — it runs alongside your strategy, logs every verdict with a `decisionId`, and shows what it would have done. Zero risk to your live P&L.

The gate is backtest-validated as a regime component but has approximately zero production trade data so far. That is the point of this release: we need real dry-run observations from real strategies to prove it on actual trade signals before flipping to active enforcement. If you run it, you help build that case.

**Fail-open by design.** If the gate is unreachable or times out, the trade proceeds. The gate is a filter, not a dependency. The exact lines that implement this are in `presigate_client.py` (the `_err()` path returns `ok=False`; the mixin checks `fail_open` and returns `True` when the gate is down).

---

## Zero to shadow in under 30 minutes

### 1. Install

```bash
python3 -m venv ft_venv
source ft_venv/bin/activate
pip install freqtrade requests
```

Clone this repo:

```bash
git clone https://github.com/yodacom/presigate-freqtrade.git
cd presigate-freqtrade
```

### 2. Smoke test — verify the gate is reachable

```bash
python3 test_smoke.py
```

Expected output: 8 tests, all PASS. Test 1 makes a live call to `https://presigate.com/api/gate` and prints the verdict and `decisionId`. Tests 3–8 run offline with mocks.

If tests 1–2 fail (live gate calls), check your network. If tests 5–8 fail, open an issue.

### 3. Run the harness — exercise `confirm_trade_entry()` directly

No Freqtrade loop needed. The harness simulates entry signals and calls the gate directly:

```bash
python3 run_gate_harness.py --mode shadow --count 5
```

You will see structured log lines with `verdict`, `confidence`, `decisionId`, and the per-primitive signal breakdown (shadow mode requests verbose by default so you can see why the gate would have held):

```
Presigate [SHADOW] | pair=BTC/USDT | side=buy | size_usd=92.94 |
  verdict=ACT | confidence=0.80 |
  decisionId=019efb19-9262-7d81-9655-886d900753f6 |
  elapsed=713ms |
  reason=All signals acceptable — composite score 0.80 exceeds ACT threshold 0.6 |
  btcMid=59684.55 | spread=0.0168bps | depth=59899.6x
```

If the gate would have blocked, you see:

```
Presigate [SHADOW] would have BLOCKED | pair=BTC/USDT | verdict=HOLD | decisionId=...
```

**LEAN vs VERBOSE:**
- Shadow mode requests `verbose=True` — the response includes per-primitive signal scores (`rxi`, `mmi`, `csi`, `tvi`, `timing`) so you can see which component caused a HOLD. This is intentional: shadow mode is for observation and understanding.
- Active mode uses `verbose=False` (LEAN) — only the verdict is returned. The model internals are not exposed in lean mode.

### 4. Drop the mixin into your strategy

Copy `presigate_client.py` and `presigate_mixin.py` into your Freqtrade `user_data/strategies/` directory. Then add the mixin to any strategy:

```python
from presigate_mixin import PresigateMixin
from freqtrade.strategy import IStrategy

class MyStrategy(PresigateMixin, IStrategy):
    # Nothing else changes. The mixin handles confirm_trade_entry().
    pass
```

Add the `presigate` config block to your `config.json`:

```json
"presigate": {
  "shadow_mode": true,
  "fail_open": true,
  "timeout_s": 4,
  "gated_pairs": ["BTC/USDT"],
  "min_size_usd": 10.0
}
```

### 5. Run Freqtrade dry-run with the pilot strategy

The included `presigate_pilot_strategy.py` is a minimal EMA crossover strategy on BTC/USDT that exercises the gate integration end-to-end:

```bash
freqtrade create-userdir --userdir user_data

freqtrade trade \
  --config pilot_config.json \
  --strategy PresigateGatedBTCStrategy \
  --userdir user_data
```

The bot starts in shadow mode. Gate verdicts appear in the Freqtrade log on every EMA crossover signal.

---

## Files

| File | Purpose |
|---|---|
| `presigate_client.py` | Thin Python client for `/api/gate` and `/api/gate/outcome`. Never raises. |
| `presigate_mixin.py` | `PresigateMixin` — drop into any Freqtrade strategy. Handles the full gate flow. |
| `presigate_pilot_strategy.py` | Reference strategy (EMA crossover, BTC/USDT) showing the mixin in action. |
| `pilot_config.json` | Freqtrade dry-run config. Starts in shadow mode, no exchange credentials required. |
| `run_gate_harness.py` | Standalone runner. Exercises `confirm_trade_entry()` without a full Freqtrade loop. |
| `test_smoke.py` | 8-test smoke suite: live gate call, error handling, shadow/active logic, fail-open. |
| `examples/freqai_presigate_example.py` | FreqAI strategy example with Presigate as a hard gate alongside an ML model. |

---

## Configuration reference

All options go under `"presigate"` in your Freqtrade `config.json`:

| Key | Default | Description |
|---|---|---|
| `shadow_mode` | `true` | Log verdicts only; never block. Start here. Observe for 7–14 days before switching to active. |
| `fail_open` | `true` | Allow trade if gate is unreachable or times out. Flip to `false` for strict risk budgets. |
| `timeout_s` | `4` | HTTP timeout for the gate call. Keep short — gate latency p50 is 200–400ms. |
| `gated_pairs` | `["BTC/USDT"]` | Pairs to gate. `null` or omit = gate all pairs. |
| `min_size_usd` | `50.0` | Skip gate for orders below this USD value. |
| `force_hold_pct` | `0.0` | Fraction of entries to force-block locally (0.0–1.0). For demo/testing the block path only — remove in production. Clearly labeled in logs as SIMULATED. |

---

## Gate verdicts

| Verdict | Meaning | Shadow behavior | Active behavior |
|---|---|---|---|
| `ACT` | Conditions acceptable — proceed | Trade allowed, verdict logged | Trade allowed |
| `HOLD` | Conditions unfavorable — wait | Trade allowed, WOULD-HAVE-BLOCKED logged | Trade blocked |
| `ESCALATE` | Conditions degraded — halt and alert | Trade allowed, WOULD-HAVE-BLOCKED logged | Trade blocked, warning logged |

On gate error (network, timeout, non-200 response): `fail_open=true` allows the trade; `fail_open=false` blocks it.

---

## The 5 Primitives

The gate evaluates five independent signal layers server-side. The verdict is derived from their combined state. In lean mode (default), only the verdict, confidence, and reason text are returned. In verbose mode (`"verbose": true`), per-primitive status and rationale are included.

| Primitive | What it signals |
|---|---|
| **RXI** — Regime Index | Whether the market is in a trending, ranging, or chaotic regime. Chaotic or undefined regime conditions trigger HOLD. |
| **MMI** — Market Microstructure Index | Real-time execution quality: spread, order book depth, and estimated slippage for your order size. Thin books or abnormal spreads trigger HOLD. |
| **CSI** — Composite Sentiment Index | Crowd sentiment and fear/greed positioning. Extreme sentiment (peak fear or peak greed) signals elevated reversal risk. |
| **TVI** — Trust and Validity Index | Freshness, completeness, and cross-source consistency of the market data feeding the gate. Stale or inconsistent data triggers ESCALATE. |
| **Timing** | Time-of-day and calendar conditions known to correlate with liquidity gaps or abnormal volatility (e.g. low-liquidity windows). |

None of the internal scoring formulas, weights, or thresholds are exposed through this API. The gate is a black box by design — it returns verdicts, not math.

---

## Switching from shadow to active

When you have observed enough shadow verdicts and are ready to enforce:

```json
"presigate": {
  "shadow_mode": false,
  "force_hold_pct": 0.0
}
```

Restart Freqtrade. Subsequent HOLD or ESCALATE verdicts cause `confirm_trade_entry()` to return `False` — Freqtrade will not place the entry order.

Active mode block log line:

```
Presigate [ACTIVE] BLOCKED ENTRY | pair=BTC/USDT | verdict=HOLD |
  decisionId=019efb19-bcec-7c21-bf5c-27f286da90ab |
  reason=MMI: depth insufficient ...
```

---

## Outcome reporting (opt-in data sharing)

The gate gets better over time when it knows whether its verdicts were correct. To participate, wire outcome reporting into your strategy's `custom_exit()`:

```python
def custom_exit(self, pair, trade, current_time, current_rate, current_profit, **kwargs):
    self.report_trade_outcome(trade, current_rate, exit_reason=kwargs.get('exit_reason', ''))
    return None
```

This posts anonymized, normalized ratios (entry/exit/mid prices, exit reason, lookback) to `/api/gate/outcome` keyed by `decisionId`. **What is NOT shared:** P&L amounts, account balances, wallet sizes, exchange credentials, or any personally identifying information.

Outcome reporting is entirely opt-in. Shadow mode works without it. If the endpoint is unreachable, `report_trade_outcome()` no-ops silently — it never raises, never blocks a trade, and never logs an error loud enough to interrupt your bot.

---

## FreqAI Integration

The `examples/` directory contains a ready-to-use FreqAI strategy showing how to use Presigate as a hard gate alongside a machine-learning model.

See [`examples/freqai_presigate_example.py`](examples/freqai_presigate_example.py).

The integration uses two complementary patterns:

1. **Hard gate** (`confirm_trade_entry`): The `PresigateMixin` gates every entry regardless of what the ML model predicts. HOLD or ESCALATE blocks the trade. This is the primary integration and requires no changes to your model training pipeline.

2. **Live feature enrichment** (optional): In verbose mode, the gate returns per-primitive status and rationale for each signal layer. These can be cached and fed into future training runs so the model learns which market conditions correlate with profitable signals over time.

Note: Presigate scores cannot be backfilled into historical training data — they are computed from live order books and cannot be reconstructed for past candles. The recommended pattern is to train on standard OHLCV features and apply Presigate as a hard gate at entry time.

---

## Gate API contract

The client sends:

```
POST https://presigate.com/api/gate
Content-Type: application/json
Authorization: Bearer YOUR_PRESIGATE_API_KEY   (optional during beta)
```

```json
{ "action": { "side": "buy", "asset": "BTCUSDT", "sizeUsd": 100.0 } }
```

### Lean response (default / active mode)

```json
{
  "verdict": "ACT",
  "confidence": 0.80,
  "reasons": ["All signals acceptable — composite score 0.80 exceeds ACT threshold 0.6"],
  "action": { "side": "buy", "asset": "BTCUSDT", "sizeUsd": 100.0 },
  "meta": {
    "decisionId": "019efb19-9262-7d81-9655-886d900753f6",
    "btcMidprice": 59684.55,
    "spreadBps": 0.42,
    "depthRatio": 8.3,
    "availableDepthUsd": 4150000,
    "estimatedImpact": 0.0021,
    "avoidedSlippageUsd": 0.00,
    "regimeLabel": "trending",
    "volatilityZScore": 0.31,
    "hurstExponent": 0.58,
    "trendStrength": 0.71,
    "fearGreedValue": 62,
    "fearGreedZScore": 0.45,
    "fearGreedLabel": "Greed",
    "csiReal": 0.67,
    "anomalyDetected": false,
    "fetchedAt": "2026-06-30T14:22:01.000Z"
  }
}
```

### Verbose response (shadow mode — add `"verbose": true`)

Same shape as lean, with `signals` added between `confidence` and `reasons`:

```json
{
  "verdict": "ACT",
  "confidence": 0.80,
  "signals": {
    "rxi": { "primitive": "RXI", "score": 0.78, "status": "green", "rationale": "Trend regime confirmed — Hurst 0.58, trend strength 0.71" },
    "mmi": { "primitive": "MMI", "score": 0.91, "status": "green", "rationale": "Spread 0.42bps, depth ratio 8.3x — execution conditions healthy" },
    "csi": { "primitive": "CSI", "score": 0.67, "status": "yellow", "rationale": "Fear & Greed 62 (Greed) — elevated but within normal range" },
    "tvi": { "primitive": "TVI", "score": 0.95, "status": "green", "rationale": "All data sources fresh and consistent" },
    "timing": { "blocked": false, "rationale": "No calendar or time-of-day exclusion active" }
  },
  "reasons": [...],
  "action": { "side": "buy", "asset": "BTCUSDT", "sizeUsd": 100.0 },
  "meta": { "..." : "..." }
}
```

The mixin automatically uses verbose in shadow mode (so you can see which primitive caused a HOLD) and lean in active mode. The model internals (weights, thresholds, aggregation logic) are not exposed in either mode.

### Meta field reference

| Field | Type | Description |
|---|---|---|
| `decisionId` | string (UUIDv7) | Unique ID for this gate call. Save this to link trade outcomes back via `/api/gate/outcome`. |
| `btcMidprice` | number | BTC/USDT mid-price at time of gate evaluation (USD) |
| `spreadBps` | number | Current bid-ask spread in basis points |
| `depthRatio` | number | Order book depth ratio — available liquidity relative to your order size |
| `availableDepthUsd` | number | Total available liquidity within normal spread range (USD) |
| `estimatedImpact` | number | Estimated market impact of your order as a fraction of mid-price |
| `avoidedSlippageUsd` | number | Estimated slippage saved by a HOLD verdict (for post-hoc analysis) |
| `regimeLabel` | string | Human-readable regime classification (`"trending"`, `"ranging"`, `"chaotic"`, `"undefined"`) |
| `volatilityZScore` | number | Current volatility relative to recent baseline (z-score) |
| `hurstExponent` | number | Hurst exponent of recent price series (>0.5 = trending, <0.5 = mean-reverting) |
| `trendStrength` | number | Directional trend strength, 0–1 |
| `fearGreedValue` | number | Raw Fear & Greed index value, 0–100 |
| `fearGreedZScore` | number | Fear & Greed relative to recent baseline (z-score) |
| `fearGreedLabel` | string | Fear & Greed label (`"Extreme Fear"`, `"Fear"`, `"Neutral"`, `"Greed"`, `"Extreme Greed"`) |
| `csiReal` | number | Composite sentiment score, 0–1 |
| `anomalyDetected` | boolean | Whether a cross-source data anomaly was flagged (triggers TVI degradation) |
| `fetchedAt` | string (ISO 8601) | Timestamp of live data fetch |

### Error responses

| Status | Shape | Cause |
|---|---|---|
| 400 | `{ "error": "Invalid JSON in request body" }` | Malformed JSON |
| 405 | `{ "error": "Use POST /api/gate with { action: { side, asset, sizeUsd } }" }` | Wrong HTTP method |
| 422 | `{ "error": "<description>" }` | Validation failure (missing field, unsupported asset, size out of range) |
| 503 | `{ "error": "Live data unavailable: <reason>" }` | Upstream data fetch failed |

For any other response (network error, timeout), implement fail-open or fail-closed depending on your risk tolerance. `presigate_client.py` handles this automatically.

### POST /api/gate/outcome

Report a trade outcome back to the Presigate flywheel after a trade closes. Closes the loop for continuous model improvement. Optional and best-effort — it never blocks a trade.

```
POST https://presigate.com/api/gate/outcome
Content-Type: application/json
Authorization: Bearer YOUR_PRESIGATE_API_KEY   (optional)
```

```json
{
  "decisionId": "019efb19-9262-7d81-9655-886d900753f6",
  "vendorTag": "freqtrade",
  "outcome": {
    "side": "buy",
    "entryPrice": 59684.55,
    "exitPrice": 60200.00,
    "exitReason": "roi",
    "mode": "dry_run"
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `decisionId` | string (UUID) | Yes | The `decisionId` from the original gate response |
| `vendorTag` | string | Yes | Adapter selector. One of: `freqtrade`, `hummingbot`, `venice_x402`, `3commas`, `direct` |
| `outcome` | object | Yes | Vendor-specific outcome payload. For Freqtrade: `side`, `entryPrice`, `exitPrice`, `exitReason`. |

Response 200 — recorded:
```json
{ "recorded": true, "decisionId": "019efb19-9262-7d81-9655-886d900753f6" }
```

Response 200 — not recorded (non-fatal; no retry needed):
```json
{ "recorded": false, "reason": "decision_id not found" }
```

The server always returns 200 for outcome calls (even on soft failure) to prevent retry storms from callers.

---

## Latency

Gate call p50: 200–400ms. p99: under 2s. Acceptable for 1m/5m candle strategies. For sub-second execution, call the gate on signal generation, not at order submission.

---

## Exchange note

`pilot_config.json` uses Kraken for market data. Binance is geo-blocked at the API level from US IPs (HTTP 451). The Presigate gate itself uses Binance data server-side (deployed on Cloudflare, EU edge) — no geo-restriction applies there.

---

## Feedback and contact

This is early-stage. The gate has production data from backtesting but not from live dry-runs — that is what this integration is for. If you run it, please share what you observe.

Open an issue on this repo, or reach out directly: [presigate.com](https://presigate.com)

---

## License

MIT. See [LICENSE](LICENSE).
