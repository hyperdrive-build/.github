---
name: halvi
description: "Zero-auth, zero-retention Remote Streamable HTTP MCP server for Halvi's 11 physically-modeled film stocks (Kodak Gold, CineStill 800T halation, Tri-X Mono, Classic Chrome, Portra 400 6x6, Polaroid SX-70, 2004 CCD) and clickable halvi://recipe?... live viewfinder deep links."
---

# Halvi — 35mm Film Stock & Live Recipe MCP

Zero-auth, zero-retention Remote Streamable HTTP MCP server for Halvi's 11 physically-modeled film stocks (Kodak Gold, CineStill 800T halation, Tri-X Mono, Classic Chrome, Portra 400 6x6, Polaroid SX-70, 2004 CCD) and clickable halvi://recipe?... live viewfinder deep links.

- Homepage: https://halvicam.com/
- Film Border Generator: https://halvicam.com/tools/film-border-generator/
- Remote Streamable HTTP MCP: `https://halvicam.com/mcp`

## Connect

```sh
claude mcp add --transport http halvi https://halvicam.com/mcp
```

## Tools

- `halvi_list_film_stocks` — List Halvi's 11 physically-modeled 35mm, medium-format, instant, and CCD film stocks with real sensitometric traits (halation, grain, bloom, aspect ratio, free vs Pro tier).
- `halvi_recommend_film_stock` — Recommend the best Halvi film stocks for a lighting condition, subject, and mood, plus generate a calibrated clickable halvi://recipe?... live viewfinder deep link.
- `halvi_build_recipe_link` — Generate a validated, clickable halvi://recipe?... deep link (matching Halvi's iOS FilmRecipes.swift codec) that saves a custom film recipe and arms it live at 60fps in Halvi's viewfinder.
- `halvi_parse_recipe_link` — Decode and validate any halvi://recipe?... deep link into human-readable darkroom specs (stock, exposure EV, warmth, film strength, date stamp, film flaws, and tier).
- `halvi_compare_film_stocks` — Compare 2 to 4 Halvi film stocks side-by-side across aspect format, color temp, saturation, halation, grain, bloom, vignette, and best shooting conditions.
- `halvi_app_guide` — Get structured product facts, 11-stock breakdown, free-forever tier details, zero-upload Browser Film Lab & 35mm Border Generator URLs, and App Store link for Halvi: 35mm Film Camera.
