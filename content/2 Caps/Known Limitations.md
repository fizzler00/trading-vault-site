# Known Limitations

> An honest assessment of what this system cannot do, where it may fail, and what would need to change before going live.

---

## Strategic Limitations

### 1. Backtest covers only RSI, not the full signal engine

The backtest system validates the RSI momentum signal in isolation. The full composite signal (technical 30% + orderflow 35% + sentiment 20% + macro 15%) has **not been backtested end-to-end**. The full engine's edge is inferred but not statistically proven.

**Impact**: medium-high. The strategy's historical performance under the composite signal is unknown.

### 2. Pattern detection is AI-dependent, not algorithmic

The `PatternAnalyst` agent reads chart data and identifies patterns (bull flag, double bottom, etc.) using Claude's language understanding. There is no separate algorithmic pattern detector that runs independently. If the AI misidentifies a pattern or hallucinates structure, there is no code-level safety net.

**Impact**: medium. The 4-agent consensus partially mitigates this — other agents can contradict a bad pattern call.

### 3. No walk-forward or out-of-sample validation

Backtest parameters (RSI thresholds, sensitivity sweep) are optimized on the full available history. There is no out-of-sample hold-out period or walk-forward testing. Overfitting risk is unknown.

**Impact**: medium. Most relevant for the RSI sensitivity sweep (risk of curve-fitting to specific thresholds).

### 4. Strategy performance is regime-dependent

Scalping strategies that rely on mean reversion (VWAP retest) and momentum (EMA stack, RSI) tend to perform well in **ranging to mildly trending** markets. In extreme trend regimes (strong bull run, capitulation events) or low-liquidity conditions, the signal weights and thresholds may need adjustment. The system has no automatic regime detection.

**Impact**: high in adverse market regimes.

---

## Architectural Limitations

### 5. Signal engine latency vs. scalping timeframe

The signal engine runs every 500ms. For a 1m scalping strategy, a 500ms compute delay is acceptable. However, the **AI pipeline adds 30–90 seconds** of latency before a paper trade opens. In fast-moving markets (breakout, liquidation cascade), the entry price by the time the AI confirms may be significantly worse than the signal price.

**Impact**: material. This is the most significant gap between paper and real scalping. The 4-agent pipeline may be better suited for 5m–15m timeframes.

### 6. Single exchange dependency

All market data, orderflow, and trade execution (paper) depends on **Binance perpetuals only**. No fallback exchange, no cross-exchange arbitrage data.

**Impact**: low in normal operation. High if Binance API has downtime.

### 7. No real-time P&L attribution

The system tracks overall paper PnL but does not decompose it by signal component (which 30% of the score came from technical? which from orderflow?). It is not possible to determine which components are actually contributing positive alpha without custom queries.

**Impact**: low for trading, high for strategy improvement.

### 8. Memory between sessions

The `ReflectionAgent` extracts lessons from closed trades and stores them in DuckDB. The autonomous bot reads the last N lessons as context. However, these lessons are **not structured** — they are freeform text from Claude. There is no systematic feedback loop that updates signal weights or thresholds based on observed performance.

**Impact**: low for day-to-day operation. Missed opportunity for systematic improvement.

---

## AI / Claude API Limitations

### 9. Hallucination and consistency

Claude agents can occasionally produce outputs that are internally inconsistent or confidently wrong. The four-agent pipeline mitigates this through cross-agent consensus, but it does not eliminate the risk. The `SynthesisAgent` may produce a "viable" verdict based on a misidentified pattern.

**Impact**: the `AutonomousDecider`'s minimum confidence threshold (7/10) filters out the most uncertain outputs.

### 10. Cost and rate limits

Each 4-agent scan costs approximately:
- PatternAnalyst: ~2,000–5,000 input tokens (Sonnet)
- OrderflowAgent: ~500–1,500 input tokens (Haiku)
- NewsSentinel: ~1,000–2,000 input tokens (Sonnet)
- SynthesisAgent: ~3,000–6,000 input tokens (Opus)

At current pricing, approximately **€0.05–0.20 per scan**. With a 3-minute scan interval and 8-hour sessions, this is ~160 scans/day = ~€8–32/day. The monthly budget cap (€20 by default) will be hit quickly if the bot runs continuously. See [[AI Budget System]].

**Impact**: significant for continuous operation. Budget cap should be adjusted before extended runs.

### 11. TradingView MCP dependency

The `PatternAnalyst` relies on TradingView MCP tools (CDP port 9222) to read live chart data. If the TradingView desktop app is not running, or the CDP connection drops, the agent will fail or produce degraded analysis.

**Impact**: medium. The system logs the failure but does not gracefully degrade to a code-only technical analysis.

---

## Pre-Live Trading Checklist

If transitioning from paper to live trading, the following would need to be addressed:

- [ ] **Order execution module** — PaperTradingEngine needs a real exchange adapter (Binance REST/WebSocket for order placement)
- [ ] **Slippage handling** — Market order slippage on entry is currently fixed at 0.05%. Real slippage depends on position size and book depth.
- [ ] **Full signal backtest** — Validate the composite signal engine end-to-end, not just RSI
- [ ] **Walk-forward validation** — Out-of-sample test to check for overfitting
- [ ] **Regime detection** — Consider disabling the bot during identified unfavorable regimes
- [ ] **Latency optimization** — For 1m scalping, the AI pipeline latency (30–90s) is problematic. Consider pre-approval or shorter AI pipelines for faster entries.
- [ ] **Drawdown circuit breakers** — Current limits (−5% hard stop) are per-session. Add daily/weekly hard stops.
- [ ] **Position reconciliation** — Ensure system state matches exchange state on restart
- [ ] **API key security** — Audit key permissions, use read-only keys where possible

---

## Links

- [[Performance KPIs & Targets]] — What success looks like
- [[Backtest System]] — Current validation coverage and gaps
- [[Risk Management]] — Existing protections
- [[Strategy Review Guide]] — Context for reviewers
