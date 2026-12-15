# ChartZero — NOAA Marine Charts, Tides & Buoys

Query live NOAA tide predictions, offshore buoys, and US coastal nautical chart packs via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/chartzero`
- **Streamable HTTP Endpoint:** `https://chartzero.app/mcp` (zero auth, zero installation)
- **Website:** [`https://chartzero.app/`](https://chartzero.app/)
- **Agent Skill Manifest:** [`https://chartzero.app/SKILL.md`](https://chartzero.app/SKILL.md)
- **SEP-1649 Server Card:** [`https://chartzero.app/.well-known/mcp/server-card.json`](https://chartzero.app/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http chartzero https://chartzero.app/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "chartzero": {
      "url": "https://chartzero.app/mcp"
    }
  }
}
```

## Live Tools (5)

- `find_noaa_chart_pack` — Search ChartZero’s 28 official US Coastal & Great Lakes NOAA ENC offline chart packs (5,656 cells total) by harbor, city, bay, lake, or stat
- `get_live_noaa_tides` — Fetch live official NOAA CO-OPS High/Low tide predictions (MLLW) or Great Lakes IGLD85 water levels for any US region slug or 7-digit NOAA s
- `get_live_offshore_buoy` — Fetch live NOAA NDBC offshore buoy telemetry (wind speed/gusts in knots, direction, wave height/period, pressure hPa, water & air temperatur
- `calculate_anchor_scope` — Calculate tide-safe anchor rode length and Pythagorean GPS Anchor Watch swing circle radius. Optionally pass a US region or NOAA station ID
- `check_offshore_readiness` — Run a pre-departure Dockside Offline Coverage Check for any US coastal harbor or Great Lake, returning exact NOAA ENC cell counts, pack down
