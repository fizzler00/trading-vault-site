# Orderflow Analysis

> Reference file: `src/analysis/orderflow.py` — class `OrderFlowScore`

---

## Role

Orderflow is the highest-weighted component of the [[Signal Engine]] (35%). Its purpose: confirm or invalidate the **timing of entry**. A textbook bull flag setup with a massive ask wall directly above the breakout level is not a valid entry — the orderflow agent would flag it.

---

## Three Dimensions

### 1. CVD — Cumulative Volume Delta (45%)

**Calculation**: `compute_cvd_score(trades)` in `src/analysis/orderflow.py`

CVD measures aggregated buyer vs. seller aggression on recent trades over a 60-minute rolling window:
- Taker buy trade (buyer initiates) → positive delta
- Taker sell trade (seller initiates) → negative delta

**Interpretation**:

| CVD direction | Price direction | Signal |
|---------------|-----------------|--------|
| Rising | Rising | Healthy bullish trend |
| Falling | Falling | Healthy bearish trend |
| Falling | Rising | Bearish divergence — buyers exhausting |
| Rising | Falling | Bullish divergence — sellers exhausting |

**Signal hint**: `cvd_divergence` in SignalEngine when divergence is detected.

**Data source**: Redis channel `market:{symbol}:trades` (Binance aggTrade WebSocket)

---

### 2. Bid/Ask Imbalance (35%)

**Calculation**: `compute_imbalance(orderbook, levels=5)` in `src/analysis/orderflow.py`

```python
imbalance = (total_bid_volume - total_ask_volume) / (total_bid_volume + total_ask_volume)
# Result: [-1, +1], clipped at threshold (default: 0.25)
```

**Interpretation**:
- Imbalance > 0 → more bid volume → buying pressure
- Imbalance < 0 → more ask volume → selling pressure

**Data source**: Redis channel `market:{symbol}:orderbook` (Binance depth20 WebSocket)

---

### 3. Liquidation Signal (20%)

**Logic**:
- Long liquidations > short liquidations → sellers were aggressive → **bullish bounce probable**
- Short liquidations > long liquidations → buyers were squeezed → **bearish continuation probable**

Significant threshold: $2M USD. Major threshold: $5M USD. Configured in `strategies.yaml`.

**Signal hint**: `liquidation_hunt` in SignalEngine when a large liquidation cluster is detected.

**Data source**: Redis channel `market:{symbol}:liquidations` (Binance forceOrder WebSocket)

---

## Order Wall Detection

**Calculation**: `detect_walls(orderbook, side, multiplier=3.0)` in `src/analysis/orderflow.py`

A wall is any order book level where volume exceeds 3× the average volume of other levels:

```python
is_wall = level_volume > wall_multiplier × mean(all_other_levels_volume)
```

**Interpretation**:
- Ask wall **above** current price → strong resistance → blocks LONG breakout
- Bid wall **below** current price → strong support → blocks SHORT breakdown

The `OrderflowAgent` (Agent 2 in the 4-agent pipeline) explicitly checks for walls before confirming or denying a setup. A confirmed wall in the direction of the trade is flagged as a risk factor.

---

## OrderFlow Agent (AI Layer)

In addition to the algorithmic scoring, the `OrderflowAgent` (`src/ai/analyzers/orderflow_agent.py`) reads:
- Order book snapshot
- CVD recent data
- Funding rate
- Open interest trend

And returns:
```json
{
  "imbalance": 0.35,
  "dominant_side": "buyers",
  "walls": [{"side": "ask", "price": 95000, "qty_usd": 1200000}],
  "funding_rate": 0.01,
  "funding_risk": "neutral",
  "oi_trend": "expanding",
  "confirms_setup": true,
  "timing_verdict": "good|caution|poor"
}
```

See [[Four Agent System]] — Agent 2.

---

## Configuration (`config/strategies.yaml`)

| Parameter | Default | Notes |
|-----------|---------|-------|
| `orderflow.cvd_window_minutes` | 60 | Rolling window for CVD |
| `orderflow.imbalance_threshold` | 0.25 | Min absolute imbalance to score |
| `orderflow.wall_multiplier` | 3.0 | Wall detection sensitivity |
| `orderflow.wall_levels` | 5 | Top N book levels to check |
| `orderflow.liq_significant_usd` | 2,000,000 | Medium liquidation threshold |
| `orderflow.liq_major_usd` | 5,000,000 | Major liquidation threshold |

---

## Links

- [[Signal Engine]] — Integration (35% weight)
- [[Redis]] — Data channels for all orderflow inputs
- [[Four Agent System]] — Agent 2 (OrderflowAgent) detail
- [[Pattern Library]] — Patterns that depend on orderflow confirmation
- [[Configuration Reference]] — orderflow parameters
