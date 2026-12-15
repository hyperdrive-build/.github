# Screen View — Remote Mac & Tailscale Setup

Generate Mac Screen Sharing setup commands, diagnose VNC issues, and plan 60 fps bandwidth.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/screenview`
- **Streamable HTTP Endpoint:** `https://screenviewapp.com/mcp` (zero auth, zero installation)
- **Website:** [`https://screenviewapp.com/`](https://screenviewapp.com/)
- **Agent Skill Manifest:** [`https://screenviewapp.com/SKILL.md`](https://screenviewapp.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://screenviewapp.com/.well-known/mcp/server-card.json`](https://screenviewapp.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http screenview https://screenviewapp.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "screenview": {
      "url": "https://screenviewapp.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `screenview_mac_setup_commands` — Generate copyable read-only macOS Terminal commands to verify Apple Screen Sharing (port 5900), Tailscale MagicDNS/IPv4 connectivity, wake-o
- `screenview_diagnose_connection` — Diagnose common macOS Screen Sharing / VNC / Tailscale issues (headless black screen, Wi-Fi to 5G drop, Bonjour not found, port 5900 closed,
- `screenview_bandwidth_planner` — Calculate realistic Apple High Performance 60 fps HEVC vs legacy RFB VNC bitrate (Mbps) and cellular data consumption (GB/hr and per session
- `screenview_compare_clients` — Return a factual 2026 comparison of iOS/iPadOS Mac remote desktop apps (Screen View vs Screens 5 vs Jump Desktop vs RealVNC Viewer) covering
- `screenview_deeplink_builder` — Generate ready-to-tap screenview:// and vnc:// connection URIs for Raycast, iOS Shortcuts, Obsidian, or agent runbooks that open a specific
