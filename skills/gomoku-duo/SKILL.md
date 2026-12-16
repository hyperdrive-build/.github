---
name: gomoku-duo
description: "Zero-dependency 15x15 Freestyle & Renju Gomoku tactical solver, Daily Five puzzle generator, and playable URL builder (1-URL Remote HTTP MCP + CLI)."
---

# Gomoku Duo — Remote HTTP MCP Server & Zero-Install CLI Skill

Connect any MCP client (Claude Desktop, Claude Code, Cursor, Codex, ChatGPT Developer Mode, Smithery, Glama, PulseMCP) directly to Gomoku Duo's **1-URL Remote Streamable HTTP MCP server** — zero downloads, zero npm install, zero API key:

## 1-URL Remote MCP (Recommended — Zero Install)

```json
{
  "mcpServers": {
    "gomoku-duo": {
      "url": "https://gomokuduo.com/mcp"
    }
  }
}
```

Test live with `curl`:
```bash
curl -sS -X POST https://gomokuduo.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"gomoku_best_move","arguments":{"moves":"H8,I8,H9,I9,H10,I10,H11,A1","level":1800}}}'
```

## Offline Local CLI / Stdio Fallback

```bash
curl -sSL https://gomokuduo.com/cli.mjs -o gomoku-cli.mjs
node gomoku-cli.mjs best H8,I8,H9,I9,H10,I10,H11
node gomoku-cli.mjs analyze H8,I8,H9,I9,H10,I10,H11
node gomoku-cli.mjs daily --lang ja
```

## MCP Configuration (Claude Desktop / Claude Code / Cursor)

```json
{
  "mcpServers": {
    "gomoku-duo": {
      "command": "node",
      "args": ["/path/to/gomoku-cli.mjs", "--mcp"]
    }
  }
}
```

## Exposed MCP Tools
1. `gomoku_best_move` — Strongest next move (`900`/`1400`/`1800`, `ruleset: "freestyle" | "renju"` with Black 3×3/4×4/overline enforcement), tactical classification, and live playable URL.
2. `gomoku_analyze_position` — Critical Black/White threats, Renju forbidden squares, recommended move, and ASCII 15×15 board.
3. `gomoku_daily_puzzle` — Today's deterministic Daily Five 2-move open-four puzzle in `en`, `ja`, `zh-hans`, `zh-hant`, or `ko`.
4. `gomoku_share_url` — Encode any move list into a zero-ad playable `https://gomokuduo.com/play/#m=...` link.

## Discovery & Links
- MCP Server Card (Smithery / Glama / PulseMCP): https://gomokuduo.com/.well-known/mcp/server-card.json
- Free 5-language browser game: https://gomokuduo.com/play/
- Daily Five tactical challenge: https://gomokuduo.com/play/#daily
- iPhone & iPad app (zero ads, 600–2200 Elo offline): https://apps.apple.com/app/id6832158954
