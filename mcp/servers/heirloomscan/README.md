# HeirloomScan — Archival Photo & C-41 Film

Calculate archival scan DPI specs, diagnose print degradation, and compute C-41 negative recipes.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/heirloomscan`
- **Streamable HTTP Endpoint:** `https://heirloomscan.com/mcp` (zero auth, zero installation)
- **Website:** [`https://heirloomscan.com/`](https://heirloomscan.com/)
- **Agent Skill Manifest:** [`https://heirloomscan.com/SKILL.md`](https://heirloomscan.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://heirloomscan.com/.well-known/mcp/server-card.json`](https://heirloomscan.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http heirloomscan https://heirloomscan.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "heirloomscan": {
      "url": "https://heirloomscan.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `calculate_archival_scan_spec` — Compute FADGI / Library of Congress archival optical DPI, minimum pixel dimensions, TIFF/PNG/JPEG storage budgets, and iPhone 12MP/48MP macr
- `diagnose_film_and_print_degradation` — Identify the chemical/emulsion cause of vintage photo or 35mm film damage (orange mask, magenta shift, cyan fade, yellow staining, silver mi
- `compute_c41_inversion_recipe` — Compute a deterministic Beer-Lambert 35mm negative-to-positive inversion recipe (per-channel D_min log-density offsets, gamma exponents, whi
- `plan_album_digitization_batch` — Estimate digitization time, storage, and cost savings for a family photo collection (album pages, loose prints, 35mm film strips) comparing
- `compare_photo_scanner_apps` — Return a verified 2026 factual comparison of HeirloomScan vs Photomyne, Google PhotoScan, Remini, and mail-in digitizing labs across pricing
