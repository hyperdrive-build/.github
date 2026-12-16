---
name: screenview
description: "1-URL Remote Streamable HTTP MCP server (/mcp) + zero-install macOS Screen Sharing & Tailscale CLI (/cli.mjs) for Screen View (free 60 fps iOS/iPadOS Mac remote desktop client)."
---

# Screen View (`screenviewapp.com`) — CLI & MCP Skill

Use Screen View's zero-dependency CLI & stdio MCP server to inspect a Mac's built-in **Screen Sharing** (port `5900`), **Tailscale** tailnet connectivity, headless Mac mini display/sleep readiness, and 60 fps HEVC bandwidth estimates — with zero Mac helper daemon required.

## 1-URL Remote Streamable HTTP MCP Server (Recommended — Zero Local Runtime)

Connect Claude Code, Claude.ai Connectors, Cursor, Windsurf, or any MCP client directly to our stateless 5-tool remote endpoint:

```bash
claude mcp add --transport http screenview https://screenviewapp.com/mcp
```

Or in `.mcp.json` / Cursor MCP config:

```json
{
  "mcpServers": {
    "screenview": {
      "type": "http",
      "url": "https://screenviewapp.com/mcp"
    }
  }
}
```

### Remote HTTP MCP Tools (5)

| Tool | Purpose |
|---|---|
| `screenview_mac_setup_commands` | Generates copyable macOS Screen Sharing (`lsof :5900`), Bonjour, Tailscale MagicDNS, and headless Mac mini display/sleep readiness commands. |
| `screenview_diagnose_connection` | Deterministic root-cause fixes for headless black screen, Wi-Fi → 5G drops, Bonjour discovery, port 5900 firewall, legacy RFB lag, and macOS auth issues. |
| `screenview_bandwidth_planner` | Computes 60 fps Apple High Performance HEVC vs legacy RFB VNC bitrate (Mbps) and cellular GB/hr for 1080p/1440p/4K/5K workloads. |
| `screenview_compare_clients` | Factual 2026 matrix comparing Screen View (Free) vs Screens 5 ($24.99–$29.99/yr), Jump Desktop ($14.99 + helper), and RealVNC. |
| `screenview_deeplink_builder` | Builds ready-to-tap `screenview://` and `vnc://` connection URIs for iOS Shortcuts, Raycast, Obsidian, and agent runbooks. |

## Local macOS Audit CLI & Stdio MCP (`/cli.mjs`, Zero Install)

```bash
# 1. Run a read-only macOS Screen Sharing & Tailscale readiness check
curl -sS https://screenviewapp.com/cli.mjs | node --input-type=module - --check

# 2. Estimate 60 fps HEVC vs legacy VNC mobile data usage
curl -sS https://screenviewapp.com/cli.mjs | node --input-type=module - --bandwidth --res 1440 --work code --fps 60 --mins 45

# 3. Diagnose a specific remote Mac issue (wifi | headless | handoff | blurry)
curl -sS https://screenviewapp.com/cli.mjs | node --input-type=module - --diagnose handoff
```

## Add as an MCP Server (Claude Code / Cursor / Codex)

```bash
claude mcp add screenview -- sh -c 'curl -sS https://screenviewapp.com/cli.mjs | node --input-type=module - --mcp'
```

Or in `.mcp.json` / Cursor MCP config:

```json
{
  "mcpServers": {
    "screenview": {
      "command": "sh",
      "args": ["-c", "curl -sS https://screenviewapp.com/cli.mjs | node --input-type=module - --mcp"]
    }
  }
}
```

## Exposed MCP Tools (4)

| Tool | Purpose |
|---|---|
| `check_mac_screen_sharing` | Read-only local macOS audit of port 5900 (`lsof`), Tailscale IPv4, `pmset` wake-on-network, and active displays. |
| `generate_setup_commands` | Generates copyable read-only Terminal diagnostics & optional `caffeinate` commands for Mac Studio, headless Mac mini, or MacBook. |
| `estimate_remote_bandwidth` | Computes Apple High Performance 60 fps HEVC Mbps & session GB vs legacy RFB VNC for 1080p/1440p/4K workloads. |
| `diagnose_remote_symptom` | Deterministic troubleshooting steps for Wi-Fi Bonjour discovery, headless Mac mini black screen, Wi-Fi → 5G handoff, and blurry text/low FPS. |

## Links

- **Free iPad & iPhone App (Zero Subscriptions, Zero Helper App):** https://apps.apple.com/app/id6840185544
- **Interactive Web Utility:** https://screenviewapp.com/tools/mac-setup-check/
- **Tailscale & Wi-Fi → 5G Handoff Guide:** https://screenviewapp.com/guides/tailscale-remote-mac/#handoff
- **Compare vs Screens 5:** https://screenviewapp.com/compare/screens-5-alternative/
- **Compare vs Jump Desktop:** https://screenviewapp.com/compare/jump-desktop-alternative/
