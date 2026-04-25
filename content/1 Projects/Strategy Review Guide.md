# Strategy Review Guide

> **Entry point for external reviewers.** This document is your map. Start here.

---

## What This Bot Does — In Five Lines

This is a crypto scalping assistant for **BTC perpetual futures on Binance**. It continuously computes a composite signal score from four data layers (technical, orderflow, sentiment, macro). When a strong signal is detected, it triggers a four-agent AI pipeline (Claude API) to validate the setup. If all agents agree, it opens a **simulated (paper) trade** — no real capital is at risk. The entire system is observable in real time through a React dashboard.

---

## System Map

```
Live Data (Binance WS + News + Macro)
        │
        ▼
Signal Engine — composite score every 500ms
        │
  score ≥ |0.75|?
        │
   ┌────┴────┐
   │         │
  YES        NO → log to DuckDB, broadcast to dashboard
   │
   ▼
Four-Agent AI Pipeline (sequential)
   ├─ Agent 1: PatternAnalyst  → chart structure + key levels
   ├─ Agent 2: OrderflowAgent  → orderbook timing confirmation
   ├─ Agent 3: NewsSentinel    → macro/news coherence
   └─ Agent 4: SynthesisAgent  → unified verdict + confidence score
        │
  verdict = viable AND
  confidence_score ≥ 7?
        │
       YES → Open paper trade (PaperTradingEngine)
        NO → Log skip_reason to DuckDB
```

A second parallel pipeline, the **AI Advisor** (3 agents running simultaneously), provides a human-readable opinion in the Copilot dashboard — independent of the autonomous bot.

---

## Recommended Reading Paths

### Path A — Trader / Strategy Evaluator
Focused on: does this strategy have a real edge? Is risk controlled?

1. [[Trading Strategy]] — signal weights, thresholds, named strategies
2. [[Pattern Library]] — the 9 active patterns with entry/exit/target logic
3. [[Risk Management]] — drawdown states, position sizing algorithm
4. [[Performance KPIs & Targets]] — what success looks like, current benchmarks
5. [[Backtest System]] — historical validation methodology and results
6. [[Known Limitations]] — honest assessment of weaknesses

### Path B — Quantitative Analyst / Risk Manager
Focused on: is the math sound? Are costs realistic? Is risk well-defined?

1. [[Signal Engine]] — scoring formula, weights, thresholds
2. [[Orderflow Analysis]] — CVD, imbalance, liquidation signals
3. [[Backtest System]] — engine, cost model (fees + slippage + funding), metrics
4. [[Risk Management]] — SessionManager state machine, PositionSizer algorithm
5. [[Configuration Reference]] — all parameters with defaults and impact
6. [[Performance KPIs & Targets]] — Sharpe, CAGR, max drawdown targets

### Path C — Software Architect / Technical Auditor
Focused on: is the system well-built? Are there failure modes?

1. [[Architecture Overview]] — end-to-end data flow diagram
2. [[Four Agent System]] — sequential AI pipeline, AutonomousTrader cycle
3. [[AI Advisor]] — parallel 3-agent pipeline, difference from 4-agent
4. [[Decision Engine]] — GO/NO-GO quality gate (exact code logic)
5. [[API Reference]] — FastAPI endpoints + WebSocket format
6. [[Docker Infrastructure]] — 5 services, environment variables
7. [[Known Limitations]] — architectural constraints and failure modes

---

## Live vs. Simulated — Clarity Table

| Component | Status | Notes |
|-----------|--------|-------|
| Signal computation | ✅ Live | Runs every 500ms on real Binance data |
| AI analysis (4 agents) | ✅ Live | Real Claude API calls |
| Trade execution | 🟡 Paper only | No real orders sent to Binance |
| Capital at risk | 🟡 Virtual | Starting capital configurable (default 10,000 EUR) |
| Funding costs | ✅ Modeled | Included in backtest and paper PnL |
| Exchange fees | ✅ Modeled | 0.05% taker per side |
| Real-time data | ✅ Live | Binance WebSocket perpetuals |

---

## Key Parameters at a Glance

| Parameter | Value | File |
|-----------|-------|------|
| Asset | BTCUSDT perp | `config/ai.yaml` |
| Signal threshold (LONG) | score ≥ +0.65 | `config/strategies.yaml` |
| Signal threshold (SHORT) | score ≤ −0.65 | `config/strategies.yaml` |
| Strong signal (triggers AI) | \|score\| ≥ 0.75 | `config/strategies.yaml` |
| Min confidence to trade | 7/10 | `config/ai.yaml` |
| Max leverage | 2× | `config/risk.yaml` |
| Risk per trade | 1% of capital | `config/risk.yaml` |
| Hard stop (daily) | −5% drawdown | `config/risk.yaml` |
| Signal compute interval | 500ms | `config/strategies.yaml` |
| AI scan interval | 180s | `config/ai.yaml` |

---

## Open Questions for the Reviewer

The following strategic questions are currently **unresolved**. Your input is welcome:

1. **BTC only vs. multi-asset** — The bot is currently configured for BTCUSDT only. Is cross-asset correlation (ETH, SOL) adding signal or just noise?
2. **Signal engine at 500ms** — Is a high-frequency polling engine better than an event-driven approach for this strategy? Cost vs. responsiveness tradeoff.
3. **AI confirmation layer** — The 4-agent pipeline adds 30–90s of latency before opening a trade. For a scalping strategy, is this a feature (prevents bad entries) or a bug (misses the move)?
4. **Pattern detection** — Currently, patterns are identified by the AI agent from raw chart data. No algorithmic pattern detection runs before the AI. Is this robust?
5. **Live trading readiness** — What would need to change to go from paper to live? (See [[Known Limitations]])

---

## Links

- [[Trading Bot - Overview]] — Technical stack and project status
- [[Roadmap]] — Completed features and next steps
- [[Architecture Overview]] — Full system data flow
