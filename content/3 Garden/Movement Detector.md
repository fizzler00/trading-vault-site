# Movement Detector

> Source file: `src/bot/movement_detector.py` — class `MovementDetector`

---

## Role

The `MovementDetector` is a background asyncio task that watches Binance for significant price and volume spikes on the monitored symbol. When a spike is detected, it publishes a trigger to Redis, which wakes up the `AutonomousTrader` to run an immediate 4-agent scan — outside of its regular 3-minute interval.

It is one of three ways to trigger a scan (see [[Four Agent System]]).

---

## Detection Algorithm

Runs every `check_interval_seconds` (default: 10s). Fetches the last 22 5-minute candles from Binance REST API.

**Two conditions must both be true:**

```python
# Condition 1: 5-candle price move (uses last complete candle)
price_change_pct = abs(close[-2] - close[-7]) / close[-7] * 100
price_condition  = price_change_pct > config["price_change_pct"]   # default: 0.3%

# Condition 2: Volume spike vs 20-bar rolling average
avg_volume     = mean(volumes[-22:-2])    # 20 prior complete bars
volume_condition = volumes[-2] > config["volume_multiplier"] * avg_volume  # default: 0.7×
```

Note: uses `[-2]` (second to last) to avoid the currently-forming candle which has incomplete data.

---

## Cooldown and Fallback

**Cooldown**: Once a spike trigger fires, the detector waits `cooldown_seconds` (default: 300s = 5 min) before it can fire again. Prevents multiple scans from a single extended move.

**Fallback**: If no spike has been detected for `fallback_interval_seconds` (default: 1800s = 30 min), the detector **forces a periodic trigger** regardless of market conditions. This ensures the bot scans at least once every 30 minutes even in quiet markets.

```python
# Fallback publish payload
{"symbol": "BTCUSDT", "reason": "periodic", "ts": time.time()}

# Spike publish payload
{"symbol": "BTCUSDT", "reason": "movement", "ts": time.time()}
```

---

## Redis Channel

Publishes to: `bot:trigger:{symbol}` (e.g., `bot:trigger:BTCUSDT`)

The `AutonomousTrader` subscribes to this channel (with a 5s timeout) and wakes up when a message arrives.

---

## Configuration (`config/ai.yaml`)

```yaml
movement_detector:
  enabled: true
  price_change_pct: 0.3        # % move over 5 x 5m candles
  volume_multiplier: 0.7       # current vs 20-bar average
  check_interval_seconds: 10   # polling frequency
  cooldown_seconds: 300        # min gap between triggers
  fallback_interval_seconds: 1800  # force scan if quiet for 30min
```

**Tuning notes:**
- Lower `price_change_pct` → more triggers, more AI cost
- Lower `volume_multiplier` (currently 0.7× = below average!) → very sensitive to any volume increase
- The 0.7× default means the detector fires even when volume is slightly below average, as long as price moved. This is intentionally permissive.

---

## Three Scan Triggers Compared

| Trigger | When | Payload reason |
|---------|------|----------------|
| MovementDetector spike | Price + volume conditions met | `"movement"` |
| MovementDetector fallback | 30min quiet period elapsed | `"periodic"` |
| Manual API | `POST /bot/scan` from dashboard | n/a (direct call) |

All three respect the `asyncio.Lock` — if a scan is already running, the new trigger is silently dropped.

---

## Links

- [[Four Agent System]] — The scan pipeline triggered by this detector
- [[Decision Engine]] — What happens after the scan completes
- [[Configuration Reference]] — movement_detector parameters
- [[API Reference]] — `POST /bot/scan` manual trigger endpoint
