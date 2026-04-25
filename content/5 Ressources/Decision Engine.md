# Decision Engine

> Source file: `src/bot/decision.py` — class `AutonomousDecider`

---

## Role

The `AutonomousDecider` is the final quality gate before any paper trade is opened. It sits between the `FourAgentDispatcher` output and the `PaperTradingEngine`. It does **not** check risk rules (those are in [[Risk Management]]) — it only validates that the AI analysis output meets quality criteria to be acted upon.

---

## Decision Logic — Exact Code

```python
class AutonomousDecider:
    def __init__(self, min_confidence_score: int = 7):
        self.min_confidence_score = min_confidence_score

    def should_trade(self, analysis: dict) -> tuple[bool, str]:
        # Gate 1: synthesis verdict must be "viable"
        if analysis.get("verdict") != "viable":
            return False, f"verdict is '{analysis.get('verdict')}', need 'viable'"

        # Gate 2: confidence score must meet minimum threshold
        score = analysis.get("confidence_score")
        if score is None:
            return False, "confidence_score missing from synthesis output"
        if score < self.min_confidence_score:
            return False, f"confidence_score {score} < minimum {self.min_confidence_score}"

        # Gate 3: key levels must be complete (entry, sl, tp all non-zero)
        levels = analysis.get("key_levels")
        if not levels:
            return False, "key_levels is null or missing"
        for field in ("entry", "sl", "tp"):
            if not levels.get(field):
                return False, f"key_levels.{field} missing or zero"

        return True, ""
```

---

## Three Quality Gates

### Gate 1 — Synthesis Verdict

The `SynthesisAgent` (Agent 4 in the pipeline) must return `"viable"`. The two other possible verdicts block the trade:

| Verdict | Meaning | Decision |
|---------|---------|----------|
| `"viable"` | Strong confluence across all 3 layers | ✅ Pass |
| `"fragile"` | Signal present but at least one layer is ambiguous | ❌ Block |
| `"unfavorable"` | One or more agents actively contradict the setup | ❌ Block |

### Gate 2 — Confidence Score

The `SynthesisAgent` outputs an integer confidence score from **1 to 10** reflecting cross-layer alignment. The minimum acceptable score is configurable (default: **7/10**).

- Score 8–10: Strong confluence, all agents aligned
- Score 5–7: Partial agreement, some ambiguity
- Score 1–4: Weak signal, significant contradiction

Config key: `autonomous_bot.min_confidence_score` in `config/ai.yaml`

### Gate 3 — Key Levels Completeness

The `PatternAnalyst` (Agent 1) must have identified specific price levels for:
- `entry` — the price at which to enter
- `sl` — stop-loss price
- `tp` — take-profit target

If any of these is missing or zero, the trade is blocked. This prevents trades with undefined risk parameters.

---

## Full AutonomousTrader Cycle

```
_run_cycle():
    1. _preliminary_scan()
       └─ Read market:{symbol} from Redis
       └─ Compare price vs VWAP → preliminary direction

    2. FourAgentDispatcher.dispatch(signal_ctx)
       └─ Runs all 4 agents sequentially
       └─ Returns: { verdict, confidence_score, key_levels, ... }

    3. AutonomousDecider.should_trade(analysis)
       └─ All 3 gates must pass

    4. If GO:
       └─ PaperTradingEngine.open_position(
              symbol, direction,
              entry=key_levels.entry,
              sl=key_levels.sl,
              tp=key_levels.tp
          )

    5. Log to DuckDB: bot_scan_log (including skip_reason if blocked)
    6. Broadcast via on_analysis_broadcast callback → WebSocket /ws/paper
```

Config: `autonomous_bot.interval_seconds: 180` (scan every 3 minutes)

---

## What the Decider Does NOT Check

The `AutonomousDecider` is intentionally narrow. These checks happen elsewhere:

| Check | Where |
|-------|-------|
| Max drawdown reached | `SessionManager` (before scan) |
| Rate limits (max trades/hour) | `SessionManager.signals_allowed()` |
| AI budget/cooldown | `BudgetTracker.can_analyze()` |
| Position sizing | `PositionSizer` (after decider approves) |
| Duplicate open positions | `PaperTradingEngine` |

---

## Scan Lock — Concurrency Safety

A single `asyncio.Lock` ensures only one scan runs at a time. If a scan is already in progress:
- `trigger_scan()` (manual API call) returns `False`
- The API responds with HTTP **409 Conflict**
- The `MovementDetector` trigger is ignored

---

## Links

- [[Four Agent System]] — The pipeline that produces the analysis dict
- [[Paper Trading]] — The engine that executes if the decider approves
- [[Risk Management]] — The upstream gates (SessionManager) that run before the decider
- [[Configuration Reference]] — `min_confidence_score` and `interval_seconds` parameters
