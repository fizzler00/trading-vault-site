# Risk Management

> Reference files: `config/risk.yaml` · `src/risk/session_manager.py` · `src/risk/position_sizing.py`

---

## Risk Rules at a Glance

| Rule | Value |
|------|-------|
| Maximum leverage | **2×** |
| Risk per trade | **1% of capital** (max 2%) |
| Session drawdown → WARNING | **−1.5%** |
| Session drawdown → RESTRICTED | **−2.0%** |
| Session drawdown → PAUSE | **−3.0%** (mandatory 60-min pause) |
| Session drawdown → HARD STOP | **−5.0%** (session ends) |
| Max concurrent open positions | **2** |
| Max trades per hour | **10** |
| Dangerous funding rate | > +0.03% or < −0.03% |
| Abnormal BTC spread | > 0.05% |
| Abnormal ETH/SOL spread | > 0.08% |

---

## SessionManager — State Machine

**File**: `src/risk/session_manager.py`

### States (`SessionState` enum)

```
NORMAL ──(drawdown > 1.5%)──► WARNING
WARNING ──(drawdown > 2.0%)──► RESTRICTED
RESTRICTED ──(drawdown > 3.0%)──► PAUSED (60 min mandatory)
PAUSED ──(pause expires)──► WARNING
ANY ──(drawdown > 5.0%)──► STOPPED (hard stop, session over)
```

### Position Size Multipliers by State

| State | Size multiplier | Meaning |
|-------|----------------|---------|
| NORMAL | 1.0× | Full size |
| WARNING | 0.75× | −25% size |
| RESTRICTED | 0.5× | Half size |
| PAUSED | 0.0× | No new positions |
| STOPPED | 0.0× | No new positions |

### Key Methods

| Method | Role |
|--------|------|
| `record_pnl(pnl_usd)` | Updates session PnL and transitions state |
| `drawdown_pct()` | Returns current drawdown % (positive = loss) |
| `signals_allowed()` | Checks state + rate limits before allowing a signal |
| `record_trade()` | Records trade timestamp for rate limiting |
| `size_multiplier()` | Returns sizing factor based on current state |

---

## PositionSizer — Sizing Algorithm

**File**: `src/risk/position_sizing.py`

```python
# Base calculation
risk_amount    = capital × (default_risk_pct / 100)   # default: 1%
stop_distance  = ATR × atr_multiplier                  # default: ATR × 1.5
base_size      = risk_amount / stop_distance

# High volatility adjustment
if ATR > high_vol_threshold × ATR_20d_avg:             # default: 2.0×
    base_size *= high_vol_size_factor                  # default: 0.5

# Confidence scaling
if confidence < 0.65:
    base_size *= (confidence / 0.65)                   # linear scale down

# Session state multiplier
final_size = base_size × session_manager.size_multiplier()
```

### Sizing Parameters (`config/risk.yaml`)

| Parameter | Default | Notes |
|-----------|---------|-------|
| `default_risk_pct` | 1.0% | % of capital risked per trade |
| `max_risk_pct` | 2.0% | Hard ceiling |
| `atr_multiplier` | 1.5 | Stop = ATR × 1.5 |
| `high_vol_threshold` | 2.0× | ATR > 2× 20-day average triggers reduction |
| `high_vol_size_factor` | 0.5 | Cut size in half in high vol regime |

---

## Expected Risk/Reward

| Target | Minimum |
|--------|---------|
| Average R:R | 1.5:1 | 1.2:1 |
| Win rate | 55% | 50% |

At 1.5:1 R:R with 55% win rate: expected value per trade = `0.55 × 1.5 - 0.45 × 1 = +0.375` units.
At 1.2:1 R:R with 50% win rate: expected value = `0.50 × 1.2 - 0.50 × 1 = +0.10` units (breakeven range).

The **minimum acceptable** case still produces positive expectancy if win rate holds. See [[Performance KPIs & Targets]] for current benchmarks.

---

## Asset Correlations

`config/risk.yaml` defines correlated pairs:
- BTC–ETH (high correlation)
- ETH–SOL (moderate correlation)
- SOL–BTC (indirect, factor 0.5)

These are used to prevent simultaneous overexposure in correlated directions. Currently, the autonomous bot trades BTC only — correlation management matters more if multi-asset trading is enabled.

---

## Links

- [[Trading Strategy]] — Signal thresholds and component weights
- [[Paper Trading]] — How sizing rules apply to simulated trades
- [[Performance KPIs & Targets]] — Drawdown targets and win rate benchmarks
- [[Known Limitations]] — Risk limitations before going live
- [[Configuration Reference]] — Full risk.yaml parameter reference
