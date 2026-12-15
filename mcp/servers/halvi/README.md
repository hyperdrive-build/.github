# Halvi — 35mm Film Stock & Camera Recipes

Browse 35mm film stocks, get lighting-matched recommendations, and build shareable film recipes.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/halvi`
- **Streamable HTTP Endpoint:** `https://halvicam.com/mcp` (zero auth, zero installation)
- **Website:** [`https://halvicam.com/`](https://halvicam.com/)
- **SEP-1649 Server Card:** [`https://halvicam.com/.well-known/mcp/server-card.json`](https://halvicam.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http halvi https://halvicam.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "halvi": {
      "url": "https://halvicam.com/mcp"
    }
  }
}
```

## Live Tools (6)

- `halvi_list_film_stocks` — List Halvi's 11 physically-modeled 35mm, medium-format, instant, and CCD film stocks with real sensitometric traits (halation, grain, bloom,
- `halvi_recommend_film_stock` — Recommend the best Halvi film stocks for a lighting condition, subject, and mood, plus generate a calibrated clickable halvi://recipe?... li
- `halvi_build_recipe_link` — Generate a validated, clickable halvi://recipe?... deep link (matching Halvi's iOS FilmRecipes.swift codec) that saves a custom film recipe
- `halvi_parse_recipe_link` — Decode and validate any halvi://recipe?... deep link into human-readable darkroom specs (stock, exposure EV, warmth, film strength, date sta
- `halvi_compare_film_stocks` — Compare 2 to 4 Halvi film stocks side-by-side across aspect format, color temp, saturation, halation, grain, bloom, vignette, and best shoot
- `halvi_app_guide` — Get structured product facts, 11-stock breakdown, free-forever tier details, zero-upload Browser Film Lab & 35mm Border Generator URLs, and
