# Completed Features — Archive

> Historical log of major completed features. Current feature state is in [[Roadmap]].

---

## Major Milestones

### Bot Activity Page + Navigation (April 2026)
- BotActivity page with scan log, lesson cards, progress bar
- Manual scan button with loading/cooldown/error states
- "Bot" item added to sidebar navigation
- Scan progress bar with floating countdown in BotStatusBar

### Autonomous Bot — Event-Driven Architecture (April 2026)
- `AutonomousTrader` rewritten to event-driven via Redis pub/sub
- `trigger_scan()` with `asyncio.Lock` — one scan at a time
- `POST /bot/scan` API endpoint added, 409 response if locked
- `MovementDetector` added — price + volume spike detection
- Fallback periodic trigger (30min) if market is quiet

### RSI Neutral Zone Detection (April 2026)
- `RsiMomentumFilter` extended with divergence detection in neutral zone (40–60)
- RSI slope signal added as third detection method
- Uses Wilder's EMA (consistent with backtest)

### Four Agent System — PatternAnalyst Screenshot (April 2026)
- PatternAnalyst can now call `capture_screenshot` for visual confirmation
- `tools_used` field added to all agent outputs for traceability

### Bot Scan Card UI (April 2026)
- New design system components: `SignalCard`, `SynthesisPanel`, `TradeParameters`, `PatternTags`, `PerformancePanel`
- Color token system (`frontend/src/lib/colors.js`)
- Scan card shows all 4 agent verdicts inline

### Paper Trading — Analysis Drawer (April 2026)
- Trade cards show bot/manual tag
- Expandable analysis drawer with 4-agent verdicts per trade

### AI Self-Improving Prompts (April 2026)
- Spec and implementation plan for self-improving agent prompts
- Documentation in `docs/superpowers/`

---

## Implementation Plans

Detailed plans are stored in `docs/superpowers/plans/`:
- `2026-04-22-scan-progress-bar.md`
- `2026-04-19-bot-scancard-ui.md`
- `2026-04-18-bot-command-center.md`
- `2026-04-18-rsi-neutral-zone-detection.md`
- `2026-04-07-pattern-analyst-tool-trace.md`
- `2026-04-06-paper-trading.md`

---

## Links

- [[Roadmap]] — Current and upcoming features
- [[Trading Bot - Overview]] — Full project status
