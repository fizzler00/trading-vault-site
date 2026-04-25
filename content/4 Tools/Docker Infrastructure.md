# Docker Infrastructure

> Reference files: `docker-compose.yml` · `Dockerfile`

---

## 5 Services

```
┌──────────────────────────────────────────┐
│            Docker Compose                │
│                                          │
│  redis           ← central data bus      │
│  tradingview-mcp ← chart tools (Node)   │
│  bot             ← main.py + FastAPI     │
│  advisor         ← AI microservice       │
│  dashboard       ← Streamlit (legacy)   │
└──────────────────────────────────────────┘
```

---

## Service Details

### redis
```yaml
image: redis:7
ports:
  - "6379:6379"
```
Central pub/sub bus and cache. See [[Redis]] for all channels and keys.

---

### tradingview-mcp
```yaml
# Node.js HTTP server
ports:
  - "3000:3000"
```
Exposes TradingView chart tools via HTTP for AI agents. Requires TradingView Desktop running with CDP on port 9222. See [[TradingView MCP]].

---

### bot (main service)
```yaml
build: .
command: python main.py --session BTC --capital 10000
ports:
  - "8000:8000"   # FastAPI + WebSocket
```

Contains:
- Signal loop (500ms cycle)
- All data feeds (Binance, Macro, News, Whale Alert)
- FastAPI server (`src/dashboard/api.py`)
- PaperTradingMonitor
- AutonomousTrader + MovementDetector
- CopilotMonitor

---

### advisor
```yaml
build: .
command: python -m src.ai.advisor
```
Independent AI microservice. Subscribes to Redis `signal:strong` → launches 3 parallel analyzers → publishes to `ai:analysis`. See [[AI Advisor]].

Running as a separate service ensures AI analysis doesn't block the signal loop.

---

### dashboard (legacy)
```yaml
build: .
command: streamlit run src/dashboard/app.py
ports:
  - "8501:8501"
```
Original Streamlit UI, mostly replaced by the React frontend. Kept for backwards compatibility.

---

## Dockerfile

```dockerfile
FROM python:3.12-slim
# Multi-stage build
# pandas-ta installed with --no-deps (avoids pip conflicts)
# Runs as non-root appuser
```

---

## Environment Variables

Create a `.env` file at the project root:

```env
BINANCE_API_KEY=...
BINANCE_API_SECRET=...
WHALE_ALERT_API_KEY=...
CRYPTOPANIC_API_KEY=...
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...
ANTHROPIC_API_KEY=...
```

The `ANTHROPIC_API_KEY` is required by both the `bot` and `advisor` services.

---

## Common Commands

```bash
# Start all services
docker compose up -d

# View bot logs
docker compose logs -f bot

# View advisor logs
docker compose logs -f advisor

# Restart only the advisor
docker compose restart advisor

# Stop everything
docker compose down

# Rebuild after code changes
docker compose build && docker compose up -d
```

---

## Links

- [[Redis]] — Service `redis`
- [[TradingView MCP]] — Service `tradingview-mcp`
- [[AI Advisor]] — Service `advisor`
- [[API Reference]] — Endpoints exposed by service `bot`
- [[Architecture Overview]] — Full service map
