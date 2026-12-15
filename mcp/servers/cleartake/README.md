# ClearTake — Screen Demo Zoom & Step Guides

Plan spring auto-zoom timelines, generate SRT captions, and build visual step guides via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/cleartake`
- **Streamable HTTP Endpoint:** `https://cleartakevideo.com/mcp` (zero auth, zero installation)
- **Website:** [`https://cleartakevideo.com/`](https://cleartakevideo.com/)
- **Agent Skill Manifest:** [`https://cleartakevideo.com/SKILL.md`](https://cleartakevideo.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://cleartakevideo.com/.well-known/mcp/server-card.json`](https://cleartakevideo.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http cleartake https://cleartakevideo.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "cleartake": {
      "url": "https://cleartakevideo.com/mcp"
    }
  }
}
```

## Live Tools (6)

- `cleartake_spring_zoom_plan` — Compute ClearTake's critically-damped 60fps spring-camera auto-zoom trajectory (k=210, c=29, zero viewport clipping) from normalized click w
- `cleartake_step_guide_build` — Generate a clean, reader-ready offline Markdown + standalone HTML visual step guide from click steps, with optional single-step screenshot r
- `cleartake_srt_generate` — Generate standards-compliant SubRip (.srt) captions synchronized to trim bounds and collapsed filler/silence cuts (matching ClearTake native
- `cleartake_webcam_keystroke_recipe` — Compute dynamic auto-shrinking Webcam PiP geometry (1.0x -> 0.68x during spring zoom + cursor-proximity dodge) and privacy-safe Keystroke HU
- `cleartake_savings_compare` — Calculate exact 2026 ClearTake one-time license cost ($79 Indie / $149 Pro Studio / $299 Team) vs recurring subscriptions (Screen Studio, Sc
- `cleartake_info_and_install` — Get ClearTake's verified Apple-notarized macOS DMG URL & SHA-256, 1-line terminal installer, Homebrew Cask, free zero-upload browser tools,
