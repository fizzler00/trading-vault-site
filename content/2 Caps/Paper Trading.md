# Paper Trading

> Reference files: `src/paper/trading.py` · `src/paper/monitor.py` · `src/paper/recap.py`

---

## Purpose

The paper trading system simulates real positions on detected signals without risking actual capital. It serves to:
- Validate signal quality under live market conditions
- Provide ground truth for the autonomous bot's learning loop ([[Four Agent System]] → ReflectionAgent)
- Accumulate performance data in [[DuckDB]] (`paper_trades` table)

---

## PaperTradingEngine

**File**: `src/paper/trading.py`

### Key Methods

| Method | Role |
|--------|------|
| `open_position(symbol, direction, entry, sl, tp, ...)` | Creates position in Redis + calculates size |
| `get_open_positions()` | Reads all open positions (Redis scan) |
| `close_position(position_id, exit_price, reason)` | Calculates PnL, updates capital, archives to DuckDB |
| `get_capital()` | Returns current virtual capital |
| `update_capital(delta)` | Adjusts capital after close |

### Position Sizing

```python
# Risk 1% of capital, capped at 2× capital
risk_eur       = capital × 0.01
stop_distance  = abs(entry - sl) / entry
size_eur       = risk_eur / stop_distance
size_eur       = min(size_eur, capital × 2)   # hard cap
```

### Redis Storage

| Key | Content | TTL |
|-----|---------|-----|
| `paper:position:{id}` | Full JSON of the open position | forever |
| `paper:capital` | Virtual capital as float string | forever |

---

## PaperTradingMonitor

**File**: `src/paper/monitor.py`

Subscribes to Redis `signal:strong`. For each strong signal:
1. Checks session state and rate limits (via SessionManager)
2. Applies risk threshold filter
3. Calls `PaperTradingEngine.open_position()`
4. Broadcasts via WebSocket `/ws/paper`
5. On close: triggers `TradeRecapGenerator` + `ReflectionAgent`

This monitor is a **secondary trade opener** — separate from the `AutonomousTrader` (which uses the 4-agent pipeline before opening). The monitor opens trades directly on strong signals without AI confirmation.

---

## TradeRecapGenerator

**File**: `src/paper/recap.py`

After each trade closes, generates a natural language summary via Claude API. Saved to `paper_trades.recap` in DuckDB.

---

## ReflectionAgent

**File**: `src/bot/reflection.py`

After each closed trade, extracts structured lessons:
```python
{
    "lesson_text":     "Main takeaway from this trade",
    "what_was_right":  "What the setup got right",
    "what_was_wrong":  "What the setup missed",
    "signal_to_watch": "What to monitor next time"
}
```

Stored in `bot_lessons` DuckDB table. The last N lessons are injected as context into the next autonomous scan.

---

## DuckDB Table — `paper_trades`

```sql
id               VARCHAR PRIMARY KEY,
symbol           VARCHAR,
direction        VARCHAR,       -- LONG / SHORT
entry_price      DOUBLE,
exit_price       DOUBLE,
sl               DOUBLE,
tp               DOUBLE,
size_eur         DOUBLE,
pnl_eur          DOUBLE,
pnl_pct          DOUBLE,
close_reason     VARCHAR,       -- tp_hit / sl_hit / manual / session_stop
opened_at        TIMESTAMPTZ,
closed_at        TIMESTAMPTZ,
duration_seconds INTEGER,
analysis_verdict VARCHAR,       -- viable / fragile / unfavorable (from 4-agent synthesis)
analysis_brief   TEXT,
recap            TEXT,          -- Claude post-trade natural language summary
analysis_json    TEXT           -- full 4-agent analysis JSON
```

---

## Close Reasons

| Reason | Meaning |
|--------|---------|
| `tp_hit` | Take-profit reached |
| `sl_hit` | Stop-loss triggered |
| `manual` | Manually closed from dashboard |
| `session_stop` | Session ended (drawdown hard stop) |

---

## Frontend — PaperTrading Page

`frontend/src/pages/PaperTrading.jsx`:
- Open positions: entry price, current price, unrealised PnL
- Closed trades history: entry, exit, PnL, duration, close reason
- Capital tracker in real time via WebSocket `/ws/paper`

---

## Links

- [[Risk Management]] — Sizing rules and drawdown thresholds
- [[Four Agent System]] — AI analysis that precedes autonomous trade opens
- [[DuckDB]] — Full paper_trades schema + useful queries
- [[Performance KPIs & Targets]] — Win rate, R:R, Sharpe targets
- [[API Reference]] — WebSocket `/ws/paper` format
