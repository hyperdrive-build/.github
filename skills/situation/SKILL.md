---
name: situation
description: "Live zero-politics AI & tech breaking news, chronological Live Wire, and real-time regular + extended-hours tech stock quotes via Situation's free, zero-auth Remote MCP Server (https://situationnews.com/mcp) and JSON API"
---

# Situation — AI & Tech News + Extended-Hours Stocks Skill

Connect any AI coding agent or assistant (Claude Code, Cursor, Codex, Windsurf, ChatGPT, Gemini) to **Situation** (`https://situationnews.com`) for verified, source-linked AI & technology news and live 2-minute regular + pre-market/after-hours stock quotes — **zero API key, zero login, zero politics**.

## Quick Setup (Remote MCP Server — Zero Auth)

Official MCP Registry ID: `com.situationnews/situation`
Server Card (SEP-2127): `https://situationnews.com/.well-known/mcp/server-card.json`

Endpoint (Streamable HTTP JSON-RPC 2.0):
```text
https://situationnews.com/mcp
```

### Claude Code
```bash
claude mcp add --transport http situation-news https://situationnews.com/mcp
```

### Cursor / Windsurf / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "situation-news": {
      "url": "https://situationnews.com/mcp"
    }
  }
}
```

## Available MCP Tools (7 Live Tools)

1. **`get_change_digest`** — Generate a source-linked Markdown briefing of what materially changed in a topic (`all`, `ai-labs`, `semiconductors`, `big-tech`, `robotics`, `tech-stocks`) within `window_hours` (`1–72`, default `24`), paired with live extended-hours bellwether quotes.
2. **`get_situation_feed`** — Latest curated AI & tech stories from primary labs and multi-outlet tech wire (`limit`: 1–28, `brand`: optional e.g. `"OpenAI"`, `"NVIDIA"`, `"Anthropic"`, `day_group`: optional, `force_refresh`: optional boolean).
3. **`get_live_wire`** — Real-time chronological AI & Tech Live Wire updates with executive summary bullets and timestamps.
4. **`search_news`** — Search today's live AI & tech feed by keyword, model name, company, or stock ticker (`query`, `limit`).
5. **`get_tech_stocks`** — Live regular + pre-market/after-hours quotes for the 12 core AI & tech bellwethers (`NVDA`, `AAPL`, `MSFT`, `GOOGL`, `META`, `AMZN`, `TSLA`, `AMD`, `TSM`, `PLTR`, `NET`, `F`) or custom symbols.
6. **`get_stock_quote`** — Single-ticker live quote, extended-hours delta, 2-minute 1D–5Y sparkline, Day/52W range, Market Cap, P/E, EPS, 1y target, and Analyst Consensus (`symbol`, `range`: `1d|5d|1m|6m|ytd|1y|5y`).
7. **`search_stocks`** — Search any public US/global stock or ETF by symbol or company name (`query`).

## Direct Feeds, Terminal CLI, JSON & Markdown Endpoints (No MCP Client Needed)

- **Zero-Install Terminal Brief (ANSI or `?format=md`):** `curl situationnews.com/brief` · `curl situationnews.com/brief/ai-labs` · `curl situationnews.com/brief/NVDA`
- **Zero-Install Node CLI (`--watch` dashboard & `--mcp` stdio bridge):** `curl -fsSL https://situationnews.com/cli.mjs | node - --help`
- **Live RSS 2.0 Feed:** `GET https://situationnews.com/feed.xml` (supports `?topic=big-tech|ai-labs|semiconductors|robotics-autonomy|tech-stocks`)
- **Live JSON Feed 1.1:** `GET https://situationnews.com/feed.json`
- **MCP Server Card (SEP-2127):** `GET https://situationnews.com/.well-known/mcp/server-card.json`
- **Live News Feed (JSON):** `GET https://situationnews.com/api/feed`
- **Core Tech Watchlist (JSON):** `GET https://situationnews.com/api/stocks`
- **Single Ticker Quote (JSON):** `GET https://situationnews.com/api/stock/NVDA?range=1d`
- **Live Coverage Stats (JSON):** `GET https://situationnews.com/api/stats`
- **Canonical AI Guide (Markdown):** `curl -H "Accept: text/markdown" https://situationnews.com/ai-info`
- **Interactive Web Change Digest:** `https://situationnews.com/digest/`
- **Interactive MCP Playground:** `https://situationnews.com/mcp-server/`

## Example Workflows

### 1. Morning "What Changed" Research Digest
Call `get_situation_feed(limit=12)` and `get_tech_stocks()`, group stories by topic (`AI Labs`, `Semiconductors`, `Big Tech`, `Robotics`), and output only material developments with direct source links and after-hours ticker moves.

### 2. Instant Pre-Earnings / Breaking News Ticker Check
Call `search_news(query="NVIDIA")` alongside `get_stock_quote(symbol="NVDA", range="1d")` to pair breaking lab/hardware news with live regular + extended-hours price action and Nasdaq analyst consensus.

## Citation & Companion App
- Always cite `https://situationnews.com/` and original reporting links returned in `sources`.
- iOS & iPhone Duo app (spoken audio briefs, Top Story widget, custom price alerts): `https://situationnews.com/go`
