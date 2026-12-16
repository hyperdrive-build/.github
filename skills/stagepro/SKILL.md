---
name: stagepro
description: "Zero-install CLI & 5-tool MCP server for residential real estate compliance and floor-plan workflows: California AB 723 (CA B&P Code § 10140.8) & CRMLS Rule 11.5.2 disclosures, ANSI Z765-2021 GLA & <5 ft sloped-ceiling m"
---

# StagePro CLI & MCP Skill (`stageproapp.com/SKILL.md`)

100% local, zero-dependency Node.js CLI & JSON-RPC 2.0 stdio MCP server. No API keys, no uploads, `$0` COGS.

## Quick Start (Zero-Install CLI)

```bash
curl -sS https://stageproapp.com/cli.mjs -o /tmp/stagepro.mjs

# 1. Generate CA AB 723 MLS public remarks, stamp & paired filenames
node /tmp/stagepro.mjs ab723 --staging --twilight --rooms "Living Room,Exterior"

# 2. Calculate ANSI Z765-2021 Above-Grade GLA vs. <5 ft sloped & below-grade exclusions
node /tmp/stagepro.mjs gla --rooms '[{"name":"Living","level":"Level 1","length":22,"width":18,"sloped":0},{"name":"Primary","level":"Level 2","length":20,"width":16,"sloped":32},{"name":"Patio","level":"Patio","length":16,"width":10}]'

# 3. Export an 8-layer AutoCAD R12 .dxf floor plan (add --visual-only to strip room dimensions for MLS)
node /tmp/stagepro.mjs dxf --address "742 Laurel Canyon Dr" --rooms '[{"name":"Living","x":0,"y":0,"width":22,"depth":18}]' --visual-only

# 4. Estimate staging & floor plan savings vs. BoxBrownie / CubiCasa vendor rates
node /tmp/stagepro.mjs roi --listings 8 --staging 6 --twilight 2 --plans 1

# 5. Audit staged + original photo filenames against CRMLS Rule 11.5.2 pairing rules
node /tmp/stagepro.mjs pair-check --files "01a-Living-Staged.jpg,01b-Living-Original.jpg"
```

## Model Context Protocol (MCP) Server Setup (Claude Desktop / Cursor / Windsurf)

### Option A — Remote Streamable HTTP (Zero Install)
Connect any Streamable HTTP MCP client directly to:
- **Endpoint:** `https://stageproapp.com/mcp` (`POST` JSON-RPC 2.0, `GET` discovery metadata, `2025-03-26` protocol, `$0`, no API key required)
- **MCP Server Card:** `https://stageproapp.com/.well-known/mcp/server-card.json` (also mirrored at `/.well-known/mcp.json`)

```json
{
  "mcpServers": {
    "stagepro": {
      "url": "https://stageproapp.com/mcp"
    }
  }
}
```

### Option B — Local Stdio MCP (100% Offline)
Download `/tmp/stagepro.mjs` once (or vendor `cli.mjs` locally), then register:

```json
{
  "mcpServers": {
    "stagepro": {
      "command": "node",
      "args": ["/tmp/stagepro.mjs", "mcp"]
    }
  }
}
```

### Exposed MCP Tools
1. `ab723_disclosure` — CA AB 723 (`CA B&P § 10140.8`) & CRMLS Rule 11.5.2 disclosure remarks, caption stamp, and paired file plan.
2. `ansi_gla_calculate` — Exact ANSI Z765-2021 Above-Grade GLA vs. `<5 ft` sloped ceiling, below-grade basement, and exterior exclusions (`sq ft` or `m²`).
3. `dxf_floorplan_generate` — 8-layer AutoCAD R12 `.dxf` (`WALLS`, `EXCLUDED`, `SLOPED_EXCLUSION`, `DOORS`, `WINDOWS`, `ROOMS`, `DIMENSIONS`, `ANNOTATIONS`) with optional `visualOnly: true`.
4. `staging_roi_estimate` — Compares StagePro's `$0` offline floor plans + optimal StoreKit 2 credit tier against outsourced staging & floor-plan rates.
5. `ab723_pair_check` — Validates `01a-...-Staged.jpg` + `01b-...-Original.jpg` pairing compliance for MLS uploads.
6. `multi_angle_style_lock` — Generates a deterministic Multi-Angle Room Style Lock anchor, structural geometry-lock directives (walls, windows, beams, flooring), and paired AB 723 filenames across multiple views of the same room.

## Browser Tools & Companion iOS App
- Browser AB 723 Photo Stamper (100% local Canvas): https://stageproapp.com/tools/ab723-photo-stamper/
- Browser AB 723 Remarks & ANSI Z765 GLA Calculator: https://stageproapp.com/tools/ab723-ansi/
- Browser Staging & Floor Plan ROI Calculator: https://stageproapp.com/tools/staging-roi-calculator/
- 2-Page Sample ANSI Z765 Floor Plan PDF: https://stageproapp.com/sample-floor-plan.pdf
- iOS & iPadOS App: https://stageproapp.com/ (unlimited free offline LiDAR ANSI Z765 floor plans + metered cloud AI staging via StoreKit 2, no free trials).
