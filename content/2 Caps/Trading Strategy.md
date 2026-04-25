# Trading Strategy

> Reference files: `config/strategies.yaml` · `src/analysis/signal_engine.py`

---

## Scope

- **Asset**: BTCUSDT perpetual futures (Binance) — single asset focus
- **Timeframes**: 1m–5m (scalping), opportunistic swings
- **Leverage**: 2× maximum (conservative)
- **Sessions**: no time restriction, monitor funding rate

---

## Strategy Thesis

The bot exploits **short-term mispricings** caused by the divergence between real-time orderflow and price structure, amplified by news sentiment catalysts. The core hypothesis: when technical structure (pattern + indicators), orderflow (CVD + book), and macro/news align in the same direction, the probability of a sustained move is meaningfully higher than chance.

No single component is sufficient. The strategy's edge depends on **confluence across layers** — orderflow is the highest-weighted because it reflects actual order intent, while macro is the lowest-weighted because it operates on a longer timeframe than scalping.

---

## Signal Component Weights

| Component | Weight | Source file |
|-----------|--------|-------------|
| [[Orderflow Analysis]] | **35%** | CVD, bid/ask imbalance, liquidations |
| Technical | **30%** | VWAP, RSI, EMA stack, Bollinger Bands |
| [[News & Sentiment]] | **20%** | CryptoPanic, RSS, Nitter VIP accounts |
| Macro | **15%** | DXY, VIX, SPX, US10Y |

File: `src/analysis/signal_engine.py` — `SignalEngine.aggregate()`

---

## Signal Thresholds

| Signal | Composite score | Action |
|--------|-----------------|--------|
| LONG | ≥ **+0.65** | Emit directional signal |
| SHORT | ≤ **−0.65** | Emit directional signal |
| Strong (triggers AI) | \|score\| ≥ **0.75** | Launch AI pipelines |
| NEUTRAL | −0.65 to +0.65 | No signal |

---

## Confidence Calculation

```
Confidence = 50% × |composite score| + 50% × component agreement score
```

Component agreement is high when technical + orderflow + sentiment all point in the same direction.

Example:
- Score 0.80, all components aligned → high confidence (~0.85)
- Score 0.70, sentiment contradicts technical → reduced confidence (~0.55)

---

## Named Strategies (Signal Hints)

The `SignalEngine` associates each signal with a named strategy based on which conditions triggered it:

| Strategy name | Trigger condition |
|---------------|-------------------|
| `vwap_reversion` | Price significantly far from VWAP, momentum decelerating |
| `cvd_divergence` | CVD diverges from price movement (buyer/seller exhaustion) |
| `liquidation_hunt` | Spike in liquidations → likely reversal |
| `news_momentum` | Strong aligned sentiment + technical signal |
| `orderbook_absorption` | Large order wall absorbed → breakout probable |

---

## Technical Parameters

| Indicator | Parameter | Value |
|-----------|-----------|-------|
| VWAP | Period | 1D (reset daily) |
| RSI (scalping) | Period | 7 |
| RSI (standard) | Period | 14 |
| RSI oversold | Threshold | 30 |
| RSI overbought | Threshold | 70 |
| Bollinger Bands | Period / σ | 20 / 2.0 |
| EMA stack | Periods | 9 / 21 / 55 |
| ATR | Period | 14 |
| CVD | Window | 60 minutes |
| Imbalance | Threshold | 0.25 |
| Order walls | Multiplier | 3× average volume |

---

## The Three-Layer Rule

Before any trade recommendation, verify all three layers:

1. **Structure** → [[Signal Engine]] — composite score ≥ 0.65
2. **Orderflow** → [[Orderflow Analysis]] — CVD confirms direction, no blocking walls
3. **News** → [[News & Sentiment]] — no conflicting high-impact news

If a layer is ambiguous → signal is ⚠️ fragile.
If a layer actively contradicts → signal is 🚫 unfavorable.

---

## Why BTC Only (Current Configuration)

The `autonomous_bot.symbol` config is set to `BTCUSDT`. Rationale:
- Highest liquidity → tightest spreads, best CVD signal quality
- Most mature orderflow → fewer false liquidation signals
- Cleanest news signal (ETF flows, macro) → less noise
- Correlation with ETH/SOL means multi-asset exposure adds complexity without proportional edge

This does not prevent the signal engine from computing scores for ETH and SOL — it only limits the autonomous bot's scope. Multi-asset expansion would require explicit position correlation management.

---

## Strategy Limitations

See [[Known Limitations]] for a full assessment. Key constraints:
- The strategy works best in **ranging to mildly trending** markets
- In high-volatility breakout regimes or flash crash events, the signal weights may need adjustment
- The 4-agent confirmation pipeline adds 30–90s latency — relevant for 1m scalping entries

---

## Links

- [[Pattern Library]] — The 9 entry patterns used by the PatternAnalyst agent
- [[Orderflow Analysis]] — Detail of the highest-weighted component
- [[Risk Management]] — Position sizing and session rules
- [[Signal Engine]] — Full scoring pipeline documentation
- [[Performance KPIs & Targets]] — Historical and target metrics
