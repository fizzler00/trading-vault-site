# DuckDB

> Reference file: `src/core/db.py` — class `Database`

---

## Role

DuckDB is the project's persistent analytical database. Unlike Redis (short-term cache), DuckDB stores the complete history of signals, trades, AI analyses, lessons, and backtest results.

---

## Database Class

**File**: `src/core/db.py`

| Method | Role |
|--------|------|
| `log_signal(...)` | Insert into `signals` |
| `log_trade(...)` | Insert into `session_trades` |
| `log_snapshot(...)` | Insert into `market_snapshots` |
| `log_paper_trade(...)` | Insert/update `paper_trades` |
| `get_paper_history()` | Full closed trade history |
| `get_paper_stats()` | Aggregated stats (win rate, avg PnL) |
| `log_bot_lesson(...)` | Insert into `bot_lessons` |
| `get_bot_lessons()` | Recent lessons for agent context |
| `log_bot_scan(...)` | Insert into `bot_scan_log` |
| `get_bot_scan_log()` | Scan history for dashboard |
| `log_backtest_run(...)` | Insert into `backtest_runs` |
| `log_backtest_equity(...)` | Insert equity curve into `backtest_equity` |
| `query(sql)` | Generic read-only SQL, returns `list[dict]` |

Database path: `trading_session.duckdb` (root of project)

---

## Schema — 9 Tables

### `signals`
Composite signal snapshots logged every 60s.

```sql
ts              TIMESTAMPTZ,
symbol          VARCHAR,
strategy        VARCHAR,       -- named hint (vwap_reversion, etc.)
score           DOUBLE,        -- composite score [-1, +1]
confidence      DOUBLE,
direction       VARCHAR,       -- LONG / SHORT / NEUTRAL
suggested_entry DOUBLE,
suggested_sl    DOUBLE,
suggested_tp    DOUBLE
```

### `session_trades`
Manual trade log (separate from paper trades).

```sql
ts        TIMESTAMPTZ,
symbol    VARCHAR,
direction VARCHAR,
entry     DOUBLE,
exit      DOUBLE,
pnl_pct   DOUBLE,
strategy  VARCHAR
```

### `market_snapshots`
Market state snapshot every 60s.

```sql
ts            TIMESTAMPTZ,
symbol        VARCHAR,
price         DOUBLE,
funding_rate  DOUBLE,
open_interest DOUBLE,
vwap          DOUBLE,
rsi_14        DOUBLE,
cvd_1h        DOUBLE
```

### `pattern_stats`
Historical performance per pattern — used by PatternAnalyst for win rate stats.

```sql
ts          TIMESTAMPTZ,
symbol      VARCHAR,
pattern     VARCHAR,       -- bull_flag, double_bottom, etc.
direction   VARCHAR,
won         BOOLEAN,
rr_achieved DOUBLE,        -- actual R:R achieved
timeframe   VARCHAR        -- 1m, 5m, etc.
```

### `paper_trades`
Full record of each simulated trade. See [[Paper Trading]] for detail.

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
analysis_verdict VARCHAR,       -- viable / fragile / unfavorable
analysis_brief   TEXT,
recap            TEXT,          -- Claude post-trade recap
analysis_json    TEXT           -- full 4-agent analysis JSON
```

### `bot_lessons`
Lessons extracted by `ReflectionAgent` after each closed trade.

```sql
id              VARCHAR PRIMARY KEY,
symbol          VARCHAR,
trade_id        VARCHAR,
created_at      TIMESTAMPTZ,
direction       VARCHAR,
close_reason    VARCHAR,
pnl_pct         DOUBLE,
verdict         VARCHAR,
confidence_score INTEGER,
lesson_text     TEXT,
what_was_right  TEXT,
what_was_wrong  TEXT,
signal_to_watch TEXT
```

### `bot_scan_log`
One row per autonomous scan cycle.

```sql
id                 VARCHAR PRIMARY KEY,
symbol             VARCHAR,
scanned_at         TIMESTAMPTZ,
preliminary_signal BOOLEAN,   -- RSI filter passed?
analysis_run       BOOLEAN,   -- 4-agent pipeline launched?
verdict            VARCHAR,   -- viable / fragile / unfavorable
confidence_score   INTEGER,
skip_reason        TEXT,      -- why trade was not opened
trade_id           VARCHAR,   -- paper trade ID if opened
analysis_json      TEXT       -- full synthesis output
```

### `backtest_runs`
One row per backtest configuration run.

```sql
run_id          VARCHAR PRIMARY KEY,
symbol          VARCHAR,
timeframe       VARCHAR,
rsi_method      VARCHAR,       -- sma / wilder
rsi_period      INTEGER,
entry_threshold DOUBLE,
exit_threshold  DOUBLE,
mode            VARCHAR,       -- long_short / long_only
final_equity    DOUBLE,
cagr            DOUBLE,
sharpe          DOUBLE,
max_drawdown    DOUBLE,
trade_count     INTEGER,
win_rate        DOUBLE,
created_at      TIMESTAMPTZ
```

### `backtest_equity`
Daily equity curve for each backtest run.

```sql
run_id   VARCHAR,
ts       TIMESTAMPTZ,
equity   DOUBLE
```

---

## Useful Queries

```sql
-- Paper trading performance summary
SELECT
    COUNT(*) trades,
    ROUND(AVG(CASE WHEN pnl_pct > 0 THEN 1 ELSE 0 END), 3) win_rate,
    ROUND(AVG(pnl_pct), 4) avg_pnl_pct,
    ROUND(SUM(pnl_eur), 2) total_pnl_eur
FROM paper_trades WHERE closed_at IS NOT NULL;

-- Best patterns
SELECT pattern, COUNT(*) trades, AVG(won::INT) win_rate, AVG(rr_achieved) avg_rr
FROM pattern_stats GROUP BY pattern ORDER BY win_rate DESC;

-- Best backtest configurations
SELECT symbol, timeframe, rsi_method, sharpe, win_rate, trade_count
FROM backtest_runs ORDER BY sharpe DESC LIMIT 10;

-- Scan funnel: total scans → viable → trades opened
SELECT
    COUNT(*) total_scans,
    COUNT(*) FILTER (WHERE verdict = 'viable') viable,
    COUNT(*) FILTER (WHERE trade_id IS NOT NULL) traded
FROM bot_scan_log;
```

---

## Links

- [[Paper Trading]] — paper_trades table detail
- [[Backtest System]] — backtest_runs and backtest_equity tables
- [[Four Agent System]] — bot_scan_log and bot_lessons usage
- [[Architecture Overview]] — DuckDB position in data persistence layer
- [[Redis]] — Contrast: Redis = short-term cache, DuckDB = long-term history
