# ChefShelf — Recipe Scaling & Grocery Lists

Scale recipes with exact fractions, convert culinary units, and build merged grocery lists via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/chefshelf`
- **Streamable HTTP Endpoint:** `https://chefshelf.app/mcp` (zero auth, zero installation)
- **Website:** [`https://chefshelf.app/`](https://chefshelf.app/)
- **Agent Skill Manifest:** [`https://chefshelf.app/SKILL.md`](https://chefshelf.app/SKILL.md)
- **SEP-1649 Server Card:** [`https://chefshelf.app/.well-known/mcp/server-card.json`](https://chefshelf.app/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http chefshelf https://chefshelf.app/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "chefshelf": {
      "url": "https://chefshelf.app/mcp"
    }
  }
}
```

## Live Tools (5)

- `scale_recipe` — Scale recipe ingredients cleanly between serving counts, preserving fractions, ranges (2-3 cloves), and parenthetical dual weights (1 cup (2
- `convert_recipe_units` — Convert recipe ingredients between US volume/weight (cups, tbsp, oz, lb) and Metric (g, kg, ml, L) using culinary ingredient densities (flou
- `build_grocery_list` — Scale ingredients and organize them into a 6-aisle supermarket Markdown checklist (Produce, Dairy & Eggs, Meat & Seafood, Bakery & Grains, P
- `parse_messy_recipe` — Clean pasted TikTok/Instagram/YouTube captions (stripping hashtags, emojis, and link-in-bio filler) into structured ingredients with aisles,
- `audit_recipe_gaps` — Audit a saved TikTok/Instagram Reels caption or recipe before cooking starts: strips social filler and flags unmeasured ingredients, untimed
