# PackShot — E-Commerce Photo Compliance Audit

Audit product images against Amazon, Shopify, and marketplace photo rules in batch via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/packshot`
- **Streamable HTTP Endpoint:** `https://usepackshot.com/mcp` (zero auth, zero installation)
- **Website:** [`https://usepackshot.com/`](https://usepackshot.com/)
- **Agent Skill Manifest:** [`https://usepackshot.com/SKILL.md`](https://usepackshot.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://usepackshot.com/.well-known/mcp/server-card.json`](https://usepackshot.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http packshot https://usepackshot.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "packshot": {
      "url": "https://usepackshot.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `list_marketplace_specs` — Return exact 2026 product image specifications (pixel dimensions, aspect ratio, zoom minimum, fill ratio, pure-white RGB rule, max file size
- `audit_marketplace_image` — Audit a product photo against 2026 marketplace rules (Amazon RGB 255 pure-white border, >=85% fill, >=1600px zoom, aspect ratio, file size)
- `batch_audit_skus` — Audit a batch of up to 500 product SKU image metadata records against a target marketplace and return aggregate pass/fail rates, failing SKU
- `studio_recipe_plan` — Generate an optimal non-generative PackShot studio recipe (backdrop, shadow mode & strength, Studio Light level, framing margin, export dime
- `compare_studio_cogs` — Calculate exact 1-year and 3-year software cost, cloud upload exposure, and break-even window comparing PackShot (on-device, $0 free single
