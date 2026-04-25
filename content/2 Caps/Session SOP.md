# Session SOP — Standard Operating Procedure

> Step-by-step guide for starting, monitoring, and closing a trading session with the bot.

---

## Before You Start

### Pre-session Checklist

- [ ] TradingView Desktop is open and logged in (required for PatternAnalyst MCP tools)
- [ ] BTC/USDT perpetual chart is active on TradingView (correct symbol for CDP capture)
- [ ] Verify CDP is accessible: run `tv_health_check` from Claude Code or check `http://localhost:9222`
- [ ] Redis is running: `docker compose ps` → redis should be `Up`
- [ ] Review yesterday's paper trade recap in the BotActivity page — any lessons to load?
- [ ] Check macro context: DXY, VIX, SPX — is the risk environment favorable?
- [ ] Check BTC funding rate — if |rate| > 0.03%, note it (crowded trade risk)

### Capital Configuration

Default starting capital: **10,000 EUR (virtual)**. To change:
```bash
python main.py --session BTC --capital 5000
```

---

## Starting a Session

### Option A — Full Docker Stack (recommended)

```bash
docker compose up -d
# Wait ~10 seconds for services to start

# Verify all services are healthy
docker compose ps

# Check bot logs
docker compose logs -f bot
```

### Option B — Local Development

```bash
# Terminal 1: Redis
docker compose up redis -d

# Terminal 2: Bot (signal loop + API)
python main.py --session BTC --capital 10000

# Terminal 3: React dashboard
cd frontend && npm run dev

# Browser: http://localhost:5173
```

---

## During the Session

### What to Monitor

**Dashboard pages:**

| Page | What to check |
|------|--------------|
| **MainTradingView** | Live signal score gauge, candlestick chart, orderbook heatmap |
| **BotActivity** | Active scan log, last scan results, current verdict |
| **Copilot** | AI Advisor verdicts (GO/NO-GO), news sentiment, coaching assessment |
| **PaperTrading** | Open positions (entry, current PnL), closed trades |
| **SessionAnalytics** | Rolling PnL, drawdown chart, win rate |

### Key Signals to Watch

- **Score gauge crosses ±0.65** → directional signal emitted, watch for follow-through
- **Score gauge crosses ±0.75** → AI pipeline triggered, analysis incoming in 30–90s
- **BotActivity: scan in progress** → 4-agent pipeline running, do not close or restart
- **Copilot: NO-GO verdict** → advisor recommends against the trade — review reasoning
- **Session state changes to WARNING/RESTRICTED** → reduce manual trade size

### Manual Scan

If you want an immediate AI analysis regardless of signal state:
1. Go to BotActivity page
2. Click "Launch Scan" button
3. Wait for the 4-agent pipeline to complete (~30–90s)
4. Review verdict and key levels in the scan card

Note: button is disabled if a scan is already running or in 30s cooldown.

### Risk State Awareness

| State | What's happening | Your action |
|-------|-----------------|-------------|
| NORMAL | All good | Trade normally |
| WARNING | −1.5% session drawdown | Review recent trades, trade smaller |
| RESTRICTED | −2.0% drawdown | Bot halves position sizes |
| PAUSED | −3.0% drawdown | **Mandatory 60-min break** |
| STOPPED | −5.0% drawdown | **Session over — do not override** |

---

## Reading an AI Analysis

When the 4-agent pipeline completes, the BotActivity page shows a scan card with:

**Verdict levels:**
- `✅ Setup viable` + confidence ≥ 7 → bot will open a paper trade
- `⚠️ Setup fragile` → bot will NOT trade, but setup may be worth monitoring
- `🚫 Conditions défavorables` → clear signal to stay out

**Key levels provided:**
- `entry` — the price PatternAnalyst identified for entry
- `sl` — stop-loss level (typically ATR × 1.5 below/above)
- `tp` — take-profit target (typically R:R ≥ 1.5:1)

**What to read first:**
1. Synthesis verdict and confidence score
2. PatternAnalyst narrative — what pattern, what structure
3. OrderflowAgent timing verdict — does the book confirm?
4. NewsSentinel coherence — is there conflicting news?

---

## Closing a Session

### Normal Close

```bash
# Stop all services
docker compose down

# Or just stop the bot (keep Redis running for data persistence)
docker compose stop bot advisor
```

### Session Review (post-session)

After each session, review in the dashboard:

1. **SessionAnalytics** — total PnL, win rate, drawdown curve
2. **BotActivity → Lessons** — what the ReflectionAgent learned from each trade
3. **Copilot coaching assessment** — were there any behavioral patterns flagged?

SQL queries for deeper review:
```sql
-- Today's paper trades
SELECT direction, pnl_pct, close_reason, duration_seconds/60 AS minutes,
       analysis_verdict
FROM paper_trades
WHERE closed_at::DATE = today()
ORDER BY opened_at;

-- Pattern performance this session
SELECT pattern, COUNT(*) trades, AVG(won::INT) win_rate, AVG(rr_achieved) avg_rr
FROM pattern_stats
WHERE ts::DATE = today()
GROUP BY pattern;
```

---

## Troubleshooting

| Issue | Likely cause | Fix |
|-------|-------------|-----|
| Scan button disabled | Scan running or cooldown | Wait 30s or check BotActivity log |
| PatternAnalyst returns no data | TradingView not open / CDP issue | Open TradingView, verify port 9222 |
| AI analysis takes >90s | Claude API slow or timeout | Check budget (`ai:budget:daily` in Redis) |
| Signal never reaches ±0.75 | Market is quiet, normal in ranging conditions | Adjust `signal_strong` threshold in strategies.yaml |
| Session state stuck in PAUSED | 60-min cooldown active | Wait for cooldown, or restart session |
| Dashboard shows no signals | Bot not running or Redis disconnected | Check `docker compose ps` |

---

## Links

- [[Risk Management]] — Session states and drawdown rules
- [[Four Agent System]] — What happens during a scan
- [[AI Advisor vs Four Agents]] — Copilot vs bot analysis
- [[Configuration Reference]] — Parameters to tune
- [[Performance KPIs & Targets]] — How to evaluate session quality
