# AI Budget System

> Reference file: `src/ai/budget.py` — class `BudgetTracker`

---

## Role

Protects against over-consumption of the Claude API. Enforces per-symbol cooldowns, daily analysis caps, and a monthly EUR budget ceiling.

---

## BudgetTracker

### Key Methods

| Method | Role |
|--------|------|
| `can_analyze(symbol)` | Checks cooldown + daily cap before allowing a new analysis |
| `record_usage(symbol, input_tokens, output_tokens, model)` | Updates Redis counters |
| `budget_remaining_pct()` | Returns % of monthly budget remaining |
| `should_alert_budget()` | Returns True when below the alert threshold |

---

## Limits (`config/ai.yaml`)

| Parameter | Default | Role |
|-----------|---------|------|
| `cooldown_seconds` | 60 | Min gap between analyses of the same symbol |
| `max_analyses_per_day` | 50 | Daily cap across all symbols |
| `monthly_budget_eur` | 20 | Hard monthly spending ceiling |
| `budget_alert_pct` | 80 | Alert Telegram when 80% of budget consumed |

---

## Model Cost Reference (2026)

| Model | Input / 1M tokens | Output / 1M tokens | Used for |
|-------|------------------|--------------------|---------|
| claude-opus-4-6 | ~€15 | ~€75 | Decision, Coaching (Advisor) · Synthesis (4-agent) |
| claude-sonnet-4-6 | ~€3 | ~€15 | News (Advisor) · PatternAnalyst, NewsSentinel (4-agent) |
| claude-haiku-4-5 | ~€0.80 | ~€4 | OrderflowAgent (4-agent) · CopilotMonitor |

### Estimated cost per 4-agent scan

| Agent | Model | Est. input tokens | Est. cost |
|-------|-------|------------------|----------|
| PatternAnalyst | Sonnet | 2,000–5,000 | €0.01–0.02 |
| OrderflowAgent | Haiku | 500–1,500 | €0.001–0.002 |
| NewsSentinel | Sonnet | 1,000–2,000 | €0.005–0.01 |
| SynthesisAgent | Opus | 3,000–6,000 | €0.05–0.15 |
| **Total** | | | **~€0.07–0.18/scan** |

At 180s scan interval over an 8h session: ~160 scans → **€11–29/session**. The default monthly cap of €20 EUR would be hit in 1–2 sessions of continuous running. **Adjust `monthly_budget_eur` before extended use.**

---

## Redis Keys

| Key | Content | TTL |
|-----|---------|-----|
| `ai:last:{symbol}` | Timestamp of last analysis | `cooldown_seconds` |
| `ai:budget:daily` | `{date, count}` | 86400s |
| `ai:budget:monthly` | `{month, total_eur}` | forever |

---

## Integration in Both Pipelines

**AI Advisor** (`src/ai/advisor.py`):
```python
if not budget_tracker.can_analyze(symbol):
    return None  # skip analysis
# ... dispatch ...
budget_tracker.record_usage(symbol, input_tokens, output_tokens, model)
if budget_tracker.should_alert_budget():
    notify_telegram(f"⚠️ AI Budget Alert — {pct:.0f}% remaining")
```

**AutonomousTrader** also checks the budget via `BudgetTracker.can_analyze()` before launching the 4-agent pipeline.

---

## Links

- [[AI Advisor]] — Primary budget consumer
- [[Four Agent System]] — Secondary budget consumer
- [[Redis]] — Budget storage keys
- [[Configuration Reference]] — ai_advisor.limits section
