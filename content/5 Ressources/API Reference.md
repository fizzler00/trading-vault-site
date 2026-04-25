# API Reference

> Reference file: `src/dashboard/api.py`
> Frontend WebSocket hook: `frontend/src/hooks/useWebSocket.jsx`

---

## FastAPI Service — Port 8000

### HTTP Endpoints

| Method | Path | Role |
|--------|------|------|
| `GET` | `/health` | Health check |
| `POST` | `/session/start` | Start the signal loop |
| `POST` | `/session/stop` | Stop the signal loop |
| `GET` | `/metrics/{symbol}` | Historical metrics from DuckDB |
| `POST` | `/bot/scan` | Trigger an immediate autonomous scan |

**`POST /bot/scan`** returns:
- `200` with scan result if scan completed
- `409` if a scan is already running (lock contention)
- `503` if bot not initialized

### WebSocket Endpoints

| Path | Content | Source |
|------|---------|--------|
| `/ws/signals` | CompositeSignal + market data | SignalEngine (500ms) |
| `/ws/analysis` | AI Advisor results | AdvisorDispatcher |
| `/ws/paper` | Paper trade events + capital | PaperTradingEngine |

---

## WebSocket Message Formats

### `/ws/signals`

```json
{
  "symbol": "BTCUSDT",
  "score": 0.78,
  "direction": "LONG",
  "confidence": 0.82,
  "strategy": "vwap_reversion",
  "is_strong": true,
  "component_scores": {
    "technical": 0.65,
    "orderflow": 0.85,
    "sentiment": 0.40,
    "macro": 0.30
  },
  "price": 94500.0,
  "vwap": 93800.0,
  "funding_rate": 0.0012,
  "suggested_entry": 94500.0,
  "suggested_sl": 93200.0,
  "suggested_tp": 96500.0
}
```

### `/ws/analysis`

```json
{
  "symbol": "BTCUSDT",
  "go_nogo": {
    "verdict": "GO",
    "confidence": 78,
    "reasoning": "...",
    "risk_flags": []
  },
  "news_analysis": {
    "sentiment_override": "bullish",
    "summary": "...",
    "key_narratives": ["ETF inflows positive"],
    "news_conflicts_with_signal": false
  },
  "coaching": {
    "session_assessment": "GOOD",
    "mental_state_score": 8,
    "advice": "...",
    "should_take_break": false
  }
}
```

### `/ws/paper`

```json
{
  "type": "position_opened" | "position_closed" | "capital_update",
  "position": {
    "id": "...",
    "symbol": "BTCUSDT",
    "direction": "LONG",
    "entry_price": 94100,
    "sl": 93600,
    "tp": 95400,
    "size_eur": 450
  },
  "capital": 10000.0
}
```

---

## Lifespan Initialization

On startup, `api.py` initializes all services in sequence:

```python
# src/dashboard/api.py — lifespan()
CopilotMonitor        # AI Advisor state machine
PaperTradingMonitor   # Auto-opens trades on strong signals
AutonomousTrader      # 4-agent scan loop
TradeRecapGenerator   # Claude summaries post-trade
ReflectionAgent       # Lesson extraction
```

`AutonomousTrader` is stored in `app.state.bot_trader` for access via `POST /bot/scan`.
Graceful shutdown cancels all background tasks.

---

## Frontend WebSocket Hook

**File**: `frontend/src/hooks/useWebSocket.jsx`

Features:
- Auto-reconnect with exponential backoff
- React Context provider — all pages share one connection per channel
- 3 simultaneous WebSocket connections (signals, analysis, paper)

---

## Vite Proxy (Development)

**File**: `frontend/vite.config.js`

```javascript
proxy: {
  '/ws':      { target: 'ws://localhost:8000',   ws: true },
  '/api':     { target: 'http://localhost:8000' },
  '/session': { target: 'http://localhost:8000' },
  '/metrics': { target: 'http://localhost:8000' },
  '/bot':     { target: 'http://localhost:8000' }
}
```

---

## Links

- [[Architecture Overview]] — API in the full system flow
- [[Docker Infrastructure]] — Bot service configuration (port 8000)
- [[AI Advisor]] — Source of `/ws/analysis` messages
- [[Paper Trading]] — Source of `/ws/paper` messages
- [[Movement Detector]] — What `POST /bot/scan` triggers
