# Four Agent System

> Reference files: `src/ai/four_agent_dispatcher.py` · `src/bot/autonomous_trader.py`
> Prompts: `src/ai/prompts/` (pattern_analyst.txt, orderflow_agent.txt, news_sentinel.txt, synthesis.txt)

---

## Role

The four-agent pipeline is the **autonomous bot's analysis engine**. It is triggered by the `AutonomousTrader` and runs agents sequentially — each agent receives the outputs of all previous agents, enabling progressive refinement of the analysis.

Compare to [[AI Advisor]] (3 agents in parallel) — see [[AI Advisor vs Four Agents]] for full comparison.

---

## Pipeline Flow

```
Signal context (from AutonomousTrader)
        │
        ▼
FourAgentDispatcher   src/ai/four_agent_dispatcher.py
        │
        ├── Agent 1: PatternAnalyst    → chart structure + key levels
        │                   │
        ├── Agent 2: OrderflowAgent    ← receives Agent 1 output
        │                   │
        ├── Agent 3: NewsSentinel      ← receives Agents 1+2 output
        │                   │
        └── Agent 4: SynthesisAgent   ← receives all 3 outputs
                            │
                            ▼
              {verdict, confidence_score, key_levels, brief}
                            │
                            ▼
              AutonomousDecider.should_trade()
                            │
                        GO? → PaperTradingEngine
```

---

## Agent 1 — PatternAnalyst

**File**: `src/ai/analyzers/pattern_analyst.py`
**Model**: claude-sonnet-4-6

**Tools used**:
- TradingView MCP: `chart_set_symbol`, `chart_get_state`, `data_get_ohlcv`, `data_get_study_values`, `data_get_pine_labels`
- `capture_screenshot` (at most once per analysis, for visual confirmation)
- [[DuckDB]]: historical stats for the detected pattern (`pattern_stats` table)

**Analysis produces**:
- Active patterns identified (see [[Pattern Library]])
- Market structure (trend, compression, reversal)
- Key price levels: support, resistance, VWAP, entry, SL, TP
- Confluence count (how many indicators agree)
- Historical win rate for this pattern on this asset

**Output**:
```json
{
  "patterns_found": ["Bull Flag"],
  "completion_pct": 80,
  "key_levels": {"entry": 94100, "sl": 93600, "tp": 95200},
  "structure": "compression",
  "confluence_count": 3,
  "verdict": "bullish",
  "historical_stats": {"win_rate": 0.64, "total": 12, "avg_rr": 1.8},
  "tools_used": [{"tool": "chart_get_state", "finding": "..."}]
}
```

---

## Agent 2 — OrderflowAgent

**File**: `src/ai/analyzers/orderflow_agent.py`
**Model**: claude-haiku-4-5-20251001 (fast, structured data)

**Data read**:
- Redis `ob:{symbol}` — order book snapshot
- CVD of recent trades
- Funding rate
- Open interest

**Core question**: "Is **right now** the right timing for the entry identified by Agent 1?"

A perfect bull flag with a $1.2M ask wall just above the breakout = poor timing.

**Output**:
```json
{
  "imbalance": 0.35,
  "dominant_side": "buyers",
  "walls": [{"side": "ask", "price": 95000, "qty_usd": 1200000}],
  "funding_risk": "neutral",
  "oi_trend": "expanding",
  "confirms_setup": true,
  "timing_verdict": "good|caution|poor"
}
```

---

## Agent 3 — NewsSentinel

**File**: `src/ai/analyzers/news_sentinel.py`
**Model**: claude-sonnet-4-6

**Data read**: Redis `sentiment:news` + outputs from Agents 1 and 2

**Two tasks** (both required):
1. **Contextualize**: describe the current news narrative as a market story, not a list of headlines
2. **Coherence filter**: does the news direction confirm or contradict the setup from Agents 1+2?

**Coherence outcomes**:
- `"confirms"` — news aligns with the structural setup
- `"neutral"` — ambiguous or short-term irrelevant
- `"contradicts"` — news meaningfully opposes the setup

**Output**: `{coherence, dominant_narrative, impact_level, direction, key_catalysts}`

---

## Agent 4 — SynthesisAgent

**File**: `src/ai/analyzers/synthesis.py`
**Model**: claude-opus-4-6 (most capable, most expensive)

Receives all three previous outputs. **Integrates** (does not summarize) into a single pedagogical brief.

**Key behaviors**:
- Connects structure + microstructure + macro into one narrative
- Names the specific fragility if the setup is fragile
- Cites key levels from Agent 1 for entry/SL/TP
- Assigns confidence score 1–10 and explains it in the brief

**Verdict definitions**:

| Verdict | Condition |
|---------|-----------|
| `viable` | Strong confluence across all 3 layers, well-defined risk |
| `fragile` | Signal present but at least one layer ambiguous or contradictory |
| `unfavorable` | One or more agents actively invalidate the setup |

**Output**:
```json
{
  "brief": "...",
  "verdict": "viable",
  "verdict_label": "✅ Setup viable",
  "confidence_score": 8,
  "key_levels": {"entry": 94100, "sl": 93600, "tp": 95200}
}
```

---

## AutonomousTrader — Full Scan Cycle

**File**: `src/bot/autonomous_trader.py`

```
_run_cycle():
  1. _preliminary_scan()
     ├─ Fetch recent candles from Binance
     └─ RsiMomentumFilter.check(candles) → active?
           └─ inactive → skip, log "rsi_filter_inactive"

  2. FourAgentDispatcher.dispatch(signal_ctx)
     └─ Sequential 4-agent pipeline

  3. AutonomousDecider.should_trade(analysis)
     ├─ verdict != "viable" → skip
     ├─ confidence_score < 7 → skip
     └─ key_levels incomplete → skip

  4. If GO:
     └─ PaperTradingEngine.open_position(...)

  5. Log to DuckDB: bot_scan_log
  6. Broadcast via WebSocket callback
```

**Scan interval**: 180 seconds (configurable: `autonomous_bot.interval_seconds`)
**Minimum confidence to trade**: 7/10 (configurable: `autonomous_bot.min_confidence_score`)
**Lessons context**: last 5 bot lessons are injected into agent context (`autonomous_bot.lessons_context_count`)

---

## ReflectionAgent

**File**: `src/bot/reflection.py`

After each paper trade closes, the `ReflectionAgent` extracts lessons:
```python
reflect(trade) → {
    "lesson_text": str,
    "what_was_right": str,
    "what_was_wrong": str,
    "signal_to_watch": str
}
```

Stored in DuckDB table `bot_lessons`. The next scan loads the most recent N lessons as context, creating a lightweight learning loop.

---

## Links

- [[AI Advisor vs Four Agents]] — Comparison with the parallel 3-agent Advisor pipeline
- [[Decision Engine]] — The quality gate that evaluates synthesis output
- [[Pattern Library]] — Patterns detected by Agent 1
- [[Orderflow Analysis]] — Data used by Agent 2
- [[News & Sentiment]] — Data used by Agent 3
- [[Paper Trading]] — Destination of GO trades
- [[RSI Momentum Signal]] — Pre-scan filter before agents run
- [[Agent Prompts Philosophy]] — How each agent is instructed
- [[DuckDB]] — bot_scan_log, bot_lessons, pattern_stats tables
