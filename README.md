# SkyAgent MCP server

<img src="assets/logo.png" width="96" alt="SkyAgent logo">

Find cheap flights, compare fares and the cheapest days to fly, from any AI assistant that supports MCP.

**Server URL:** `https://skyagent.app/mcp` (Streamable HTTP, no sign-in, read-only)

## Tools

| Tool | What it does |
|---|---|
| `find_places` | City or airport name, in any language, to IATA codes |
| `search_flights` | Flights for a route and dates, shown as cards with price, times, stops and airline |
| `cheapest_days` | Cheapest fare for each day of a month on a route |
| `airline_info` | Facts and popular routes for 100 major airlines |

All tools are read-only. Booking is finished on [skyagent.app](https://skyagent.app) and its travel partners.

## Install

### Claude Code

```
/plugin marketplace add orgpt/mcp-skyagent
/plugin install skyagent@skyagent
```

Or add the server directly:

```
claude mcp add --transport http skyagent https://skyagent.app/mcp
```

### Codex and ChatGPT plugins

```
codex plugin marketplace add orgpt/mcp-skyagent
```

### Claude (claude.ai and desktop)

Settings → Connectors → Add custom connector, URL `https://skyagent.app/mcp`.

### ChatGPT

Settings → Apps → Advanced settings → turn on Developer mode → Create app. URL `https://skyagent.app/mcp`, authentication "No authentication".

### Cursor, VS Code and other clients

```json
{
  "mcpServers": {
    "skyagent": { "type": "http", "url": "https://skyagent.app/mcp" }
  }
}
```

## Try it

- "Find flights from Cairo to Dubai on 18 January, back on 25 January"
- "رحلات من دبي إلى لندن من 18 إلى 20 ديسمبر"
- "What are the cheapest days to fly from Cairo to Istanbul in March?"
- "Tell me about Emirates and its popular routes"

## Privacy

Searches send only the route, dates, passengers and currency. No personal data. See the [privacy policy](https://skyagent.app/en/privacy).
