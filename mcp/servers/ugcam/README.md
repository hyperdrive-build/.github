# UGCam — UGC Ad Hook Matrix & Safe Zones

Generate UGC video ad hook matrices, critique opening lines, and validate 9:16 safe zones via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/ugcam`
- **Streamable HTTP Endpoint:** `https://getugcam.com/mcp` (zero auth, zero installation)
- **Website:** [`https://getugcam.com/`](https://getugcam.com/)
- **Agent Skill Manifest:** [`https://getugcam.com/SKILL.md`](https://getugcam.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://getugcam.com/.well-known/mcp/server-card.json`](https://getugcam.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http ugcam https://getugcam.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "ugcam": {
      "url": "https://getugcam.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `ugcam_generate_hook_matrix` — Generate a 5x3 Agency Batch-Hook Matrix (5 contrasting opening angles x 3 creators = 15 Meta Ads Manager filenames, CSV manifest, and a live
- `ugcam_critique_ad_hook` — Score a silent 9:16 UGC ad opening hook (0-100) for 2-second muted scroll-stop clarity, specificity, and TikTok/Meta safe-zone fit, then ret
- `ugcam_check_safe_zone` — Validate whether a 9:16 UGC opening caption clears TikTok (top 12%, right 16%, bottom 22%) and Meta Reels (top 14%, bottom 24%) UI dead zone
- `ugcam_build_ab_test_url` — Build a zero-signup, shareable 3-hook comprehension test URL (https://getugcam.com/tools/hook-ab-test#...) so founders or creator groups can
- `ugcam_estimate_ad_cost` — Compare 12-month cloud AI UGC spend (Arcads $2.31-$8.80/clip, HeyGen $1.93-$5.80/clip) against UGCam local Apple Silicon generation ($79 onc
