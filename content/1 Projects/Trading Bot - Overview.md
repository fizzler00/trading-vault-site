# Trading Bot — Overview

> Crypto scalping assistant for BTC perpetual futures on Binance.
> Autonomous signal detection → 4-agent AI analysis → paper trading simulation.

---

## Objective

Detect scalping setups (1m–5m) on BTCUSDT perp by combining:
1. Real-time technical analysis (VWAP, RSI, EMA, Bollinger)
2. Order flow (CVD, bid/ask imbalance, liquidations)
3. News/social sentiment (CryptoPanic, RSS, Nitter)
4. Macro context (DXY, VIX, SPX, US10Y)

Then submit each strong signal to a 4-agent Claude pipeline before opening a paper trade.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Signal computation | Python asyncio, pandas-ta |
| Data bus | Redis 7 (pub/sub + cache) |
| Persistence | DuckDB (9 tables) |
| AI analysis | Claude API (Anthropic SDK) |
| Chart tools | [[TradingView MCP]] (CDP port 9222) |
| Exchange feed | Binance WebSocket perpetuals |
| API / WebSocket | FastAPI + uvicorn |
| Frontend | React 18 + Tailwind + Vite |
| Infrastructure | Docker Compose (5 services) |

---

## High-Level Architecture

```
Binance WS ──┐
News feeds   ├──► Redis pub/sub ──► SignalEngine ──► CompositeSignal
Macro        ┘                              │
                                    |score|≥0.75?
                                       │
                     ┌─────────────────┴──────────────────┐
                     ▼                                      ▼
              AI Advisor                         AutonomousTrader
          (3 parallel agents)              (4 sequential agents)
          → Copilot dashboard              → paper trade GO/NO-GO
```

See [[Architecture Overview]] for the complete data flow.

---

## Key Files

| File | Role |
|------|------|
| `main.py` | Entry point, `signal_loop()`, orchestration |
| `src/analysis/signal_engine.py` | Composite score aggregation → [[Signal Engine]] |
| `src/ai/four_agent_dispatcher.py` | 4-agent sequential pipeline → [[Four Agent System]] |
| `src/ai/advisor.py` | 3-agent parallel advisor → [[AI Advisor]] |
| `src/bot/autonomous_trader.py` | Autonomous bot: scan → decide → paper trade |
| `src/bot/decision.py` | GO/NO-GO quality gate → [[Decision Engine]] |
| `src/bot/movement_detector.py` | Price+volume spike detection → [[Movement Detector]] |
| `src/analysis/rsi_momentum_signal.py` | RSI pre-scan filter → [[RSI Momentum Signal]] |
| `src/paper/trading.py` | Paper trade engine → [[Paper Trading]] |
| `src/dashboard/api.py` | FastAPI + WebSocket → [[API Reference]] |
| `src/backtest/runner.py` | Historical validation → [[Backtest System]] |
| `config/strategies.yaml` | Signal weights, thresholds, indicators |
| `config/risk.yaml` | Risk rules and position sizing |
| `config/ai.yaml` | AI models, budget limits, bot parameters |

---

## Launch

```bash
# Full Docker stack
docker compose up -d

# Local development
python main.py --session BTC --capital 10000
cd frontend && npm run dev    # http://localhost:5173
```

---

## Current Status

- ✅ Full signal pipeline live (BTCUSDT perpetual, 500ms)
- ✅ 4-agent autonomous bot (paper trading only)
- ✅ 3-agent AI Advisor (Copilot dashboard)
- ✅ React dashboard (6 pages)
- ✅ Backtest system (RSI, all timeframes)
- 🟡 Paper trading only — no real order execution
- ❌ Live trading not yet implemented

---

## Links

- [[Strategy Review Guide]] — Entry point for external reviewers
- [[Roadmap]] — Feature list and next steps
- [[Known Limitations]] — What the bot can't do yet
- [[Architecture Overview]] — Complete system diagram
