# Performance KPIs & Targets

> Reference files: `src/core/db.py` (tables) · `src/backtest/metrics.py` (definitions)

---

## What We Optimize For

This is a **scalping strategy** with the following priorities, in order:

1. **Capital preservation** — never blow up a session
2. **Consistency** — a steady, small edge repeated many times
3. **Risk-adjusted returns** — Sharpe ratio matters more than raw return

Raw win rate alone is meaningless without knowing the average R:R per trade.

---

## Target Metrics

### Live Session (Paper Trading)

| Metric | Target | Minimum Acceptable |
|--------|--------|--------------------|
| Win rate | ≥ 55% | ≥ 50% |
| Average R:R (winners/losers) | ≥ 1.5:1 | ≥ 1.2:1 |
| Session PnL (net of costs) | > 0 on avg | Break-even |
| Max session drawdown | < 2% | < 3% (hard stop at −5%) |
| Trades per session | 3–5 | 1–10 |
| AI analysis → paper trade rate | 30–50% | > 10% |

### Backtest (RSI Component, 1h–4h)

| Metric | Target | Notes |
|--------|--------|-------|
| Sharpe ratio | ≥ 0.8 | Annualised, daily resampling |
| CAGR | ≥ 10% | Net of realistic costs |
| Max drawdown | ≤ −20% | As fraction of equity |
| Win rate | ≥ 50% | With R:R ≥ 1.5 |
| Trade count (4H) | ≥ 50 trades | Statistical significance |

---

## Metrics Currently Tracked in DuckDB

### From `paper_trades` table

```sql
-- Win rate
SELECT
    COUNT(*) FILTER (WHERE pnl_pct > 0)::FLOAT / COUNT(*) AS win_rate,
    AVG(pnl_pct) AS avg_pnl_pct,
    AVG(pnl_eur) AS avg_pnl_eur,
    SUM(pnl_eur) AS total_pnl_eur,
    AVG(duration_seconds) / 60 AS avg_duration_min
FROM paper_trades
WHERE closed_at IS NOT NULL;

-- Average R:R (ratio of avg winner to avg loser size)
SELECT
    AVG(pnl_pct) FILTER (WHERE pnl_pct > 0) AS avg_winner,
    ABS(AVG(pnl_pct) FILTER (WHERE pnl_pct < 0)) AS avg_loser
FROM paper_trades WHERE closed_at IS NOT NULL;

-- Close reason breakdown
SELECT close_reason, COUNT(*), AVG(pnl_pct)
FROM paper_trades WHERE closed_at IS NOT NULL
GROUP BY close_reason;
```

### From `pattern_stats` table

```sql
-- Win rate by pattern
SELECT pattern, COUNT(*) AS trades,
    AVG(won::INT) AS win_rate,
    AVG(rr_achieved) AS avg_rr
FROM pattern_stats
GROUP BY pattern ORDER BY win_rate DESC;
```

### From `bot_scan_log` table

```sql
-- Conversion: scans → viable setups → trades opened
SELECT
    COUNT(*) AS total_scans,
    COUNT(*) FILTER (WHERE verdict = 'viable') AS viable,
    COUNT(*) FILTER (WHERE trade_id IS NOT NULL) AS trades_opened
FROM bot_scan_log;
```

### From `backtest_runs` table

```sql
-- Best configurations by Sharpe
SELECT symbol, timeframe, rsi_method, entry_threshold, exit_threshold,
       sharpe, win_rate, trade_count, max_drawdown
FROM backtest_runs ORDER BY sharpe DESC LIMIT 10;
```

---

## Benchmark Context

For reference, typical scalping strategy benchmarks on crypto perpetuals:

| Reference | Sharpe | Win Rate | Notes |
|-----------|--------|----------|-------|
| Random entry, 1:1 R:R | ~0.0 | ~50% | Baseline |
| Decent retail algo | 0.5–1.0 | 52–58% | After costs |
| Strong quant strategy | 1.0–2.0 | 55–65% | Competitive |
| Elite HFT (not comparable) | >3.0 | n/a | Different market |

A Sharpe of 0.8+ with realistic costs on crypto perps is a meaningful edge.

---

## Red Flags

These signals indicate the strategy is not working:

| Signal | Threshold | Action |
|--------|-----------|--------|
| Win rate drops below | 45% over 20 trades | Review signal weights |
| Average R:R below | 1.0 | Review TP/SL placement |
| AI verdict = "viable" but trade loses | > 70% of time | Review agent prompts |
| Scan → trade conversion below | 10% | Check if thresholds are too strict |
| Session drawdown hits | −5% | Hard stop, review before next session |
| 3+ consecutive losses | — | Review recent trade setups manually |

---

## How to Interpret AI Confidence Score

The `SynthesisAgent` outputs a confidence score from 1–10:

| Score | Interpretation | Expected win rate (hypothesis) |
|-------|----------------|-------------------------------|
| 9–10 | All 3 layers fully aligned, clear structure | ~65–70% |
| 7–8 | Strong setup, minor ambiguity in one layer | ~55–65% |
| 5–6 | Fragile — blocked by decider (< 7 threshold) | N/A |
| 1–4 | Weak — blocked | N/A |

Track actual win rate by confidence score bucket once you have 50+ trades.

---

## Links

- [[Backtest System]] — RSI component validation
- [[Risk Management]] — Drawdown thresholds and session states
- [[Paper Trading]] — Trade data source
- [[DuckDB]] — All table schemas for querying
