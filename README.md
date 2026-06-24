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

## Gate API contract (summary)

The client sends:

```json
POST https://presigate.com/api/gate
{ "action": { "side": "buy", "asset": "BTCUSDT", "sizeUsd": 100.0 } }
```

Lean response (default / active mode):
```json
{ "verdict": "ACT", "confidence": 0.80, "reasons": [...], "meta": { "decisionId": "...", "btcMidprice": 59684.55, ... } }
```

Verbose response (shadow mode — add `"verbose": true`):
```json
{
  "verdict": "ACT",
  "confidence": 0.80,
  "signals": {
    "rxi": { "score": 0.78, "status": "green", "rationale": "..." },
    "mmi": { "score": 0.91, "status": "green", "rationale": "..." },
    "csi": { "score": 0.62, "status": "yellow", "rationale": "..." },
    "tvi": { "score": 0.95, "status": "green", "rationale": "..." },
    "timing": { "blocked": false, "rationale": "..." }
  },
  "reasons": [...],
  "meta": { "decisionId": "...", "btcMidprice": 59684.55, ... }
}
```

Verbose mode returns per-primitive scores so you can see which component caused a HOLD. The model internals (weights, training data, aggregation logic) are not exposed. Lean mode omits `signals` entirely.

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
