# TradingView MCP

> Reference files: `src/ai/mcp_client.py` · `~/.mcp.json`

---

## Setup

The TradingView MCP server is a Node.js service that exposes chart tools over HTTP. It connects to TradingView Desktop via Chrome DevTools Protocol (CDP).

### Configuration

**Config file**: `~/.mcp.json` (not `~/.claude/.mcp.json`)

```json
{
  "mcpServers": {
    "tradingview": {
      "url": "http://localhost:3000/mcp"
    }
  }
}
```

**CDP port**: 9222 (TradingView Desktop must be open)

### Health Check

```bash
# Verify the server is running and connected
mcp__tradingview__tv_health_check
```

### Docker Service

```yaml
tradingview-mcp:
  ports:
    - "3000:3000"
```

In production, the service URL is `http://tradingview-mcp:3001/mcp` (internal Docker network).

---

## MCP Client (Python)

**File**: `src/ai/mcp_client.py` — class `McpClient`

| Method | Role |
|--------|------|
| `discover_tools(allowed_names)` | Fetches available tool definitions |
| `call_tool(name, arguments)` | Executes a tool, returns text result |

---

## Tools Used by AI Agents

### Chart Reading

| Tool | Used for |
|------|---------|
| `chart_set_symbol` | Switch chart to the symbol being analyzed |
| `chart_get_state` | Get symbol, timeframe, indicator names + entity IDs |
| `data_get_ohlcv` | Price candles — always use `summary=true` unless individual bars needed |
| `data_get_study_values` | Current values of visible indicators (RSI, MACD, BB, EMA...) |
| `quote_get` | Real-time price snapshot (last, OHLC, volume) |
| `data_get_pine_labels` | Text annotations from custom indicators (e.g., "PDH 24550", "Bias Long") |
| `data_get_pine_lines` | Horizontal price levels from custom indicators |
| `data_get_pine_tables` | Table data from custom indicators (session stats) |
| `data_get_pine_boxes` | Price zones `{high, low}` from custom indicators |

### Visual Confirmation

| Tool | Used for |
|------|---------|
| `capture_screenshot` | `region: "chart"` — called at most once per analysis by PatternAnalyst |

### Chart Navigation

| Tool | Used for |
|------|---------|
| `chart_set_timeframe` | Change resolution |
| `chart_scroll_to_date` | Jump to a specific date |
| `indicator_set_inputs` | Modify indicator parameters |
| `chart_manage_indicator` | Add/remove studies |

### Pine Script Development

| Tool | Used for |
|------|---------|
| `pine_set_source` | Inject Pine code |
| `pine_smart_compile` | Compile and check errors |
| `pine_get_errors` | Read compilation errors |
| `pine_get_console` | Read Pine log output |

---

## PatternAnalyst Call Sequence

The `PatternAnalyst` (Agent 1) follows this recommended order:

1. `chart_set_symbol` — switch to analyzed symbol (e.g., `BTCUSDT.P` for perp)
2. `chart_get_state` — confirm the switch
3. `data_get_ohlcv` (summary=true) — recent candles
4. `data_get_study_values` — indicator values
5. `data_get_pine_labels` — custom level annotations (optional)
6. `capture_screenshot` — visual confirmation (optional, max once)

Each tool call must include an entry in `tools_used` with the tool name and a one-sentence finding.

---

## Configuration in `config/ai.yaml`

```yaml
mcp:
  enabled: true
  server_url: "http://tradingview-mcp:3001/mcp"
  tool_use_max_iterations: 3
```

Setting `enabled: false` disables MCP tool access for all agents.

---

## Links

- [[Four Agent System]] — PatternAnalyst (Agent 1) uses MCP
- [[AI Advisor]] — DecisionAnalyzer uses MCP optionally
- [[Architecture Overview]] — TradingView MCP position in the system
- [[Configuration Reference]] — mcp section in ai.yaml
