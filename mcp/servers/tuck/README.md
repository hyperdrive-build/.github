# Tuck — Exact-MB Video Bitrate & Upload Limits

Calculate exact target-MB video bitrates, check platform upload limits, and estimate savings.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/tuck`
- **Streamable HTTP Endpoint:** `https://tuckvideo.com/mcp` (zero auth, zero installation)
- **Website:** [`https://tuckvideo.com/`](https://tuckvideo.com/)
- **Agent Skill Manifest:** [`https://tuckvideo.com/SKILL.md`](https://tuckvideo.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://tuckvideo.com/.well-known/mcp/server-card.json`](https://tuckvideo.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http tuck https://tuckvideo.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "tuck": {
      "url": "https://tuckvideo.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `tuck_calculate_bitrate` — Calculate exact video bitrate, resolution/fps cap, and a ready-to-run two-pass ffmpeg command to fit a video under a target MB limit (GitHub
- `tuck_check_upload_limits` — Return verified official video upload limits for GitHub, Discord, iCloud Mail, Gmail, Outlook, WhatsApp, X, and Slack, and grade whether a f
- `tuck_estimate_iphone_storage_savings` — Estimate how many gigabytes of iPhone video storage can be reclaimed offline without deleting videos across Tuck's Smaller, Balanced, and Be
- `tuck_pick_preset` — Recommend whether a video already fits its destination cap or which Tuck exact-MB preset (Small 8 MB, Discord 20 MB, Email 25 MB, WhatsApp 5
- `tuck_app_guide` — Get structured product facts, exact-MB benchmark results, zero-upload browser tools, local CLI/MCP setup, and App Store link for Video Size
