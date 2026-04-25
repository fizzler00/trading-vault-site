# Pattern Library

> 9 active patterns used by the PatternAnalyst agent.
> Source: `src/ai/analyzers/pattern_analyst.py` · `src/ai/prompts/pattern_analyst.txt`

---

## Confluence Rule

A pattern alone is not a trade. All three layers must align:
1. [[Signal Engine]] — composite score ≥ 0.65
2. [[Orderflow Analysis]] — CVD confirms direction, no blocking walls
3. [[News & Sentiment]] — no high-impact conflicting news

---

## 1. Bull Flag

**Direction**: LONG

| Element | Detail |
|---------|--------|
| Setup | Strong bullish impulse → tight consolidation (parallel channel, declining volume) |
| Volume | Declining during flag, volume spike at breakout |
| Entry | Breakout above the consolidation channel |
| Stop | Below the lowest low of the flag |
| Target | Impulse height projected from the breakout point |

**Orderflow confirmation**: CVD should be flat or slightly positive during flag. Spike on breakout.
**Signal hint**: `orderbook_absorption` if ask wall is absorbed at breakout level.

---

## 2. Bear Flag

**Direction**: SHORT

| Element | Detail |
|---------|--------|
| Setup | Strong bearish impulse → counter-trend pullback (rising channel, declining volume) |
| Volume | Declining during flag, volume spike at breakdown |
| Entry | Breakdown below the consolidation channel |
| Stop | Above the highest high of the flag |
| Target | Impulse height projected downward from the breakdown |

---

## 3. Double Bottom

**Direction**: LONG

| Element | Detail |
|---------|--------|
| Setup | Two tests of the same support level with a rally between them |
| Confirmation | Breakout above the neckline (high of the inter-bottom rally) |
| Volume | Must increase on the second leg upward |
| Entry | At the neckline breakout |
| Stop | Below the double bottom low |

**Orderflow**: watch for bid-side absorption at the support level on the second test.

---

## 4. Double Top

**Direction**: SHORT

| Element | Detail |
|---------|--------|
| Setup | Two failed tests of the same resistance level |
| Confirmation | Breakdown below the neckline |
| Entry | At the neckline breakdown |
| Stop | Above the double top high |

---

## 5. BB Squeeze (Bollinger Band Squeeze)

**Direction**: Neutral → follow the breakout direction

| Element | Detail |
|---------|--------|
| Setup | Bollinger Bands abnormally contracted (ATR low, bandwidth below threshold) |
| Rule | Do NOT anticipate direction — wait for confirmed breakout |
| Confirmation | RSI + VWAP must align with breakout direction |
| Characteristic | Breakouts from squeezes are often fast and violent |

**Parameters**: BB period 20, 2σ — `src/analysis/technical.py` `compute_bollinger()`
**Key risk**: false breakout back inside the bands — wait for a full candle close outside.

---

## 6. VWAP Retest (Mean Reversion)

**Direction**: Depends on session bias

| Session | Bias | Signal |
|---------|------|--------|
| Bullish (price trending above VWAP) | LONG | Price tests VWAP from above, momentum slowing |
| Bearish (price trending below VWAP) | SHORT | Price tests VWAP from below, rejection visible |

**Invalidated if**: price breaks cleanly through VWAP rather than stalling at it.
**Signal hint**: `vwap_reversion` in SignalEngine.

---

## 7. EMA Stack

**Direction**: Based on EMA 9/21/55 alignment

| Stack | Bias | Setup |
|-------|------|-------|
| EMA9 > EMA21 > EMA55 | LONG | Pullback to EMA9 or EMA21 |
| EMA9 < EMA21 < EMA55 | SHORT | Rally to EMA9 or EMA21 |
| Mixed | NEUTRAL | No trade |

**Rule**: do NOT trade the crossover itself — wait for the pullback **after** the crossover. The cross confirms the trend; the pullback is the entry.
**Calculation**: `src/analysis/technical.py` — `compute_ema_stack(close)` → EMA 9/21/55

---

## 8. RSI Divergence

**Structure**: price and RSI(7) diverge → momentum exhaustion signal.

| Type | Price | RSI | Signal |
|------|-------|-----|--------|
| Bullish | Lower low | Higher low | LONG — sellers exhausting |
| Bearish | Higher high | Lower high | SHORT — buyers exhausting |

**Mandatory confirmation**: volume decline during divergence + VWAP alignment.
**Calculation**: `src/analysis/technical.py` — `compute_rsi(close, period=14)`

This is one of the most reliable patterns for crypto scalping when confirmed with volume.

---

## 9. Ascending Wedge (Bearish)

**Direction**: SHORT

| Element | Detail |
|---------|--------|
| Setup | Two converging trendlines, both sloping up (HH + HL but in compression) |
| Signal | Bearish — the uptrend is exhausting as range contracts |
| Entry | Breakdown of the lower support trendline on volume |
| Stop | Above the most recent higher high |

**Inverse**: Descending Wedge → LONG at breakout of upper resistance trendline.

---

## Pattern Performance Tracking

Historical win rate and average R:R per pattern is stored in the `pattern_stats` DuckDB table, populated when each paper trade closes:

```sql
SELECT pattern, COUNT(*) trades,
    ROUND(AVG(won::INT), 3) AS win_rate,
    ROUND(AVG(rr_achieved), 2) AS avg_rr
FROM pattern_stats
GROUP BY pattern ORDER BY win_rate DESC;
```

The PatternAnalyst agent cites these stats in its analysis (`historical_stats` field) when data is available.

---

## Links

- [[Trading Strategy]] — Signal weights and thresholds
- [[Orderflow Analysis]] — Confirmation layer for all patterns
- [[Signal Engine]] — Composite scoring that incorporates pattern signals
- [[Agent Prompts Philosophy]] — How PatternAnalyst is instructed
- [[DuckDB]] — `pattern_stats` table schema
