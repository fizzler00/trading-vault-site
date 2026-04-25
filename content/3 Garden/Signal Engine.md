# Signal Engine

> Reference file: `src/analysis/signal_engine.py`

---

## Role

The `SignalEngine` aggregates scores from four independent components into a single `CompositeSignal`. It runs every **500ms** via `main.py → signal_loop()` and is the heartbeat of the entire system.

---

## Scoring Pipeline

```
TechnicalScore    ──(30%)──┐
OrderFlowScore    ──(35%)──┤
SentimentScore    ──(20%)──┼──► SignalEngine.aggregate() ──► CompositeSignal
MacroScore        ──(15%)──┘
```

---

## CompositeSignal (dataclass)

| Field | Type | Description |
|-------|------|-------------|
| `score` | float [−1, +1] | Weighted composite score |
| `direction` | str | `LONG` / `SHORT` / `NEUTRAL` |
| `confidence` | float [0, 1] | Score magnitude + component agreement |
| `strategy` | str | Named strategy hint (e.g., `vwap_reversion`) |
| `is_strong` | bool | `True` if \|score\| ≥ 0.75 |
| `component_scores` | dict | Individual scores `{technical, orderflow, sentiment, macro}` |

---

## Direction Thresholds

```python
score >= +0.65  → direction = "LONG"
score <= −0.65  → direction = "SHORT"
otherwise       → direction = "NEUTRAL"
```

---

## Confidence Formula

```python
confidence = 0.5 × abs(score) + 0.5 × component_agreement_score
```

`component_agreement_score` is high when technical + orderflow + sentiment all point in the same direction. A signal at 0.80 with all components aligned → high confidence (~0.85). Same score with contradicting sentiment → reduced confidence (~0.55).

---

## Component: TechnicalScore

**File**: `src/analysis/technical.py`

| Indicator | Internal weight | Formula |
|-----------|----------------|---------|
| VWAP | 35% | `(price - VWAP) / ATR` (distance normalized by volatility) |
| RSI | 30% | `(50 - RSI) / 50` — below 50 = bullish bias |
| EMA stack | 20% | +0.6 (EMA9>21>55) / −0.6 (EMA9<21<55) / 0 (mixed) |
| Bollinger Bands | 15% | Proximity to lower band (bullish) vs upper band (bearish) |

Key functions: `compute_vwap()`, `compute_rsi()`, `compute_bollinger()`, `compute_ema_stack()`, `compute_atr()`

---

## Component: OrderFlowScore

**File**: `src/analysis/orderflow.py`

| Indicator | Internal weight | Formula |
|-----------|----------------|---------|
| CVD | 45% | Cumulative buy vs sell pressure over 60min rolling window |
| Bid/Ask Imbalance | 35% | `(bid_vol − ask_vol) / (bid_vol + ask_vol)` on top 5 levels |
| Liquidation signal | 20% | Long liq > short liq → bullish; short liq > long liq → bearish |

Key functions: `compute_cvd_score()`, `compute_imbalance()`, `detect_walls()`

See [[Orderflow Analysis]] for full detail.

---

## Component: SentimentScore

**File**: `src/analysis/sentiment.py`

Score [−1, +1] weighted by source trust + temporal decay (half-life: 30 min).

See [[News & Sentiment]] for full detail.

---

## Component: MacroScore

**Sources**: DXY, VIX, SPX, US10Y via `src/feeds/macro.py` (yfinance, polled every 300s)

Logic:
- DXY strong + VIX high → bearish pressure on risk assets (BTC/ETH/SOL)
- DXY weak + SPX trending up → favorable risk environment

---

## Strong Signal → AI Analysis

When `is_strong = True` (|score| ≥ 0.75):

1. `main.py` publishes signal context to Redis channel `signal:strong`
2. **AI Advisor** (`src/ai/advisor.py`) — subscribes, launches 3 parallel analyzers → Copilot dashboard
3. **AutonomousTrader** — event-driven, monitors `bot:trigger:{symbol}` from MovementDetector

See [[AI Advisor vs Four Agents]] for the distinction between the two pipelines.

---

## Three Scan Triggers for the Autonomous Bot

| Trigger | Mechanism |
|---------|-----------|
| MovementDetector spike | Price +0.3% in 5 candles AND volume > 0.7× 20-bar avg → publishes to Redis |
| MovementDetector fallback | If quiet for 30min → forces periodic scan |
| Manual | `POST /bot/scan` from dashboard → direct `trigger_scan()` |

One `asyncio.Lock` ensures only one scan runs at a time. If locked, `trigger_scan()` returns `False` → API returns 409.

---

## Named Strategy Hints

| Hint | Condition |
|------|-----------|
| `vwap_reversion` | Price far from VWAP, momentum slowing |
| `cvd_divergence` | CVD diverges from price movement |
| `liquidation_hunt` | Liquidation spike → likely reversal |
| `news_momentum` | Strong sentiment + aligned technical |
| `orderbook_absorption` | Large wall absorbed → breakout |

---

## Links

- [[Trading Strategy]] — Weights and thresholds
- [[Orderflow Analysis]] — Detail of the 35% component
- [[News & Sentiment]] — Detail of the 20% component
- [[Four Agent System]] — AI pipeline triggered by strong signals
- [[Movement Detector]] — Spike detection that triggers the bot
- [[Configuration Reference]] — All scoring and threshold parameters
