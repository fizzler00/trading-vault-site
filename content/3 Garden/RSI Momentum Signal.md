# RSI Momentum Signal

> Source file: `src/analysis/rsi_momentum_signal.py` — class `RsiMomentumFilter`
> Config: `config/ai.yaml` → `rsi_momentum_filter` section

---

## Role

The `RsiMomentumFilter` is a **pre-scan filter** used by the `AutonomousTrader`. Before launching the expensive 4-agent AI pipeline, the bot checks whether there is a tradeable RSI signal present. If the filter returns inactive/NEUTRAL, the scan is skipped.

This is distinct from the RSI component inside the [[Signal Engine]] (which uses period 7 for scalping). The momentum filter uses period 14 (Wilder's EMA smoothing) and three separate signal detection methods.

---

## RSI Calculation

Uses **Wilder's EMA** (`rsi_wilder` from `src/backtest/rsi.py`):
```python
avg_gain = gain.ewm(alpha=1/period, min_periods=period, adjust=False).mean()
avg_loss = loss.ewm(alpha=1/period, min_periods=period, adjust=False).mean()
```
This is the canonical RSI formula — less reactive than SMA-based RSI, better for trend-following context.

Requires a minimum of **100 bars** (`WARMUP_BARS`) to compute a reliable RSI.

---

## Three Signal Sources (evaluated in order)

### 1. Extreme Zone Signal

The simplest and most reliable signal:

```python
if RSI >= entry_threshold:   → LONG (overbought breakout)
if RSI <= exit_threshold:    → SHORT (oversold breakdown)
```

Default thresholds: entry 60, exit 40. Note: these are **lower than the classic 70/30** — the filter is calibrated to activate earlier in momentum moves.

### 2. Neutral Zone Divergence

When RSI is between 40 and 60, the filter looks for price/RSI divergence using swing points:

```
Bullish divergence:
  price makes lower low   → RSI makes higher low
  → LONG (sellers exhausted)

Bearish divergence:
  price makes higher high → RSI makes lower high
  → SHORT (buyers exhausted)
```

Swing points are detected over the last `divergence_lookback` bars (default: 10). Uses candle highs/lows if available, falls back to close.

### 3. Neutral Zone Slope

If no divergence is found, checks RSI momentum (rate of change):

```python
delta = RSI[-1] - RSI[-(slope_bars + 1)]   # default: over last 5 bars
if delta > +slope_threshold: → LONG        # default: +3.0 RSI points
if delta < -slope_threshold: → SHORT       # default: -3.0 RSI points
```

---

## Output Format

```python
{
    "active":    bool,           # True = signal present
    "direction": "LONG" | "SHORT" | "NEUTRAL",
    "rsi":       float,          # Current RSI value (rounded to 2dp)
    "reason":    str             # Human-readable explanation
}
```

Examples:
```python
{"active": True,  "direction": "LONG",    "rsi": 63.4, "reason": "RSI 63.4 in overbought zone (>= 60)"}
{"active": True,  "direction": "SHORT",   "rsi": 47.2, "reason": "RSI bearish divergence (10 bars)"}
{"active": True,  "direction": "LONG",    "rsi": 52.1, "reason": "RSI slope +4.2 over 5 bars"}
{"active": False, "direction": "NEUTRAL", "rsi": 49.8, "reason": "RSI 49.8 — neutral zone (40–60), no divergence or slope signal"}
```

---

## Position in the AutonomousTrader Cycle

```
AutonomousTrader._run_cycle()
    │
    ├─ _preliminary_scan()
    │       └─ Fetch recent candles
    │       └─ RsiMomentumFilter.check(candles)
    │               └─ active = False? → skip entire scan
    │               └─ active = True?  → continue
    │
    └─ FourAgentDispatcher.dispatch(signal_ctx)
           (expensive AI pipeline)
```

---

## Difference from Signal Engine RSI

| | Signal Engine RSI | RSI Momentum Filter |
|--|-------------------|---------------------|
| **Period** | 7 (fast scalp) | 14 (trend-following) |
| **Method** | Standard SMA | Wilder's EMA |
| **Signal logic** | `(50 - RSI) / 50` → score [-1, +1] | Binary active/inactive |
| **Purpose** | Contributes 30% of composite score | Pre-filter before AI scan |
| **Used by** | SignalEngine (all assets) | AutonomousTrader (BTC only) |

---

## Configuration (`config/ai.yaml`)

```yaml
rsi_momentum_filter:
  enabled: true
  period: 14
  entry_threshold: 60.0    # RSI above this → LONG (lower than classic 70)
  exit_threshold: 40.0     # RSI below this → SHORT (higher than classic 30)
  divergence_lookback: 10  # bars to scan for swing divergence
  slope_bars: 5            # bars for slope calculation
  slope_threshold: 3.0     # minimum RSI delta to count as slope signal
```

---

## Links

- [[Backtest System]] — RSI validation (uses Wilder's method, same as this filter)
- [[Signal Engine]] — The separate RSI component inside composite scoring
- [[Four Agent System]] — The AI pipeline this filter gates
- [[Configuration Reference]] — rsi_momentum_filter parameters
