# Technical Indicators

> Reference file: `src/analysis/technical.py`
> Parameters: `config/strategies.yaml` → `technical` section

---

## Role in the Pipeline

All indicators are computed inside `TechnicalScore.compute(df, symbol)` — `src/analysis/technical.py`. The combined result contributes **30%** of the [[Signal Engine]] composite score.

---

## VWAP — Volume Weighted Average Price (35% of TechnicalScore)

**Function**: `compute_vwap(df)` in `src/analysis/technical.py`

Intraday VWAP calculated on OHLCV candles. Resets daily.

**Signal formula**:
```python
distance = (price - vwap) / atr   # normalized by ATR
# distance > 0 → price above VWAP → bullish
# distance < 0 → price below VWAP → bearish
```

ATR normalization prevents inflated signals during low-volatility periods.

**Associated pattern**: [[Pattern Library#6. VWAP Retest (Mean Reversion)]]

---

## RSI — Relative Strength Index (30% of TechnicalScore)

**Function**: `compute_rsi(close, period=14)` in `src/analysis/technical.py`

```python
signal = (50 - RSI) / 50
# RSI = 30 → signal = +0.40 (bullish, oversold)
# RSI = 50 → signal = 0.00 (neutral)
# RSI = 70 → signal = -0.40 (bearish, overbought)
```

Parameters:
- Fast (scalping): 7 periods
- Standard: 14 periods (used in signal engine and divergence patterns)

**Note**: this is different from the [[RSI Momentum Signal]] filter, which uses Wilder's EMA method specifically for the autonomous bot's pre-scan check.

**Associated pattern**: [[Pattern Library#8. RSI Divergence]]

---

## EMA Stack — Exponential Moving Averages (20% of TechnicalScore)

**Function**: `compute_ema_stack(close)` in `src/analysis/technical.py`

| EMA | Period |
|-----|--------|
| Fast | 9 |
| Mid | 21 |
| Slow | 55 |

**Signal**:
```python
EMA9 > EMA21 > EMA55  → +0.6  (bullish stack)
EMA9 < EMA21 < EMA55  → -0.6  (bearish stack)
Mixed alignment        → 0.0  (neutral)
```

**Associated pattern**: [[Pattern Library#7. EMA Stack]]

---

## Bollinger Bands (15% of TechnicalScore)

**Function**: `compute_bollinger(close, period=20, std=2.0)` in `src/analysis/technical.py`

Returns `{upper, mid, lower}`.

**Signal**:
- Price near the lower band → bullish pressure
- Price near the upper band → bearish pressure

**Associated pattern**: [[Pattern Library#5. BB Squeeze (Bollinger Band Squeeze)]]

---

## ATR — Average True Range

**Function**: `compute_atr(df, period=14)` in `src/analysis/technical.py`

ATR is a volatility measure used by multiple components:

| Usage | Where |
|-------|-------|
| Normalize VWAP distance signal | `TechnicalScore` |
| Stop-loss distance: `ATR × 1.5` | `PositionSizer` (`src/risk/position_sizing.py`) |
| High-volatility detection: `ATR > 2× 20d avg` | `PositionSizer` |

---

## Dashboard Chart Overlays

**File**: `frontend/src/components/TradingChart.jsx`

| Indicator | Color |
|-----------|-------|
| VWAP | Orange |
| EMA 9 | Blue |
| EMA 21 | Red |
| EMA 55 | Green |
| Bollinger Bands | Gray |

---

## Links

- [[Signal Engine]] — TechnicalScore integration (30% weight)
- [[Pattern Library]] — Patterns that depend on technical indicators
- [[Risk Management]] — ATR-based stop sizing
- [[RSI Momentum Signal]] — Separate RSI filter for autonomous bot
- [[Configuration Reference]] — technical parameters in strategies.yaml
