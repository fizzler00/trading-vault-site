# Roadmap

---

## Completed Features

### Infrastructure & Core
- [x] Redis pub/sub pipeline (feeds → analysis → dashboard)
- [x] DuckDB persistence (9 tables: signals, session_trades, market_snapshots, pattern_stats, paper_trades, bot_lessons, bot_scan_log, backtest_runs, backtest_equity)
- [x] Docker Compose (5 services: Redis, TradingView MCP, Bot, Advisor, Dashboard)
- [x] Binance WebSocket feed (trades, depth, klines, funding, liquidations, OI)
- [x] Macro feed (DXY, VIX, SPX, US10Y via yfinance)
- [x] News feed (CryptoPanic, RSS, Nitter)
- [x] Whale Alert feed (large on-chain transfers)

### Signal Engine
- [x] TechnicalScore: VWAP (35%), RSI (30%), EMA stack (20%), Bollinger (15%)
- [x] OrderFlowScore: CVD (45%), imbalance (35%), liquidations (20%)
- [x] SentimentScore: keyword + FinBERT + temporal decay
- [x] SignalEngine: weighted aggregate → CompositeSignal
- [x] PositionSizer: ATR-based with confidence scaling and volatility adjustment
- [x] SessionManager: 5-state machine (NORMAL → WARNING → RESTRICTED → PAUSED → STOPPED)
- [x] RSI Momentum Filter: Wilder RSI with extreme zone + divergence + slope signals

### AI Analysis
- [x] AI Advisor: 3 parallel analyzers (Decision, News, Coaching) with debate format
- [x] Four Agent Dispatcher: 4 sequential agents (PatternAnalyst, OrderflowAgent, NewsSentinel, SynthesisAgent)
- [x] AutonomousDecider: quality gate (verdict + confidence + key_levels)
- [x] BudgetTracker: rate limiting, daily cap, monthly EUR budget
- [x] MCP Client: TradingView MCP integration for chart reading
- [x] CopilotMonitor: multi-symbol analysis state machine
- [x] Movement Detector: price + volume spike detection with fallback periodic trigger

### Paper Trading & Bot
- [x] PaperTradingEngine: open/close positions, Redis capital tracking
- [x] PaperTradingMonitor: auto-open trades on strong signals
- [x] AutonomousTrader: event-driven via Redis pub/sub + asyncio lock
- [x] ReflectionAgent: lesson extraction from closed trades
- [x] TradeRecapGenerator: natural language trade summary

### Backtest System
- [x] Backtest engine: RSI-based, no look-ahead, realistic costs (fees + slippage + funding)
- [x] Two RSI methods: SMA and Wilder
- [x] 24 base combinations (3 symbols × 4 timeframes × 2 methods)
- [x] Sensitivity sweep (BTCUSDT 4H Wilder, entry 60–85, exit 15–40)
- [x] DuckDB storage: backtest_runs + backtest_equity tables

### Frontend React
- [x] MainTradingView: live candlestick + orderbook + signal gauges
- [x] SessionAnalytics: PnL history, win rate, drawdown chart
- [x] Copilot: AI Advisor interface (GO/NO-GO, news, coaching)
- [x] Analyst: 4-agent analysis results panel
- [x] PaperTrading: open/closed trades with PnL
- [x] BotActivity: scan log, lessons, progress bar, manual scan button

---

## Open / Upcoming

See [[Ideas & Improvements]] for ideas under consideration.

### High Priority
- [ ] Full composite signal backtest (not just RSI component)
- [ ] Walk-forward validation and out-of-sample testing
- [ ] Regime detection (avoid trading in unfavorable market conditions)

### Medium Priority
- [ ] Binance API integration for live order execution
- [ ] Performance dashboard with pattern breakdown by signal component
- [ ] Alert: notify when bot opens a paper trade (Telegram)

### Open Questions
- BTC only vs. multi-asset (ETH, SOL)? See [[Known Limitations]]
- 500ms polling vs. event-driven signal engine?
- AI latency acceptable for 1m scalping?

---

## Links

- [[Trading Bot - Overview]] — Current state
- [[Known Limitations]] — Gaps before going live
- [[Performance KPIs & Targets]] — Success metrics
