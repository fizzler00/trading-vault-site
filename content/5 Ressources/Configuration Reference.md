# Configuration Reference

> All configuration is split across three YAML files in `config/`.
> Changes take effect on next restart (no hot reload).

---

## config/strategies.yaml

### Signal Weights

| Parameter | Default | Impact |
|-----------|---------|--------|
| `scoring_weights.technical` | 0.30 | Weight of VWAP+RSI+EMA+BB in composite score |
| `scoring_weights.orderflow` | 0.35 | Weight of CVD+imbalance+liquidations |
| `scoring_weights.sentiment` | 0.20 | Weight of news/social scoring |
| `scoring_weights.macro` | 0.15 | Weight of DXY/VIX/SPX/US10Y |

Weights must sum to 1.0. Increasing `orderflow` gives more weight to real-time market microstructure.

### Signal Thresholds

| Parameter | Default | Impact |
|-----------|---------|--------|
| `thresholds.signal_long` | 0.65 | Minimum composite score to emit LONG signal |
| `thresholds.signal_short` | -0.65 | Maximum composite score to emit SHORT signal |
| `thresholds.signal_strong` | 0.75 | Threshold to trigger AI analysis pipeline |

Lowering `signal_strong` to 0.65 would trigger AI on every directional signal (expensive). Raising it to 0.85 reduces AI calls but may miss valid setups.

### Technical Indicators

| Parameter | Default | Notes |
|-----------|---------|-------|
| `technical.vwap_period` | 1D | Reset daily |
| `technical.rsi_fast` | 7 | Used in scalping context |
| `technical.rsi_slow` | 14 | Standard RSI |
| `technical.rsi_oversold` | 30 | Pattern detection reference |
| `technical.rsi_overbought` | 70 | Pattern detection reference |
| `technical.bb_period` | 20 | Bollinger Bands period |
| `technical.bb_std` | 2.0 | Bollinger Bands std deviation |
| `technical.ema_periods` | [9, 21, 55] | EMA stack periods |
| `technical.atr_period` | 14 | ATR for stop sizing + VWAP normalization |

### Orderflow Parameters

| Parameter | Default | Notes |
|-----------|---------|-------|
| `orderflow.cvd_window_minutes` | 60 | Rolling window for CVD calculation |
| `orderflow.imbalance_threshold` | 0.25 | Minimum imbalance to score as signal |
| `orderflow.wall_multiplier` | 3.0 | Volume multiple to classify as order wall |
| `orderflow.wall_levels` | 5 | Top N order book levels to check for walls |
| `orderflow.liq_significant_usd` | 2,000,000 | Liquidation threshold (medium significance) |
| `orderflow.liq_major_usd` | 5,000,000 | Liquidation threshold (major) |

### Sentiment Parameters

| Parameter | Default | Notes |
|-----------|---------|-------|
| `sentiment.recency_half_life_minutes` | 30 | News older than 30min is worth 50% weight |
| `sentiment.source_weights.cryptopanic` | 0.35 | Most trusted source |
| `sentiment.source_weights.rss` | 0.25 | CoinDesk, CoinTelegraph, TheBlock, Decrypt |
| `sentiment.source_weights.nitter_tier1` | 0.30 | Trump, Elon, Powell, BlackRock, Wu |
| `sentiment.source_weights.nitter_tier2` | 0.10 | Other monitored accounts |
| `sentiment.min_score_to_emit` | 0.3 | Minimum absolute score to emit to Redis |

### Signal Engine Timing

| Parameter | Default | Notes |
|-----------|---------|-------|
| `signal_engine.compute_interval_ms` | 500 | Frequency of composite signal computation |

---

## config/ai.yaml

### AI Advisor

| Parameter | Default | Notes |
|-----------|---------|-------|
| `ai_advisor.enabled` | true | Enable/disable the Advisor pipeline |
| `ai_advisor.models.decision` | claude-opus-4-6 | Model for DecisionAnalyzer |
| `ai_advisor.models.news` | claude-sonnet-4-6 | Model for NewsAnalyzer |
| `ai_advisor.models.coaching` | claude-opus-4-6 | Model for CoachingAnalyzer |
| `ai_advisor.limits.max_analyses_per_day` | 50 | Daily cap across all symbols |
| `ai_advisor.limits.cooldown_seconds` | 60 | Minimum gap between analyses of same symbol |
| `ai_advisor.limits.monthly_budget_eur` | 20 | Hard monthly spending cap |
| `ai_advisor.limits.budget_alert_pct` | 80 | Alert when 80% of budget used |

### Four Agent Panel Models

| Parameter | Default | Notes |
|-----------|---------|-------|
| `ai_advisor.panel_models.pattern_analyst` | claude-sonnet-4-6 | Agent 1 |
| `ai_advisor.panel_models.orderflow_agent` | claude-haiku-4-5-20251001 | Agent 2 (fast, cheap) |
| `ai_advisor.panel_models.news_sentinel` | claude-sonnet-4-6 | Agent 3 |
| `ai_advisor.panel_models.synthesis` | claude-opus-4-6 | Agent 4 (most capable) |

