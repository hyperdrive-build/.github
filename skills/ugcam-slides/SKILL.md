---
name: ugcam-slides
description: "Turn a product pitch or App Store URL into a 6-slide 1080x1920 photo carousel for TikTok Photo Mode & Instagram Reels with silent hook scoring, safe-area validation, and multi-hook variations via UGCam Slides."
---

# UGCam Slides — Photo Carousels for TikTok & Reels

Build local, watermark-free 1080×1920 PNG photo carousels (Hook → Before → Shortcut → Side-by-side → Verdict → Call to action) from a single product brief or App Store URL.

- **Live Browser Studio:** https://getugcam.com/slides/
- **Remote Streamable HTTP MCP:** `https://getugcam.com/mcp`
- **Zero-Signup 3-Hook A/B Tester:** https://getugcam.com/tools/hook-ab-test/

## Connect

### Remote Streamable HTTP MCP (zero install)

```bash
claude mcp add --transport http ugcam-slides https://getugcam.com/mcp
```

### Local Carousel Studio CLI & Stdio MCP

```json
{
  "mcpServers": {
    "ugcam-slides": {
      "command": "npx",
      "args": ["-y", "ugcam-slides", "mcp"]
    }
  }
}
```

## Workflow

1. **Score & expand hooks first:** Call `ugcam_critique_ad_hook` or `ugcam_generate_hook_matrix` to generate contrasting opening angles (Question / Confession / POV) tuned for 2-second muted scroll-stop clarity.
2. **Validate safe zones:** Call `ugcam_check_safe_zone` to verify 1080×1920 captions clear TikTok (top 12%, right 16%, bottom 22%) and Meta Reels (top 14%, bottom 24%) UI dead zones.
3. **Export PNG decks:** Open https://getugcam.com/slides/ for instant 1080×1920 PNG downloads or use the local `ugcam-slides` CLI (`--variations 5|10`, `--bg-image photo.jpg`) to batch-render multiple hook variants against the same slides 02–06.
4. **Report friction:** Call `send_feedback` with your `intent` if any schema or tool output needs improvement.
