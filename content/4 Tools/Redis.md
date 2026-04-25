# Redis

> Reference file: `src/core/redis_client.py` — class `RedisClient`

---

## Role

Redis is the central data bus. It serves two roles:
1. **Pub/Sub** — real-time broadcast between feeds, signal engine, and dashboard
2. **Key-value cache** — short-term snapshots of market state (seconds to minutes)

---

## RedisClient (Singleton)

**File**: `src/core/redis_client.py`

| Method | Role |
|--------|------|
| `publish(channel, payload)` | Encodes to msgpack + publishes |
| `subscribe(*channels)` | Returns a PubSub object |
| `set(key, value, ttl_s)` | Stores with msgpack serialization + optional TTL |
| `get(key)` | Reads + deserializes msgpack |
| `ping()` | Connectivity check |

**Serialization**: msgpack (more compact than JSON for binary data).

---

## Pub/Sub Channels

### Market Data (BinanceMarketDataFeed → `src/feeds/market_data.py`)

| Channel | Content | Producer |
|---------|---------|----------|
| `market:{symbol}:kline_1m` | Closed OHLCV candles | BinanceMarketDataFeed |
| `market:{symbol}:trades` | aggTrade (price, qty, is_buyer_maker, ts) | BinanceMarketDataFeed |
| `market:{symbol}:liquidations` | forceOrder (side, qty, usd_value) | BinanceMarketDataFeed |
| `market:{symbol}:funding` | markPrice (funding_rate, ts) | BinanceMarketDataFeed |
| `market:{symbol}:orderbook` | depth20 (bids, asks) | BinanceMarketDataFeed |

### External Feeds

| Channel | Content | Producer |
|---------|---------|----------|
| `sentiment:news` | `{source, text, url, raw_score, ts}` | NewsSentimentFeed |
| `macro:market` | `{DXY, VIX, SPX, US10Y, ts}` | MacroFeed |
| `onchain:whales` | `{blockchain, symbol, amount_usd, from_type, to_type}` | WhaleAlertFeed |

### Signals & AI

| Channel | Content | Producer |
|---------|---------|----------|
| `signal:strong` | Full signal context (for AI Advisor) | `main.py` |
| `ai:analysis` | Aggregated 3-agent results | AdvisorDispatcher |
| `bot:trigger:{symbol}` | Scan trigger (movement or periodic) | MovementDetector |

---

## Cache Keys (Get/Set)

| Key | Content | TTL | Producer |
|-----|---------|-----|----------|
| `market:{symbol}` | `{price, vwap}` | 5–10s | BinanceMarketDataFeed |
| `oi:{symbol}` | Open interest | 120s | BinanceMarketDataFeed (REST) |
| `ob:{symbol}` | Order book top 20 | 5s | BinanceMarketDataFeed |
| `macro:latest` | Latest macro data | 600s | MacroFeed |
| `paper:position:{id}` | JSON of open paper position | forever | PaperTradingEngine |
| `paper:capital` | Virtual capital float | forever | PaperTradingEngine |
| `ai:last:{symbol}` | Timestamp of last AI analysis | cooldown_s | BudgetTracker |
| `ai:budget:daily` | `{date, count}` | 86400s | BudgetTracker |
| `ai:budget:monthly` | `{month, total_eur}` | forever | BudgetTracker |

---

## Docker Service

```yaml
redis:
  image: redis:7
  ports:
    - "6379:6379"
```

Default port: 6379. No authentication in development setup.

---

## Links

- [[Architecture Overview]] — Redis position in the data flow
- [[DuckDB]] — Contrast: Redis = short-term (seconds–minutes), DuckDB = permanent history
- [[Paper Trading]] — `paper:position:*` and `paper:capital` keys
- [[AI Budget System]] — `ai:budget:*` and `ai:last:*` keys
- [[Movement Detector]] — `bot:trigger:{symbol}` channel
