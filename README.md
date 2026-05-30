# weatherMCP

An MCP server that exposes US weather data to Claude via the [National Weather Service API](https://api.weather.gov).

Built following → [modelcontextprotocol.io/docs/develop/build-server](https://modelcontextprotocol.io/docs/develop/build-server)

---

## How it works

```
Claude Desktop
     │
     │  MCP (stdio)
     ▼
weatherMCP server
     │
     │  HTTPS
     ▼
api.weather.gov
```

---

## Tools

| Tool | Input | What it returns |
|------|-------|-----------------|
| `get_alerts` | `state` (e.g. `CA`) | Active weather alerts for that state |
| `get_forecast` | `latitude`, `longitude` | Multi-day forecast for that US location |

> Only US locations are supported (NWS covers the US only).

---

## Setup

```bash
pnpm install
pnpm build
```

Add to `claude_desktop_config.json`:

```json
"weatherMCP": {
  "command": "node",
  "args": ["/absolute/path/to/weather-mcp/build/index.js"]
}
```

Restart Claude for Desktop — you'll see the 🔨 tools icon in the chat input.