Model selection rationale: Opus for synthesis (most important judgment call), Haiku for orderflow (structured data, no deep reasoning needed), Sonnet for pattern and news (balanced).

### Context Window

| Parameter | Default | Notes |
|-----------|---------|-------|
| `ai_advisor.context.candles_count` | 50 | OHLCV bars sent to agents |
| `ai_advisor.context.news_count` | 20 | Recent news items sent |
| `ai_advisor.context.trades_history` | 10 | Recent trades for coaching |
| `ai_advisor.context.ob_levels` | 10 | Order book levels sent |

### Timeouts

| Parameter | Default | Notes |
|-----------|---------|-------|
| `ai_advisor.timeouts.per_analyzer_seconds` | 10 | Each agent gets 10s max |
| `ai_advisor.timeouts.retry_delay_seconds` | 2 | Wait before retry on timeout |

### Autonomous Bot

| Parameter | Default | Notes |
|-----------|---------|-------|
| `autonomous_bot.enabled` | true | Enable/disable autonomous scanning |
| `autonomous_bot.symbol` | BTCUSDT | Single asset focus |
| `autonomous_bot.interval_seconds` | 180 | Forced scan interval (3 min) |
| `autonomous_bot.min_confidence_score` | 7 | Minimum AI confidence to open trade |
| `autonomous_bot.lessons_context_count` | 5 | Past lessons sent to agents as context |

### RSI Momentum Filter

| Parameter | Default | Notes |
|-----------|---------|-------|
| `rsi_momentum_filter.enabled` | true | Pre-filter before AI scan |
| `rsi_momentum_filter.period` | 14 | Wilder's RSI period |
| `rsi_momentum_filter.entry_threshold` | 60.0 | Overbought zone (LONG signal) |
| `rsi_momentum_filter.exit_threshold` | 40.0 | Oversold zone (SHORT signal) |
| `rsi_momentum_filter.divergence_lookback` | 10 | Bars to look back for divergence |
| `rsi_momentum_filter.slope_bars` | 5 | Bars to measure RSI slope |
| `rsi_momentum_filter.slope_threshold` | 3.0 | Minimum RSI delta to count as slope signal |

### Movement Detector

| Parameter | Default | Notes |
|-----------|---------|-------|
| `movement_detector.enabled` | true | Enable/disable spike detection |
| `movement_detector.price_change_pct` | 0.3 | Min % price move over 5 candles (5m) |
| `movement_detector.volume_multiplier` | 0.7 | Current volume vs 20-bar average |
| `movement_detector.check_interval_seconds` | 10 | How often to poll Binance |
| `movement_detector.cooldown_seconds` | 300 | Min gap between two consecutive triggers |
| `movement_detector.fallback_interval_seconds` | 1800 | Force a scan every 30min if no spike |

---

## config/risk.yaml

### Session Limits

| Parameter | Default | Notes |
|-----------|---------|-------|
| `session.warning_loss_pct` | 1.5 | Drawdown → WARNING state |
| `session.restricted_loss_pct` | 2.0 | Drawdown → RESTRICTED (0.5× size) |
| `session.pause_loss_pct` | 3.0 | Drawdown → PAUSED (60 min) |
| `session.hard_stop_pct` | 5.0 | Drawdown → STOPPED (session ends) |
| `session.pause_duration_minutes` | 60 | Duration of PAUSED state |
| `session.max_concurrent_trades` | 2 | Max open paper positions at once |
| `session.max_trades_per_hour` | 10 | Rate limit |

### Position Sizing

| Parameter | Default | Notes |
|-----------|---------|-------|
| `position.default_risk_pct` | 1.0 | % of capital risked per trade |
| `position.max_risk_pct` | 2.0 | Hard cap on risk per trade |
| `position.atr_multiplier` | 1.5 | Stop distance = ATR × this |
| `position.high_vol_threshold` | 2.0 | ATR > 2× 20-day avg → high vol |
| `position.high_vol_size_factor` | 0.5 | Size multiplier in high vol regime |

### Asset Correlation

| Parameter | Default | Notes |
|-----------|---------|-------|
| `correlation.correlated_pairs` | BTC-ETH, ETH-SOL | Adjust sizing for correlated positions |
| `correlation.sol_with_btc_factor` | 0.5 | SOL/BTC indirect correlation factor |

---

## Model Cost Reference (2026)

| Model | Input per 1M tokens | Output per 1M tokens | Best for |
|-------|---------------------|----------------------|---------|
| claude-opus-4-6 | ~€15 | ~€75 | Synthesis, Decision |
| claude-sonnet-4-6 | ~€3 | ~€15 | Pattern, News |
| claude-haiku-4-5 | ~€0.80 | ~€4 | Orderflow, Copilot monitor |

---

## Links

- [[Signal Engine]] — How weights and thresholds are applied
- [[Risk Management]] — Session state machine using risk.yaml values
- [[Movement Detector]] — movement_detector config section
- [[RSI Momentum Signal]] — rsi_momentum_filter config section
- [[AI Budget System]] — Budget tracking using ai.yaml limits
