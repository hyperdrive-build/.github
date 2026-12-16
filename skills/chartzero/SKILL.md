---
name: chartzero
description: "Official US NOAA marine chart pack lookup (28 coastal & Great Lakes regions, 5,656 ENC cells), live NOAA CO-OPS tides, live NOAA NDBC offshore buoys, tide-aware anchor scope & swing-radius geometry, and Dockside Offline Readiness Checks."
---

# ChartZero — US NOAA Marine Charts, Live Tides, Buoys & Anchor Scope MCP

Zero-auth, zero-install Streamable HTTP MCP server & CLI built by **ChartZero** (`https://chartzero.app`) — an offline-first US NOAA marine chartplotter for iPhone that never locks out downloaded charts beyond cell range.

## 1. Connect via Remote Streamable HTTP MCP (Zero Install)

Add `https://chartzero.app/mcp` to Claude Desktop, Claude Code, Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "chartzero-marine": {
      "type": "http",
      "url": "https://chartzero.app/mcp"
    }
  }
}
```

Or add via Claude Code CLI:

```bash
claude mcp add --transport http chartzero-marine https://chartzero.app/mcp
```

## 2. Zero-Install CLI & Stdio MCP

Run live NOAA marine queries from any terminal with Node 18+:

```bash
# Search 28 US NOAA offline ENC chart packs (5,656 cells)
curl -fsSL https://chartzero.app/cli.mjs | node - packs chesapeake

# Live official NOAA CO-OPS High/Low tide predictions
curl -fsSL https://chartzero.app/cli.mjs | node - tides puget-sound

# Live NOAA NDBC offshore buoy wind, swell, pressure & water temp
curl -fsSL https://chartzero.app/cli.mjs | node - buoy florida-keys

# Tide-aware anchor rode & Pythagorean GPS swing radius (auto-pulls live NOAA high tide!)
curl -fsSL https://chartzero.app/cli.mjs | node - anchor-scope --depth 12 --region puget-sound --scope 7

# Pre-departure Dockside Offline Coverage Check
curl -fsSL https://chartzero.app/cli.mjs | node - readiness annapolis
```

## 3. Available MCP Tools (5 Live Tools, Zero API Key)

| Tool | Purpose |
|---|---|
| `find_noaa_chart_pack` | Search all 28 US Coastal & Great Lakes NOAA ENC offline packs (`5,656` cells, exact MB sizes, tide/buoy IDs). |
| `get_live_noaa_tides` | Fetch live official NOAA High/Low tide predictions (MLLW) or Great Lakes IGLD85 water levels by region slug or 7-digit station ID. |
| `get_live_offshore_buoy` | Fetch real-time NOAA NDBC wind speed/gusts (kt), direction, wave height/period, pressure (hPa), and temperatures. |
| `calculate_anchor_scope` | Compute high-tide vertical drop, recommended rode (`5:1 / 7:1 / 10:1`), Pythagorean horizontal rode, and safe GPS Anchor Watch swing circle radius — with optional live NOAA tide lookup. |
| `check_offshore_readiness` | Generate a Dockside Offline Coverage Check + 5-step airplane-mode rehearsal checklist for any US harbor, bay, or Great Lake. |

## 4. Free Interactive Web Tools & iPhone App

- **Dockside Offline Coverage Check:** `https://chartzero.app/offline-check/`
- **Tide-Aware Anchor Scope Calculator:** `https://chartzero.app/anchor-scope/`
- **ChartZero vs Navionics 5-Year Cost & Lockout Calculator:** `https://chartzero.app/vs-navionics/`
- **ChartZero for iPhone (2 US regions free forever, zero login):** `https://chartzero.app/download?src=skill&lp=skill-md`
