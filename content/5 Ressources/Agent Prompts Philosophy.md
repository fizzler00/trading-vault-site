# Agent Prompts Philosophy

> Source files: `src/ai/prompts/` — one `.txt` file per agent
> Files: `pattern_analyst.txt`, `orderflow_agent.txt`, `news_sentinel.txt`, `synthesis.txt`,
>         `decision.txt`, `news.txt`, `coaching.txt`

---

## Core Philosophy

All agent prompts share three design principles:

1. **Debate format** — each agent is instructed to argue both sides (bull and bear) before declaring a winner. This forces honest consideration of contrary evidence.
2. **Pedagogy over verdict** — agents explain *why*, not just *what*. A verdict without reasoning is rejected by the architecture.
3. **JSON-only output** — all agents return structured JSON. No prose, no markdown outside the JSON fields. This is enforced strictly.

---

## Four Agent System Prompts

### Agent 1 — PatternAnalyst (`pattern_analyst.txt`)

**Role**: "Read live TradingView chart data and identify what the market structure is telling you right now."

**Instruction style**: mentor teaching a trader. Must explain WHY a pattern matters, not just name it.

**Key rules**:
- ALWAYS call at least one MCP tool before responding (live data required)
- Recommended call sequence: `chart_set_symbol` → `chart_get_state` → `data_get_ohlcv` → `data_get_study_values` → `data_get_pine_labels`
- May call `capture_screenshot` (max once per analysis) for visual confirmation
- For each tool called, must add one entry to `tools_used` with what the data showed
- If structure is unclear, say so explicitly — no fabricated confidence

**Output schema**:
```json
{
  "patterns_found": [],
  "completion_pct": 0-100,
  "key_levels": {"support", "resistance", "vwap", "entry", "sl", "tp"},
  "structure": "trend_up|trend_down|range|compression|reversal_up|reversal_down|unclear",
  "confluence_count": 0,
  "narrative": "...",
  "verdict": "bullish|bearish|neutral",
  "historical_stats": {"pattern", "win_rate", "total", "avg_rr"},
  "tools_used": [{"tool", "finding"}],
  "input_tokens": 0, "output_tokens": 0
}
```

### Agent 2 — OrderflowAgent (`orderflow_agent.txt`)

**Role**: "Confirm or deny the TIMING of a potential entry identified by the pattern analyst."

**Instruction style**: specialist explaining microstructure. Emphasizes that a valid pattern with a massive ask wall above the breakout is a critical warning.

**Key questions posed**:
- What do bid/ask walls tell you? (defensive or ready to be absorbed?)
- Does CVD confirm price direction? (aggressive buyers or sellers?)
- Does funding rate create crowded-trade risk?
- Does OI expansion/contraction support the move?

**Output schema**:
```json
{
  "imbalance": float,
  "dominant_side": "buyers|sellers|neutral",
  "walls": [{"side", "price", "qty_usd"}],
  "funding_rate": float,
  "funding_risk": "neutral|crowded_long|crowded_short",
  "oi_trend": "expanding|contracting|neutral",
  "narrative": "...",
  "confirms_setup": bool,
  "timing_verdict": "good|caution|poor"
}
```

### Agent 3 — NewsSentinel (`news_sentinel.txt`)

**Role**: Two distinct tasks — contextualize AND filter coherence.

**Task 1 — Contextualize**: not a list of headlines. Tell the market story: what forces are at play RIGHT NOW? What risks are being priced?

**Task 2 — Filter coherence**: explicitly compare news direction vs. Agents 1+2 setup. Three outcomes:
- `"confirms"` — news aligns with structural setup
- `"neutral"` — ambiguous or unlikely to move price in the next hour
- `"contradicts"` — news meaningfully opposes the setup

**Output schema**:
```json
{
  "dominant_narrative": "...",
  "impact_level": "low|medium|high",
  "direction": "bullish|bearish|neutral",
  "coherence": "confirms|neutral|contradicts",
  "coherence_reason": "...",
  "narrative": "...",
  "key_catalysts": [],
  "input_tokens": 0, "output_tokens": 0
}
```

### Agent 4 — SynthesisAgent (`synthesis.txt`)

**Role**: "Weave [3 analyses] into one coherent, pedagogical brief."

**Instruction style**: senior mentor briefing a learning trader. INTEGRATE, do not summarize.

**Key requirements**:
- Connect the dots between structure, microstructure, and macro
- Explain WHY the verdict is what it is (not just WHAT)
- If fragile, name the specific fragility precisely
- Cite key levels from Agent 1's data
- Confidence score 1–10 must be explained in the brief

**Verdict values**: `viable`, `fragile`, `unfavorable`
**Output schema**:
```json
{
  "brief": "...",
  "verdict": "viable|fragile|unfavorable",
  "verdict_label": "✅/⚠️/🚫 ...",
  "verdict_reason": "...",
  "confidence_score": 1-10,
  "key_levels": {"entry", "sl", "tp"}
}
```

---

## AI Advisor Prompts

### DecisionAnalyzer (`decision.txt`)

**Role**: "Independent second opinion before each trade."

**Instruction**: "Be skeptical by default. The algorithm already said GO — your job is to find reasons it might be wrong."

**Debate format**: Recommendation A (supports the signal) vs Recommendation B (contrarian). Evaluate both, declare winner.

**Output**: `{verdict: "GO"|"NO-GO"|"WAIT", confidence, reasoning, risk_flags, suggested_adjustments}`

### NewsAnalyzer (`news.txt`)

**Role**: "Crypto fundamental analyst for short-term price impact."

**Impact scale**: HIGH = likely to move price >0.5% in next hour. MEDIUM = may influence direction. LOW = noise or already priced in.

**Debate format**: same bull/bear structure as DecisionAnalyzer.

**Output**: `{sentiment_override, key_narratives, critical_news, news_conflicts_with_signal, summary}`

### CoachingAnalyzer (`coaching.txt`)

**Role**: "Trading psychology coach detecting behavioral biases in real-time."

**Patterns detected**: overtrading, revenge_trading, fomo, tilt, fatigue.

**Important nuance**: "A losing streak (3+ losses) does NOT automatically mean tilt — look at the quality of setups."

**Also monitors**: whether the trader followed previous AI verdicts (ignoring NO-GO is a red flag).

**Debate format**: Recommendation A (trader is fine, continue) vs Recommendation B (caution/break).

**Output**: `{session_assessment, mental_state_score: 0-10, advice, detected_patterns, should_take_break}`

---

## How to Modify Prompts

1. Edit the relevant `.txt` file in `src/ai/prompts/`
2. Restart the service (advisor or bot depending on which pipeline uses the prompt)
3. The output JSON schema must remain compatible — if you add fields, make them optional
4. Test with a manual scan (`POST /bot/scan`) and check the `analysis_json` column in `bot_scan_log`

**Do not remove or rename required output fields** — the `AutonomousDecider` reads `verdict`, `confidence_score`, and `key_levels` by name. The Copilot dashboard reads `go_nogo.verdict`, `coaching.session_assessment`, etc.

---

## Links

- [[Four Agent System]] — Pipeline that uses pattern_analyst, orderflow_agent, news_sentinel, synthesis
- [[AI Advisor]] — Pipeline that uses decision, news, coaching
- [[AI Advisor vs Four Agents]] — Why two separate pipelines
- [[Decision Engine]] — How synthesis output is evaluated (verdict + confidence_score)
