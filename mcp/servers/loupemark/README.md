# LoupeMark — Antique Silver Hallmarks & Flips

Verify antique silver hallmarks, look up date letters, and calculate eBay resale margins via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/loupemark`
- **Streamable HTTP Endpoint:** `https://loupemark.com/mcp` (zero auth, zero installation)
- **Website:** [`https://loupemark.com/`](https://loupemark.com/)
- **Agent Skill Manifest:** [`https://loupemark.com/SKILL.md`](https://loupemark.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://loupemark.com/.well-known/mcp/server-card.json`](https://loupemark.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http loupemark https://loupemark.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "loupemark": {
      "url": "https://loupemark.com/mcp"
    }
  }
}
```

## Live Tools (6)

- `check_hallmark` — Deterministically classify a silver, gold, or porcelain hallmark/stamp string (flags EPNS, 1847 Rogers Bros, Weighted Sterling, Gold-Filled,
- `date_silver_hallmark` — Deterministically decode 2,081 verified British, Irish & Swedish silver hallmark date letters (1716–2026) across London, Birmingham, Sheffie
- `calculate_ebay_flip` — Compute exact eBay net profit, ROI %, margin %, break-even sell price, and optional silver melt floor (925/958/900/800/Weighted ~12%/EPNS 0%
- `lookup_assay_office` — Decode British & Irish silver assay town punches (London, Birmingham Anchor, Sheffield, Edinburgh, Chester, Dublin, Glasgow, Exeter) and dis
- `date_rookwood_mark` — Deterministically compute exact Rookwood Pottery production year from RP flame count (1–14 -> 1887–1900) or Roman numeral (I–LXVII -> 1901–1
- `lookup_guide` — Look up LoupeMark canonical hallmark & porcelain reference guides (with Markdown fetch hints), Date Letter Decoder, and Flip Profit Calculat
