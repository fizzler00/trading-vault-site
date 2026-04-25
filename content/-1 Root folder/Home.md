# Trading Bot — Home

> Crypto scalping assistant for BTC perpetual futures on Binance.
> Autonomous signal detection → 4-agent AI analysis → paper trading simulation.

---

## For Reviewers

**Start here:** [[Strategy Review Guide]] — executive summary, system map, reading paths by profile (trader / quant / developer), open questions.

---

## Quick Navigation

### Projects
- [[Strategy Review Guide]] — Entry point for external reviewers
- [[Trading Bot - Overview]] — Vision, tech stack, project status
- [[Roadmap]] — Completed features and next steps

### Strategy (Caps)
- [[Trading Strategy]] — Signal weights, thresholds, named strategies
- [[Risk Management]] — Risk rules, session states, position sizing
- [[Paper Trading]] — Trade simulation, virtual capital
- [[Performance KPIs & Targets]] — Success metrics and benchmarks
- [[Known Limitations]] — Honest assessment of what the bot can't do
- [[Session SOP]] — Step-by-step session guide

### Signal & Analysis (Garden)
- [[Pattern Library]] — 9 active patterns with entry/exit/target logic
- [[Signal Engine]] — Composite score pipeline: technical → orderflow → sentiment → macro
- [[Orderflow Analysis]] — CVD, imbalance, liquidations, order walls
- [[News & Sentiment]] — News sources, scoring, temporal decay
- [[Movement Detector]] — Price + volume spike detection
- [[RSI Momentum Signal]] — Pre-scan RSI filter for autonomous bot

### AI Pipelines (Resources)
- [[Four Agent System]] — Sequential 4-agent pipeline (autonomous bot)
- [[AI Advisor]] — Parallel 3-agent pipeline (human trader copilot)
- [[AI Advisor vs Four Agents]] — Comparison: when each fires, what they do
- [[Decision Engine]] — GO/NO-GO quality gate
- [[Agent Prompts Philosophy]] — How agents are instructed, how to modify
- [[AI Budget System]] — Rate limiting and cost tracking
- [[Backtest System]] — RSI historical validation

### Infrastructure (Tools + Resources)
- [[Architecture Overview]] — Full data flow diagram
- [[Configuration Reference]] — All parameters across 3 config files
- [[API Reference]] — FastAPI endpoints + WebSocket formats
- [[TradingView MCP]] — Chart tools setup, CDP configuration
- [[Redis]] — All pub/sub channels and cache keys
- [[DuckDB]] — Schema of all 9 tables
- [[Docker Infrastructure]] — 5 services, environment variables
- [[Technical Indicators]] — VWAP, RSI, EMA, Bollinger — formulas and weights

---

## Entry Point

```bash
# Full stack
docker compose up -d

# Local dev
python main.py --session BTC --capital 10000
cd frontend && npm run dev  # http://localhost:5173
```

Signal flow: `main.py` → `signal_loop()` → `SignalEngine` → Redis → WebSocket broadcast → Dashboard

---

## Ideas & Improvements

- [[Ideas & Improvements]]
