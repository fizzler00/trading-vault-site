# Architecture Overview

> Full end-to-end data flow. Reference for understanding how all components connect.

---

## Data Flow — Full System

```
═══════════════════════════════════════════════════
  FEEDS (raw data ingestion)
═══════════════════════════════════════════════════

BinanceMarketDataFeed  src/feeds/market_data.py
├── WebSocket: trades, depth20, markPrice, forceOrder, klines (1m)
└── REST poll every 60s: Open Interest

NewsSentimentFeed      src/feeds/news_sentiment.py
├── CryptoPanic REST
├── RSS (CoinDesk, CoinTelegraph, TheBlock, Decrypt)
└── Nitter mirrors (Trump, Elon, Powell, BlackRock, Wu Blockchain)

MacroFeed              src/feeds/macro.py
└── yfinance: DXY, VIX, SPX, US10Y (polled every 300s)

WhaleAlertFeed         src/feeds/onchain.py
└── REST poll every 30s: transfers > $500k

        │
        ▼
═══════════════════════════════════════════════════
  REDIS — Central Data Bus
═══════════════════════════════════════════════════
  market:{symbol}:kline_1m  trades  orderbook  funding  liquidations
  sentiment:news  ·  macro:market  ·  onchain:whales
  ob:{symbol}  ·  market:{symbol}  ·  oi:{symbol}

        │
        ▼
═══════════════════════════════════════════════════
  SIGNAL COMPUTATION  (main.py → signal_loop, every 500ms)
═══════════════════════════════════════════════════

TechnicalScore   src/analysis/technical.py    (30%)
└── VWAP (35%) + RSI (30%) + EMA stack (20%) + Bollinger (15%)

OrderFlowScore   src/analysis/orderflow.py    (35%)
└── CVD (45%) + imbalance (35%) + liquidations (20%)

SentimentScore   src/analysis/sentiment.py    (20%)
└── keyword + FinBERT + temporal decay (half-life 30min)

MacroScore                                    (15%)
└── DXY, VIX, SPX, US10Y

        │
        ▼
SignalEngine.aggregate()   src/analysis/signal_engine.py
→ CompositeSignal {score, direction, confidence, strategy, is_strong}

        │
        ├──(if is_strong)──► Redis: signal:strong
        ├── DuckDB snapshot every 60s
        └── WebSocket broadcast → /ws/signals

═══════════════════════════════════════════════════
  STRONG SIGNAL PIPELINE (|score| ≥ 0.75)
═══════════════════════════════════════════════════

→ AI Advisor (microservice, src/ai/advisor.py)
  ├── Subscribes to Redis: signal:strong
  ├── Dispatches 3 analyzers IN PARALLEL (10s timeout each)
  │   ├── DecisionAnalyzer  (Opus)   → GO/NO-GO
  │   ├── NewsAnalyzer      (Sonnet) → sentiment override
  │   └── CoachingAnalyzer  (Opus)   → session psychology
  └── Publishes to Redis: ai:analysis → /ws/analysis → Copilot page

═══════════════════════════════════════════════════
  AUTONOMOUS BOT (src/bot/autonomous_trader.py)
═══════════════════════════════════════════════════

Triggered by (any one of):
  ├── MovementDetector: price +0.3% in 5×5m candles AND volume > 0.7× avg → Redis bot:trigger
  ├── MovementDetector fallback: 30min quiet → periodic trigger
  └── POST /bot/scan (manual from dashboard)

asyncio.Lock → only one scan at a time (409 if locked)

Scan cycle:
  1. _preliminary_scan()
     └── RsiMomentumFilter.check(candles) → skip if inactive

  2. FourAgentDispatcher.dispatch()   src/ai/four_agent_dispatcher.py
     ├── Agent 1: PatternAnalyst (Sonnet) → chart structure + MCP tools
     ├── Agent 2: OrderflowAgent (Haiku)  → orderbook timing
     ├── Agent 3: NewsSentinel   (Sonnet) → news coherence
     └── Agent 4: SynthesisAgent (Opus)   → unified verdict

  3. AutonomousDecider.should_trade()  src/bot/decision.py
     └── verdict="viable" AND confidence≥7 AND key_levels complete?

  4. If GO → PaperTradingEngine.open_position()

  5. Log to DuckDB: bot_scan_log

═══════════════════════════════════════════════════
  PAPER TRADING
═══════════════════════════════════════════════════

PaperTradingEngine    src/paper/trading.py
├── Positions stored in Redis: paper:position:{id}
└── Capital stored in Redis: paper:capital

PaperTradingMonitor   src/paper/monitor.py
└── Auto-opens trades on strong signals (separate from autonomous bot)

TradeRecapGenerator   src/paper/recap.py
└── Claude API summary of each closed trade → paper_trades.recap

ReflectionAgent       src/bot/reflection.py
└── Lesson extraction after close → DuckDB: bot_lessons

═══════════════════════════════════════════════════
  DASHBOARD
═══════════════════════════════════════════════════

FastAPI + WebSocket    src/dashboard/api.py
├── /ws/signals  → CompositeSignal + market data
├── /ws/analysis → AI Advisor results
└── /ws/paper    → paper trade events + capital

React Frontend  frontend/src/
└── Pages: MainTradingView, SessionAnalytics, Copilot, Analyst, PaperTrading, BotActivity
```

---

## Persistence Layers

| Duration | Technology | Usage |
|----------|------------|-------|
| Seconds–minutes | [[Redis]] | Market data, orderbook, open positions, budget counters |
| Permanent | [[DuckDB]] | Signal history, paper trades, lessons, backtest results |

---

## Service Map

| Service | Container | Port | Purpose |
|---------|-----------|------|---------|
| `redis` | redis:7 | 6379 | Data bus |
| `tradingview-mcp` | Node.js | 3000 | Chart tools for AI agents |
| `bot` | Python | 8000 | main.py + FastAPI + all feeds |
| `advisor` | Python | — | AI Advisor microservice |
| `dashboard` | Python | 8501 | Streamlit (legacy) |

React frontend: Vite dev server on port 5173 (dev) or served from `src/dashboard/static/` (prod).

---

## Links

- [[Signal Engine]] — Composite score computation
- [[Four Agent System]] — 4-agent autonomous pipeline
- [[AI Advisor]] — 3-agent human advisor pipeline
- [[AI Advisor vs Four Agents]] — Why two pipelines
- [[Redis]] — Full channel and key reference
- [[DuckDB]] — Full schema (9 tables)
- [[API Reference]] — WebSocket and HTTP endpoints
- [[Docker Infrastructure]] — Service configuration
