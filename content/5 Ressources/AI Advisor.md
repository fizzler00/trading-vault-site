# AI Advisor

> Reference files: `src/ai/advisor.py` · `src/ai/copilot_monitor.py`
> Analyzers: `src/ai/analyzers/decision.py` · `src/ai/analyzers/news.py` · `src/ai/analyzers/coaching.py`

---

## Role

The AI Advisor is an independent microservice that analyzes each strong signal via **3 parallel Claude agents**. It serves the **human trader** watching the Copilot dashboard. It is distinct from the [[Four Agent System]] (4 sequential agents for the autonomous bot).

See [[AI Advisor vs Four Agents]] for full comparison.

---

## Pipeline

```
Redis: signal:strong (|score| ≥ 0.75)
        │
        ▼
AdvisorDispatcher    src/ai/advisor.py
        │
   (3 in parallel, 10s timeout each)
        │
   ├── DecisionAnalyzer  → GO/NO-GO + confidence + risk flags
   ├── NewsAnalyzer       → sentiment override + conflict detection
   └── CoachingAnalyzer  → session psychology + break recommendation
        │
        ▼
Redis: ai:analysis → WebSocket /ws/analysis → Copilot dashboard page
Telegram notification (condensed summary)
```

---

## DecisionAnalyzer

**File**: `src/ai/analyzers/decision.py`
**Model**: claude-opus-4-6

Role: independent second opinion before any trade. Debates the signal from both bull and bear perspectives, then declares a winner.

"Be skeptical by default. The algorithm already said GO — your job is to find reasons it might be wrong."

**Output**:
```json
{
  "verdict": "GO" | "NO-GO" | "WAIT",
  "confidence": 0–100,
  "reasoning": "...",
  "risk_flags": ["funding_rate_high", "low_liquidity", ...],
  "suggested_adjustments": {...}
}
```

---

## NewsAnalyzer

**File**: `src/ai/analyzers/news.py`
**Model**: claude-sonnet-4-6

Role: assesses real short-term market impact of current news (not just sentiment scoring). May override the algorithmic sentiment score if context warrants it.

Impact scale: HIGH (>0.5% move expected in next hour), MEDIUM, LOW (noise).

**Output**:
```json
{
  "sentiment_override": "bullish" | "bearish" | "neutral",
  "key_narratives": ["ETF inflows", "FOMC tomorrow"],
  "critical_news": [...],
  "news_conflicts_with_signal": true | false,
  "summary": "..."
}
```

---

## CoachingAnalyzer

**File**: `src/ai/analyzers/coaching.py`
**Model**: claude-opus-4-6

Role: monitors the trader's psychological state and session behavior in real time.

**Patterns detected**: overtrading, revenge_trading, fomo, tilt, fatigue

Key rules baked into the prompt:
- A losing streak of 3+ trades does NOT automatically equal tilt — evaluate setup quality
- Ignoring a previous NO-GO verdict is a red flag
- Session duration > 3 hours triggers fatigue check

**Output**:
```json
{
  "session_assessment": "GOOD" | "CAUTION" | "BAD",
  "mental_state_score": 0–10,
  "advice": "...",
  "detected_patterns": ["overtrading"],
  "should_take_break": true | false
}
```

---

## AdvisorDispatcher

**File**: `src/ai/advisor.py`

Pre-dispatch checks (both must pass):
1. `BudgetTracker.can_analyze(symbol)` — per-symbol cooldown (60s) + daily cap (50 analyses)
2. Monthly budget not exceeded

If blocked → returns `None`, logs skip.

After dispatch:
- Total token usage recorded across all 3 analyzers
- `should_alert_budget()` check → Telegram alert if > 80% budget used

---

## CopilotMonitor

**File**: `src/ai/copilot_monitor.py`

State machine that manages multi-symbol advisor state:
- Per-symbol cooldown tracking
- Stores most recent analysis result per symbol
- Broadcasts updates via `on_update()` callback

---

## Telegram Notification Format

```
🤖 AI Advisor — BTCUSDT

✅ GO (78%) — Price above VWAP with CVD confirmation...
📰 Sentiment: +0.42 — ETF inflows positive, no conflicting news
🧠 Session: GOOD — Discipline maintained, 2 winners in a row
```

---

## Frontend — Copilot Page

`frontend/src/pages/Copilot.jsx`:
- GO/NO-GO verdict with confidence progress bar
- News summary + key narratives
- Mental state score + session assessment
- Per-symbol tabbed view

---

## Links

- [[AI Advisor vs Four Agents]] — Full comparison with 4-agent pipeline
- [[AI Budget System]] — Budget tracking and limits
- [[News & Sentiment]] — Data source for NewsAnalyzer
- [[Agent Prompts Philosophy]] — How each analyzer is instructed
- [[API Reference]] — WebSocket `/ws/analysis`
