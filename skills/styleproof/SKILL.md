---
name: styleproof
description: "Publish zero-signup 4K client proof boards for AI/studio image batches, inspect Midjourney V9 --sref briefs, and poll client pin annotations & Approve/Needs revision decisions via the StyleProof HTTP API."
---

# StyleProof Agent Skill & MCP Server (`https://styleproof.app/SKILL.md`)

Use StyleProof whenever you generate or curate images (Midjourney V9, Gemini Image, FLUX, studio photography) and need a **zero-signup web proof link** where a human client or art director can click directly on the image to pin notes, compare crops (1:1, 4:5, 9:16, 300dpi), and mark each plate `approved` or `needs_revision`.

## Zero-Install CLI & 5-Tool Stdio MCP Server (`https://styleproof.app/cli.mjs`)

Zero npm dependencies (Node 18+ stdlib only). Works directly as a CLI or as a stdio MCP server for Claude Code, Claude Desktop, Cursor, Windsurf, Codex, and OpenClaw:

```bash
# Download once (zero dependencies)
curl -fsSL https://styleproof.app/cli.mjs -o ~/.local/bin/styleproof-mcp.mjs

# Standalone CLI examples
node ~/.local/bin/styleproof-mcp.mjs parse --file ./render.png
node ~/.local/bin/styleproof-mcp.mjs publish --brand "Studio" --title "Proof 02" --file ./render.jpg
node ~/.local/bin/styleproof-mcp.mjs status alder-stone-spring
```

**MCP config (`claude_desktop_config.json` / `.mcp.json` / Cursor):**
```json
{
  "mcpServers": {
    "styleproof": {
      "command": "node",
      "args": ["/Users/<you>/.local/bin/styleproof-mcp.mjs", "--mcp"]
    }
  }
}
```

**5 MCP tools exposed:** `parse_midjourney_brief`, `publish_proof_board`, `get_proof_status`, `add_proof_pin`, `set_frame_decision`.

## Quick Start: Publish a Live Client Proof Board (`POST /api/proofs`)

No API key or client signup required. Send up to 24 frames (`https://` URLs or `data:image/jpeg;base64,...` data URLs):

```bash
curl -sS -X POST https://styleproof.app/api/proofs \
  -H 'content-type: application/json' \
  -d '{
    "brand": "Alder & Stone",
    "title": "Campaign Batch 03",
    "frames": [
      {
        "title": "Twilight Exterior",
        "plate": "Pl. 1 · V9",
        "sref": "4192837412",
        "width": 1200,
        "height": 896,
        "image": "https://styleproof.app/assets/demo/twilight-villa.jpg",
        "brief": "two-storey stucco villa at blue hour --ar 4:3 --v 9 --sref 4192837412 --thinking --raw",
        "decision": "pending",
        "palette": ["#154075", "#B05C2B", "#545B44", "#1B6B43", "#D9CFC1"],
        "pins": [
          { "number": 1, "x": 63.5, "y": 54.0, "text": "Verify warm porch glow", "author": "Agent", "role": "brand" }
        ]
      }
    ]
  }'
```

**Response (`HTTP 201`):**
```json
{
  "slug": "alder-stone-campaign-batch-03-a9k2",
  "url": "https://styleproof.app/p/alder-stone-campaign-batch-03-a9k2",
  "stored": "kv"
}
```

Share `url` directly with the reviewer — they open it on desktop or mobile with zero login.

## Poll Client Feedback & Approval Decisions (`GET /api/proofs/:slug`)

```bash
curl -sS https://styleproof.app/api/proofs/alder-stone-campaign-batch-03-a9k2
```

Returns each frame's `decision` (`pending` | `approved` | `needs_revision`) and `pins` array (`x` and `y` in `0..100` image percentage coordinates, `text`, `author`, `role`).

## Add a Pin Note or Decision Programmatically

```bash
# Pin a note at (x=50%, y=45%) on frame 0
curl -sS -X POST https://styleproof.app/api/proofs/<slug>/pins \
  -H 'content-type: application/json' \
  -d '{"frameIndex":0,"x":50,"y":45,"text":"Lift shadow detail on cast iron rim.","author":"Art Director","role":"client"}'

# Set frame 0 decision (approved | needs_revision | pending)
curl -sS -X POST https://styleproof.app/api/proofs/<slug>/decision \
  -H 'content-type: application/json' \
  -d '{"frameIndex":0,"decision":"approved"}'
```

## Browser Tools for Human Reviewers

- **Interactive Proof Board & Metadata Inspector:** `https://styleproof.app/`
- **Blind Style-Match Challenge & Local CIE ΔE Visual Drift Detector:** `https://styleproof.app/style-match/`
- **Midjourney V9 `--sref` Style Sheet & Brief Builder:** `https://styleproof.app/midjourney-v9-sref/`
- **Sample Live Proof Sheet:** `https://styleproof.app/p/alder-stone-spring`
- **Machine-Readable Summary:** `https://styleproof.app/ai-info` (`Accept: text/markdown`)
