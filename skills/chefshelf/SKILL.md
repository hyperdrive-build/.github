---
name: chefshelf
description: "Zero-dependency culinary CLI and 5-tool stdio MCP server for recipe scaling (preserving fractions, ranges, and dual cup/gram weights), density-based US<->Metric unit conversion, 6-aisle grocery checklists, messy TikTok/YouTube caption cleaning, and pre-cook missing-detail auditing. Companion to Chef"
---

# ChefShelf Recipe CLI & Remote MCP Server

- **1-URL Remote Streamable HTTP MCP (zero install, zero auth):** `https://chefshelf.app/mcp`
- **MCP Server Card (Smithery / Glama / PulseMCP):** `https://chefshelf.app/.well-known/mcp/server-card.json`
- **Local offline CLI & stdio MCP fallback:** `https://chefshelf.app/cli.mjs` (Node.js >= 18, zero npm dependencies)
- **Web interactive tool:** `https://chefshelf.app/tools/recipe-scaler/` (plus 1-click `1080x1350` Recipe Card PNG export)
- **iPhone & iPad app:** `https://apps.apple.com/app/id6842912615` (Offline video & cookbook recipe keeper + hands-free voice sous-chef)

## Connect in 1 URL (Claude Desktop / Claude Code / Cursor / Windsurf)
```json
{
  "mcpServers": {
    "chefshelf": {
      "url": "https://chefshelf.app/mcp"
    }
  }
}
```

## Local Offline CLI & Stdio Fallback
```bash
curl -fsSL https://chefshelf.app/cli.mjs -o chefshelf-cli.mjs
printf "1 cup (227 g) Unsalted butter\n2-3 cloves Garlic, minced\n" | node chefshelf-cli.mjs scale --from 2 --to 6 --units original
printf "1 1/2 cups All-purpose flour\n2 cloves Garlic\n" | node chefshelf-cli.mjs groceries --from 2 --to 4 --units metric
printf "200 g Pasta\n1. Boil 8 minutes until al dente.\n" | node chefshelf-cli.mjs parse
printf "2 Salmon fillets\nGarlic, minced\n1. Bake until flaky.\n#cookingtok #fyp\n" | node chefshelf-cli.mjs audit
```

### Exposed MCP Tools
1. `scale_recipe` — Scale servings cleanly while preserving mixed/Unicode fractions, ranges (`2–3 cloves`), and parenthetical dual weights (`1 cup (227 g)`).
2. `convert_recipe_units` — Convert US cups/tbsp/oz/lb ↔ Metric g/kg/ml/L using real culinary ingredient densities.
3. `build_grocery_list` — Group scaled ingredients into 6 supermarket aisles (`Produce`, `Dairy & Eggs`, `Meat & Seafood`, `Bakery & Grains`, `Pantry & Baking`, `Spices, Oils & Condiments`).
4. `parse_messy_recipe` — Clean pasted TikTok/YouTube captions (stripping hashtags, emojis, and link-in-bio filler) into structured ingredients, steps, and detected cooking timers.
5. `audit_recipe_gaps` — Pre-cook missing-detail auditor that catches unmeasured ingredients, untimed heat/rest steps, and missing oven temperatures before cooking starts.
