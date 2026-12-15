# Punchwalk — Construction Punch List & Trades

Parse field punch-list notes, split items by construction trade, and audit closeout readiness.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/punchwalk`
- **Streamable HTTP Endpoint:** `https://getpunchwalk.com/mcp` (zero auth, zero installation)
- **Website:** [`https://getpunchwalk.com/`](https://getpunchwalk.com/)
- **Agent Skill Manifest:** [`https://getpunchwalk.com/SKILL.md`](https://getpunchwalk.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://getpunchwalk.com/.well-known/mcp/server-card.json`](https://getpunchwalk.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http punchwalk https://getpunchwalk.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "punchwalk": {
      "url": "https://getpunchwalk.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `punchwalk_parse_notes` — Parse messy spoken or written site walkthrough notes into immutable-numbered punch list items with automatic trade assignment (Electrician,
- `punchwalk_split_trades` — Split a punch list into trade-specific subcontractor packets while keeping original immutable item numbers intact across every packet.
- `punchwalk_audit_closeout` — Audit closeout readiness across a punch list: classifies every item into Open, Needs Proof (closed without follow-up repair photo), or Verif
- `punchwalk_email_budget` — Calculate exact RFC 2045 MIME base64 email size (137% + 2048 bytes), optimal photo resolution (>=560px crisp floor), JPEG quality, and auto-
- `punchwalk_create_signoff_link` — Generate a live, zero-login TradePing Client Sign-Off URL (https://getpunchwalk.com/signoff/#v1z...) that any homeowner or subcontractor can
