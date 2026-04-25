# AI Advisor vs. Four Agent System

> Two separate AI pipelines. Different triggers, different purposes, different outputs.

---

## Why Two Pipelines?

The system has two distinct AI analysis pipelines that look similar at first glance. They were built for different use cases and operate independently:

- **AI Advisor** — serves the **human trader** watching the dashboard
- **Four Agent System** — serves the **autonomous bot** deciding whether to paper trade

They run at different times, use different agent roles, and produce different outputs.

---

## Side-by-Side Comparison

| Dimension | AI Advisor | Four Agent System |
|-----------|-----------|------------------|
| **Source file** | `src/ai/advisor.py` | `src/ai/four_agent_dispatcher.py` |
| **Agents** | 3 in **parallel** | 4 in **sequential** |
| **Trigger** | `signal:strong` Redis channel (score ≥ 0.75) | `AutonomousTrader` cycle (every 180s, or movement spike, or manual) |
| **Primary audience** | Human trader (dashboard) | Autonomous bot (decision engine) |
| **Output destination** | `ai:analysis` Redis → Copilot page | `AutonomousDecider.should_trade()` → paper trade |
| **Verdict format** | `GO / NO-GO` (advisory) | `viable / fragile / unfavorable` (binding) |
| **Blocks a trade?** | No — advisory only | Yes — binding gate |
| **Uses TradingView MCP?** | Optional (Decision agent) | Yes — PatternAnalyst always calls MCP |
| **Coaching layer** | Yes (3rd agent) | No |
| **Parallel execution** | All 3 run at once | Sequential: each agent reads previous results |

---

## AI Advisor — Three Parallel Agents

Triggered automatically whenever `signal:strong` is published (|score| ≥ 0.75).

```
DecisionAnalyzer  ──┐
NewsAnalyzer      ──┼── (parallel, 10s timeout each)
CoachingAnalyzer  ──┘
        │
        ▼
Aggregated result → Redis: ai:analysis → Copilot dashboard
```

### DecisionAnalyzer
- Model: claude-opus-4-6
- Role: independent GO/NO-GO verdict + risk flags
- Debates the signal from both bull and bear perspectives
- Output: `{verdict, confidence, reasoning, risk_flags, suggested_adjustments}`

### NewsAnalyzer
- Model: claude-sonnet-4-6
- Role: contextual news impact assessment for THIS asset
- Overrides the keyword-based sentiment score if context changes it
- Output: `{sentiment_override, key_narratives, critical_news, news_conflicts_with_signal}`

### CoachingAnalyzer
- Model: claude-opus-4-6
- Role: session psychology — detects overtrading, FOMO, revenge trading, tilt
- Monitors whether the trader is following AI verdicts
- Output: `{session_assessment, mental_state_score, advice, should_take_break}`

---

## Four Agent System — Sequential Pipeline

Triggered by the `AutonomousTrader` on its own schedule (not signal-driven).

```
PatternAnalyst (Agent 1)
    → reads TradingView live chart via MCP
    → outputs: patterns, key_levels, verdict, historical_stats

        │ (results passed to next agent)
        ▼

OrderflowAgent (Agent 2)
    → reads Redis: orderbook, CVD, funding, OI
    → confirms or denies TIMING of the setup from Agent 1
    → outputs: confirms_setup, timing_verdict, walls, narrative

        │ (results passed to next agent)
        ▼

NewsSentinel (Agent 3)
    → reads Redis: sentiment:news
    → contextualizes current macro/news backdrop
    → checks coherence: does news confirm or contradict Agents 1+2?
    → outputs: coherence, dominant_narrative, impact_level

        │ (all 3 results passed)
        ▼

SynthesisAgent (Agent 4)
    → integrates all 3 analyses into a unified narrative brief
    → outputs: verdict (viable/fragile/unfavorable), confidence_score (1-10), key_levels
```

The `AutonomousDecider` then evaluates: verdict = "viable" AND confidence_score ≥ 7 AND key_levels complete → open paper trade.

---

## Can Both Fire at the Same Time?

Yes. They run independently and there is no coordination between them. If a signal fires and the autonomous bot also happens to be scanning, both pipelines run in parallel. Their results are separate and go to different destinations.

---

## Decision Flow Summary

```
CompositeSignal computed (every 500ms)
        │
    |score| ≥ 0.75?
        │
        ├── YES → publish signal:strong
        │             │
        │             ├── AI Advisor subscribes → 3 parallel agents → Copilot page
        │             │
        │             └── (AutonomousTrader also monitors this, but runs on its own timer)
        │
        └── NO  → log to DuckDB, broadcast to dashboard

AutonomousTrader timer fires (every 180s) OR MovementDetector spike
        │
        ├── preliminary scan (Redis market:{symbol})
        │
        └── FourAgentDispatcher → 4 sequential agents → AutonomousDecider → paper trade?
```

---

## Links

- [[AI Advisor]] — Full documentation of the 3-agent pipeline
- [[Four Agent System]] — Full documentation of the 4-agent pipeline
- [[Decision Engine]] — The quality gate that uses 4-agent output
- [[Agent Prompts Philosophy]] — How each agent is instructed
