---
name: miter
description: "Zero-auth remote Streamable HTTP MCP server (https://miter.build/mcp) + offline local CLI/MCP for architectural blueprint scale parsing, CSV bid-revision auditing, and interior/concrete/roofing/framing material BOMs."
---

# Miter — Remote Construction Estimating MCP & Offline PDF Takeoff

## Zero-Auth Remote MCP Server (Instant — No Install, No API Key)

Connect any MCP-compatible client (Claude Desktop, Claude Code, Cursor, Codex, Antigravity) directly to Miter's stateless Streamable HTTP endpoint:

- **MCP Endpoint:** `https://miter.build/mcp`
- **SEP-1649 Server Card:** `https://miter.build/.well-known/mcp/server-card.json`
- **Authentication:** None (zero retention, stateless edge execution)

### 6 Deterministic Remote Tools
1. `miter_parse_scale` — Parse US architectural (`1/4"=1'-0"`, `3/16"=1'`, half-size 11×17) or ISO metric (`1:50`, `1:100`) scale strings, detect scale conflicts, and convert paper measurements to real feet/meters/SF.
2. `miter_compare_bids` — Diff two CSV bid schedules (verified on 218 DOT bid pairs), catching unchanged-quantity material substitutions (e.g. PVC → ductile iron), summary-row double-counts, and penny-accurate net cost impact.
3. `miter_estimate_interior` — Deterministic flooring (+waste), drywall sheets (`4×8/4×10/4×12` with openings deducted), 2-coat paint gallons, and 4" baseboard trim.
4. `miter_estimate_concrete` — Slab & footing cubic yards (CY), `#4` rebar sticks (18" O.C. + 10% lap), 80-lb bags, and ready-mix cost.
5. `miter_estimate_roofing` — Pitch-adjusted sloped area (`3/12–12/12`), roofing squares, shingle bundles, synthetic underlayment rolls, and ridge cap.
6. `miter_estimate_framing` — Wall studs (`16"`/`24"` O.C. + corners/openings), 16' double-top & bottom plates, and 4×8 OSB sheathing sheets.

## Local Offline PDF CAD Takeoff CLI & Stdio MCP

For local PDF blueprint vector extraction (zero cloud uploads):

```bash
curl -fsSLO https://miter.build/downloads/miter-cli.tar.gz
tar -xzf miter-cli.tar.gz && cd miter-cli
npm install && npm link
takeoff inspect bid-set.pdf --page 1
takeoff extract bid-set.pdf --scale "1/4=1'" --json
takeoff bom bid-set.pdf --page all --csv estimate.csv
```

Start the local stdio MCP server at `miter-cli/mcp.mjs` to run `takeoff_extract` and `takeoff_bom` directly on local PDF files.

## Free Browser Tools (Zero Signup, Zero Upload)
- Live CAD Blueprint PDF Takeoff Workbench: https://miter.build/
- 6-Line Bid Revision Challenge: https://miter.build/revision-check/
- Bid Schedule CSV Diff & Change Log Exporter: https://miter.build/revision-check/compare/
- Blueprint Scale Calculator: https://miter.build/blueprint-scale-calculator/
- Blueprint Area Calculator: https://miter.build/blueprint-area-calculator/
- Drywall & Flooring BOM Calculator: https://miter.build/drywall-flooring-takeoff-calculator/
- Concrete Slab & Rebar Calculator: https://miter.build/trades/concrete-takeoff/
- Roofing Pitch & Squares Calculator: https://miter.build/trades/roofing-takeoff/
- Wall Framing Stud & Sheathing Calculator: https://miter.build/trades/framing-takeoff/
- Electrical, Plumbing/HVAC, Masonry & Sitework Calculators: https://miter.build/trades/electrical-takeoff/ · https://miter.build/trades/plumbing-hvac-takeoff/ · https://miter.build/trades/masonry-block-takeoff/ · https://miter.build/trades/sitework-excavation-takeoff/
- Miter vs STACK, PlanSwift & Bluebeam Comparisons: https://miter.build/compare/

## Pricing & Commercial Licenses
- Founding Estimator Lifetime (1 seat, up to 3 devices): $199 one-time
- Solo Annual (1 seat): $299/yr
- Estimating Crew (5 seats): $79/mo
- Enterprise & Security: https://miter.build/enterprise/ · https://miter.build/security/
- Support: support@miter.build · plantakeoff@hyperdrive.build
