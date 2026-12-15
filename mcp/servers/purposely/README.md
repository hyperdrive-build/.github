# Purposely — Focus Recovery & Study Rooms

Rebuild interrupted focus blocks, create synced study rooms, and generate study-group drills.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/purposely`
- **Streamable HTTP Endpoint:** `https://purposelyfocus.com/mcp` (zero auth, zero installation)
- **Website:** [`https://purposelyfocus.com/`](https://purposelyfocus.com/)
- **Agent Skill Manifest:** [`https://purposelyfocus.com/SKILL.md`](https://purposelyfocus.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://purposelyfocus.com/.well-known/mcp/server-card.json`](https://purposelyfocus.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http purposely https://purposelyfocus.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "purposely": {
      "url": "https://purposelyfocus.com/mcp"
    }
  }
}
```

## Live Tools (6)

- `purposely_rebuild_interrupted_block` — Rebuild an interrupted focus session into a realistic 3-step plan (re-entry anchor, finishable slice, wrap bookmark) scaled to exact remaini
- `purposely_create_synced_study_room` — Create a zero-account, camera-free synchronized body-doubling visual timer link where everyone sees the exact same shrinking gold arc down t
- `purposely_study_group_drill` — Generate a ready-to-run 10-second setup + synchronized body-doubling room link for an ADHD/student interruption-and-resume study drill.
- `purposely_compare_2026_blockers` — Return verified 2026 US pricing, free-tier, strict-mode, and emergency-exit comparison across Purposely, Opal, Freedom, one sec, Time Timer,
- `purposely_recommend_focus_block` — Recommend an optimal visual timer duration (15/25/45/50m), Gentle vs Strict mode, and ready-to-click Purposely timer link for a given task a
- `purposely_ios_shortcuts_guide` — Return setup instructions for Purposely native iOS 18+ Action Button, Siri, and Apple Shortcuts AppIntents (Start Focus, Check Focus Status,
