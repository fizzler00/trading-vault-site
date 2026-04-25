# Backtest System

> Source files: `src/backtest/` — engine.py · metrics.py · runner.py · data.py · rsi.py

---

## Purpose

The backtest system validates the RSI-based component of the strategy against historical Binance perpetual futures data. It answers: **does the RSI signal have a measurable edge over time, net of realistic costs?**

Note: the backtest currently covers the **RSI signal in isolation**, not the full composite signal engine. It serves as a baseline validation layer.

---

## Architecture

```
BacktestRunner (runner.py)
    │
    ├── fetch_klines(symbol, timeframe)     ← data.py (Binance REST, cached 24h)
    ├── fetch_funding_rates(symbol)         ← data.py
    │
    ├── run_backtest(df, rsi_fn, ...)       ← engine.py
    │       └── BacktestResult {trades, equity_curve}
    │
    ├── compute_metrics(result)             ← metrics.py
    │       └── {final_equity, cagr, sharpe, max_drawdown, trade_count, win_rate}
    │
    └── db.log_backtest_run(...)            ← DuckDB: backtest_runs table
        db.log_backtest_equity(...)         ← DuckDB: backtest_equity table
```

---

## RSI Implementations

Two RSI calculation methods are tested side by side:

| Method | Function | Behavior |
|--------|----------|----------|
| `rsi_sma` | Simple moving average of gains/losses | More reactive, more crossings |
| `rsi_wilder` | Wilder's EMA (alpha = 1/period) | Canonical RSI, less reactive, smoother |

The live `RsiMomentumFilter` uses **Wilder's method**, consistent with the backtest finding that it captures longer trends better for this strategy.

---

## Signal Logic

```
Entry LONG  : RSI crosses above entry_threshold (default 70)  → execute at next bar open
Entry SHORT : RSI crosses below exit_threshold  (default 30)  → execute at next bar open
Exit LONG   : RSI crosses below exit_threshold  → or SHORT entry fires
Exit SHORT  : RSI crosses above entry_threshold → or LONG entry fires
```

**No look-ahead bias**: all signals are shifted by 1 bar — a crossing detected on bar N is executed at the open of bar N+1.

---

## Cost Model

Each trade includes realistic costs:

```python
TAKER_FEE = 0.0005     # 0.05% per side — Binance perpetuals taker fee
SLIPPAGE  = 0.0005     # 0.05% per side — conservative slippage estimate
# Funding cost: sum of abs(funding_rate) between entry and exit timestamps
# Conservative: uses abs() regardless of direction (uniformly pessimistic)

round_trip_cost = 2 × TAKER_FEE + 2 × SLIPPAGE + abs(funding_cost)
```

Position sizing: **1% of equity per trade** (consistent with live strategy). Equity compounds.

---

## Run Matrix

The runner tests **24 base combinations** + a sensitivity sweep:

| Dimension | Values |
|-----------|--------|
| Symbols | BTCUSDT, ETHUSDT, SOLUSDT |
| Timeframes | 1m, 5m, 1h, 4h |
| RSI methods | SMA, Wilder |
| Entry threshold (base) | 70 |
| Exit threshold (base) | 30 |

**Sensitivity sweep** (BTCUSDT / 4H / Wilder only):
- Entry thresholds: 60, 65, 70, 75, 80, 85
- Exit thresholds: 15, 20, 25, 30, 35, 40
- All valid combinations (entry > exit)

Total runs: 24 base + ~30 sensitivity = ~54 runs.

---

## Metrics Computed

| Metric | Description |
|--------|-------------|
| `final_equity` | Terminal equity (start = 1.0) |
| `cagr` | Compound Annual Growth Rate |
| `sharpe` | Annualised Sharpe ratio (risk-free = 0, daily resampling × √252) |
| `max_drawdown` | Peak-to-trough drawdown (fraction, always ≤ 0) |
| `trade_count` | Total number of completed trades |
| `win_rate` | Fraction of trades with positive net PnL |

---

## Data Source

Binance Futures REST API (`/fapi/v1/klines`):
- Full available history, paginated backward (1,500 bars per request)
- Funding rates: `/fapi/v1/fundingRate` (every 8 hours)
- **Cache**: results stored in `data/backtest/{symbol}_{timeframe}.csv`, refreshed every 24h

---

## DuckDB Storage

Results are persisted in two tables (see [[DuckDB]]):

**`backtest_runs`** — one row per run:
```sql
run_id, symbol, timeframe, rsi_method, rsi_period,
entry_threshold, exit_threshold, mode,
final_equity, cagr, sharpe, max_drawdown, trade_count, win_rate,
created_at
```

**`backtest_equity`** — daily equity curve per run:
```sql
run_id, ts, equity
```

---

## How to Run

```bash
# Run all backtests (takes 5–15 minutes for 1m datasets)
python -m src.backtest.runner

# Query results
python -c "
from src.core.db import Database
db = Database()
rows = db.query('SELECT symbol, timeframe, rsi_method, sharpe, win_rate, trade_count FROM backtest_runs ORDER BY sharpe DESC LIMIT 20')
for r in rows: print(r)
"
```

---

## Known Limitations of the Backtest

1. **RSI only** — the live strategy uses a weighted composite of 4 signals. The backtest validates only the RSI component, not the full engine.
2. **No pattern detection** — bull flags, double bottoms etc. are not backtested.
3. **Static parameters** — no walk-forward optimization or out-of-sample testing.
4. **Slippage simplification** — 0.05% is an estimate; actual slippage varies with market depth and trade size.
5. **Funding direction simplified** — funding costs use abs() regardless of direction (pessimistic but not precise for short positions in positive funding environments).

---

## Links

- [[RSI Momentum Signal]] — The live RSI filter used by the autonomous bot
- [[Performance KPIs & Targets]] — Target metrics and current benchmarks
- [[DuckDB]] — backtest_runs and backtest_equity table schemas
- [[Configuration Reference]] — RSI parameters (rsi_momentum_filter section)
