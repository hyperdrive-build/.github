# Gomoku Duo — 15x15 Freestyle & Renju Engine

Compute strong 15x15 Gomoku moves, analyze board tactics, and fetch daily Renju puzzles via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/gomoku-duo`
- **Streamable HTTP Endpoint:** `https://gomokuduo.com/mcp` (zero auth, zero installation)
- **Website:** [`https://gomokuduo.com/`](https://gomokuduo.com/)
- **Agent Skill Manifest:** [`https://gomokuduo.com/SKILL.md`](https://gomokuduo.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://gomokuduo.com/.well-known/mcp/server-card.json`](https://gomokuduo.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http gomoku-duo https://gomokuduo.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "gomoku-duo": {
      "url": "https://gomokuduo.com/mcp"
    }
  }
}
```

## Live Tools (4)

- `gomoku_best_move` — Compute the strongest 15x15 Gomoku move (Freestyle or tournament Renju with Black 3x3/4x4/overline enforcement), tactical classification, an
- `gomoku_analyze_position` — Analyze a 15x15 Gomoku position (Freestyle or Renju): critical Black/White threats, Renju forbidden moves, best move, ASCII board, and playa
- `gomoku_daily_puzzle` — Fetch today’s deterministic Gomoku Duo Daily Five 2-move open-four puzzle with ASCII board and playable URL.
- `gomoku_share_url` — Encode any 15x15 Gomoku move list into a zero-ad playable gomokuduo.com/play/#m=... link.
