# News & Sentiment

> Reference files: `src/feeds/news_sentiment.py` · `src/analysis/sentiment.py` · `src/ai/analyzers/news.py` · `src/ai/analyzers/news_sentinel.py`

---

## Pipeline Overview

```
CryptoPanic API ──┐
RSS feeds         ├──► NewsSentimentFeed ──► Redis: sentiment:news ──► SentimentScore (20%)
Nitter mirrors    ┘                                                  └──► NewsAnalyzer (AI Advisor)
                                                                     └──► NewsSentinel (4-Agent Bot)
```

---

## News Sources

**File**: `src/feeds/news_sentiment.py` — class `NewsSentimentFeed`

| Source | Type | Focus | Poll interval |
|--------|------|-------|---------------|
| CryptoPanic | REST API | Important + BTC/ETH/SOL | Polling |
| CoinDesk | RSS | General crypto | 60s |
| CoinTelegraph | RSS | General crypto | 60s |
| TheBlock | RSS | Institutional/DeFi | 60s |
| Decrypt | RSS | General crypto | 60s |
| Nitter | Twitter mirrors | VIP accounts | Polling |

**Nitter VIP accounts (Tier 1)**: Trump, Elon Musk, Jerome Powell, BlackRock, Wu Blockchain

**Deduplication**: `_seen_ids` set prevents the same story from scoring twice.

---

## Keyword Scoring (Fast Path)

**File**: `src/analysis/sentiment.py` — class `KeywordSentimentScorer`

Selected bullish keywords:

| Keyword | Score |
|---------|-------|
| "approved" | +0.8 |
| "etf" | +0.6 |
| "adoption" | +0.7 |
| "all-time high" | +0.9 |

Selected bearish keywords:

| Keyword | Score |
|---------|-------|
| "hack" | −0.9 |
| "banned" | −0.8 |
| "crash" | −0.7 |
| "scam" | −0.8 |

---

## FinBERT Scoring (Optional Slow Path)

**File**: `src/analysis/sentiment.py` — class `FinBERTScorer`

Model: `ProsusAI/finbert` (transformers + torch)
Used as fallback or for ambiguous headlines. Optional — disabled if torch is not installed.

---

## SentimentScore — Weighted Aggregation

**File**: `src/analysis/sentiment.py` — class `SentimentScore`

### Source Weights

| Source | Weight |
|--------|--------|
| CryptoPanic | 0.35 |
| Nitter Tier 1 | 0.30 |
| RSS feeds | 0.25 |
| Nitter Tier 2 | 0.10 |

### Temporal Decay

```python
weight = exp(−age_minutes × ln(2) / half_life_minutes)
# half_life = 30 min → a 30-min-old item is worth 50% of its original weight
```

Final result: score [−1, +1] combining source trust × recency weight.

---

## NewsAnalyzer (AI Advisor)

**File**: `src/ai/analyzers/news.py` — class `NewsAnalyzer`

Part of the [[AI Advisor]] 3-agent parallel pipeline (serves the human trader).

**Task 1 — Real impact assessment**: rates each news item as HIGH (>0.5% price move expected), MEDIUM, or LOW (noise/priced-in). Goes beyond keyword matching to assess actual market implications.

**Task 2 — Signal coherence check**: compares news direction against the algorithmic signal.

| Coherence result | Output |
|-----------------|--------|
| ✅ Aligned | Sentiment confirms signal direction |
| ⚠️ Ambiguous | Mixed or neutral news |
| 🚫 Conflict | News meaningfully opposes the signal |

**Output**: `{sentiment_override, key_narratives, critical_news, news_conflicts_with_signal, summary}`

---

## NewsSentinel (4-Agent Bot)

**File**: `src/ai/analyzers/news_sentinel.py` — class `NewsSentinel`

Part of the [[Four Agent System]] sequential pipeline (serves the autonomous bot).

**Two distinct tasks:**

1. **Contextualize**: not a list of headlines — describe the current market narrative. What forces are active? What risks are being priced right now?

2. **Coherence filter**: does the news backdrop confirm, is neutral, or contradicts the setup from Agents 1 and 2?

**Outputs**:
```json
{
  "dominant_narrative": "Post-FOMC uncertainty — markets in wait mode...",
  "impact_level": "low|medium|high",
  "direction": "bullish|bearish|neutral",
  "coherence": "confirms|neutral|contradicts",
  "coherence_reason": "...",
  "key_catalysts": ["FOMC in 6h", "BTC ETF flows positive"]
}
```

---

## Impact on Decisions

The `SynthesisAgent` (Agent 4) integrates the NewsSentinel output. If coherence = `"contradicts"`, the synthesis will typically produce a "fragile" or "unfavorable" verdict, blocking the paper trade.

The sentiment score in the SignalEngine contributes 20% to the composite score. A strong conflicting news event (score −0.8) can push a borderline signal below the 0.65 threshold.

---

## Links

- [[Signal Engine]] — SentimentScore integration (20% weight)
- [[AI Advisor]] — NewsAnalyzer in the 3-agent pipeline
- [[Four Agent System]] — NewsSentinel in the 4-agent pipeline
- [[Redis]] — Channel `sentiment:news`
- [[Configuration Reference]] — Sentiment source weights and decay parameters
