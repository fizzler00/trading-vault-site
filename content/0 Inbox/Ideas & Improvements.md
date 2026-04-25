# Ideas & Improvements

> Quick capture space. Add ideas here, sort later.

---

## Format

```
### [Title]
**Context:** Why this idea? What problem does it solve?
**Idea:** Detailed description
**Files affected:** e.g. src/ai/analyzers/decision.py
**Priority:** High / Medium / Low
```

---

## Ideas Under Consideration

### Full composite signal backtest
**Context:** The current backtest only validates the RSI component. The full signal engine (technical + orderflow + sentiment + macro) has never been tested historically.
**Idea:** Build a replay engine that feeds historical market data through the full SignalEngine and records composite signals, then simulates paper trades.
**Files affected:** `src/backtest/`, `src/analysis/signal_engine.py`
**Priority:** High

### Walk-forward validation
**Context:** Current backtest optimizes on full history — risk of overfitting.
**Idea:** Implement walk-forward testing: train on first 70% of data, test on remaining 30%, repeat with rolling windows.
**Files affected:** `src/backtest/runner.py`
**Priority:** High

### BTC focus — revisit multi-asset
**Context:** Bot is currently BTCUSDT only. Question: is adding ETH/SOL worth the added complexity? Does cross-asset correlation provide signal or noise?
**Idea:** Run a comparative analysis — BTC-only vs. multi-asset paper trading over 30 days. Compare Sharpe and win rate.
**Priority:** Medium

### Event-driven signal engine vs 500ms polling
**Context:** Signal engine runs every 500ms. Alternative: event-driven approach that activates only on incoming market data events (new candle, large trade, liquidation).
**Idea:** Benchmark latency and CPU usage. Event-driven may reduce false triggers and compute cost.
**Files affected:** `main.py`, `src/analysis/signal_engine.py`
**Priority:** Medium

### Binance API live order execution
**Context:** Currently paper trading only. Going live requires a real order execution module.
**Idea:** Add a LiveTradingEngine alongside PaperTradingEngine, starting with market orders + stop-loss management.
**Files affected:** new `src/live/` module
**Priority:** Low (after full backtest + walk-forward validation)

### Pattern library visualization in TradingView
**Context:** PatternAnalyst identifies patterns textually. No visual confirmation loop.
**Idea:** After pattern detection, have the agent draw the pattern on the TradingView chart using `draw_shape` MCP tools, making it verifiable visually.
**Files affected:** `src/ai/analyzers/pattern_analyst.py`, `src/ai/prompts/pattern_analyst.txt`
**Priority:** Medium

### Regime detection
**Context:** Strategy performs differently in trending vs. ranging markets. No automatic detection.
**Idea:** Classify current market regime (trending/ranging/high-vol/low-vol) and apply different signal weights or disable bot in unfavorable regimes.
**Files affected:** new `src/analysis/regime.py`
**Priority:** Medium

### News pipeline audit
**Context:** Does Claude actually read the news pipeline correctly? How do news impact trade decisions?
**Idea:** Add logging to capture which specific news items were present when each trade was opened. Analyze correlation between news sentiment and win rate.
**Files affected:** `src/paper/trading.py`, `src/core/db.py`
**Priority:** Medium
