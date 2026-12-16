---
name: ugcam
description: "Generate 5x3 silent UGC ad hook matrices, validate TikTok & Meta Reels 9:16 safe zones, build shareable 3-hook comprehension test links, and compare local Mac vs cloud AI UGC ad costs — zero install via CLI or stdio MCP "
---

# UGCam Agent Skill, Remote MCP & Zero-Install CLI

Use this skill whenever a developer, founder, or marketer needs **silent 9:16 UGC ad opening hooks** (Question, Confession, POV, Skeptic Flip, Before/After), **hook scroll-stop critiques**, **Meta Ads Manager `hook01_creatorA_9x16.mp4` manifests**, **TikTok / Meta Reels safe-zone validation**, or **shareable 3-hook comprehension test links** — with zero signup and zero cloud API keys.

## 1. Zero-Install Remote MCP Server (Streamable HTTP — Claude · Cursor · Smithery · Glama)

Connect directly over HTTPS with zero local files or Node setup:

- **Endpoint:** `https://getugcam.com/mcp` (JSON-RPC 2.0 Streamable HTTP)
- **SEP-1649 Server Card:** `https://getugcam.com/.well-known/mcp/server-card.json`
- **Live Interactive Playground:** `https://getugcam.com/tools/ugc-mcp`

```json
{
  "mcpServers": {
    "ugcam": {
      "type": "http",
      "url": "https://getugcam.com/mcp"
    }
  }
}
```

Exposed tools (5):
- `ugcam_generate_hook_matrix` — 5 contrasting angles × 3 locked creators = 15 Meta Ads Manager rows, CSV manifest, and live browser preview links
- `ugcam_critique_ad_hook` — scores a draft opening hook (0–100) for <2s muted clarity, specificity & safe-zone fit, and rewrites 3 sharper Question/Confession/POV variants + live 3-hook poll URL
- `ugcam_check_safe_zone` — 1080×1920 TikTok (top 12%, right 16%, bottom 22%) & Meta Reels (top 14%, bottom 24%) dead-zone verification
- `ugcam_build_ab_test_url` — generates a zero-signup shareable `https://getugcam.com/tools/hook-ab-test#...` comprehension poll URL
- `ugcam_estimate_ad_cost` — compares Arcads (`$2.31–$8.80/clip`) & HeyGen (`$1.93–$5.80/clip`) vs `$0/clip` local Apple Silicon generation

## 2. Zero-Install CLI & Local Stdio MCP (Node 18+, Zero Dependencies)

Run any command directly over HTTPS with no npm install:

```bash
# Generate a 5x3 Agency Hook Matrix (15 Meta Ads Manager filenames + CSV + shareable 3-hook test URL)
curl -sSL https://getugcam.com/cli.mjs | node - hooks "Vekla: stops my alarm until I scan my coffee mug"

# Export directly as Meta Ads CSV
curl -sSL https://getugcam.com/cli.mjs | node - hooks "Vekla: stops my alarm until I scan my coffee mug" --csv > meta-ads-manifest.csv

# Check 9:16 TikTok & Meta Reels UI safe-zone clearance
curl -sSL https://getugcam.com/cli.mjs | node - safezone "Wait, I spent how much on takeout?" --platform meta

# Estimate 12-month cloud AI UGC savings (Arcads / HeyGen vs $0/clip local Mac)
curl -sSL https://getugcam.com/cli.mjs | node - cost 60

# Build a shareable 3-hook comprehension test link for Slack / Discord / X
curl -sSL https://getugcam.com/cli.mjs | node - ab-link "MyApp" "Hook A" "Hook B" "Hook C"
```

## 2. Stdio MCP Server (Claude Code · Codex · Cursor · Windsurf)

Save `cli.mjs` locally once and register it as a standard stdio MCP server:

```bash
mkdir -p ~/.local/bin && curl -sSL https://getugcam.com/cli.mjs -o ~/.local/bin/ugcam-cli.mjs && chmod +x ~/.local/bin/ugcam-cli.mjs
```

Add to your MCP config (`~/.claude.json`, `.mcp.json`, or Cursor MCP settings):

```json
{
  "mcpServers": {
    "ugcam": {
      "command": "node",
      "args": ["~/.local/bin/ugcam-cli.mjs", "mcp"]
    }
  }
}
```

Exposed MCP tools:
- `ugcam_generate_hook_matrix` — 5 contrasting angles × 3 locked creators = 15 Meta Ads Manager rows, CSV manifest, and live browser preview links
- `ugcam_check_safe_zone` — 1080×1920 TikTok (top 12%, right 16%, bottom 22%) & Meta Reels (top 14%, bottom 24%) dead-zone verification
- `ugcam_build_ab_test_url` — generates a zero-signup shareable `https://getugcam.com/tools/hook-ab-test#...` comprehension poll URL
- `ugcam_estimate_ad_cost` — compares Arcads (`$2.31–$8.80/clip`) & HeyGen (`$1.93–$5.80/clip`) vs `$0/clip` local Apple Silicon generation

## 3. Free Browser Tools (Zero Signup · Zero Server Upload)

- **3-Hook Batch Video Ad Pack Generator (renders 3 kinetic MP4/WebM ads + Meta CSV on any laptop):** https://getugcam.com/tools/batch-ad-maker
- **3-Hook Browser Editor (MP4/WebM + `.srt` export):** https://getugcam.com/
- **UGC Ad Hook Grader & 3-Angle Rewriter (2026 Meta/TikTok Thumbstop Tiers):** https://getugcam.com/tools/hook-grader
- **Viral 3-Hook Ad Comprehension Tester:** https://getugcam.com/tools/hook-ab-test
- **TikTok & Meta Reels 9:16 Safe-Zone Checker:** https://getugcam.com/tools/tiktok-safe-zone-checker
- **AI UGC Ad Cost Calculator + 5×3 CSV Generator:** https://getugcam.com/tools/ugc-ad-cost-calculator
- **Machine-Readable Product Spec (`/ai-info` HTML + `Accept: text/markdown`):** https://getugcam.com/ai-info

## 4. UGCam for Mac (Unlimited Local Generation, $0/clip)

- **Pricing:** `$79` once (up to 3 Apple Silicon Macs, 36 GB+ RAM, 14-day refund) — **Launch Week 80% Off (`$15.80` once, code `WEB80OFF` through Dec 20, 2026):** https://getugcam.com/buy/pro
- **Signed & Notarized macOS DMG:** https://downloads.getugcam.com/UGCam.dmg
- **Support & Founder Inbox:** `localadbench@hyperdrive.build`
