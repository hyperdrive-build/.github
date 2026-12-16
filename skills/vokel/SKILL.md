---
name: vokel
description: "Deterministic, zero-retention SRT/WebVTT/TXT subtitle conversion, millisecond timing & FPS drift shift, short-form Reels/TikTok/Shorts re-wrapping with channel vocabulary, CPS readability linting, bilingual track merging, optional multi-language filler-word cleanup, and 2026 9:16 safe-zone geometry "
---

# Vokel Offline Subtitle & Caption Tools

LLMs frequently corrupt SRT millisecond math, cue numbering, CJK character spacing, reading-speed (CPS) limits, and Instagram Reels / TikTok / YouTube Shorts safe-zone margins when editing subtitle files by hand.

Vokel provides **7 deterministic, zero-retention tools** over a 1-URL Streamable HTTP MCP endpoint (`https://getvokel.com/mcp`, SEP-1649 server card at `https://getvokel.com/.well-known/mcp/server-card.json`) and an identical **100% offline zero-install Node.js CLI / stdio MCP server** (`https://getvokel.com/cli.mjs`). No account, no API key, and no user video or transcript storage.

## 1-URL Remote MCP Setup (Claude Code, Cursor, Codex, Antigravity)

```json
{
  "mcpServers": {
    "vokel-captions": {
      "url": "https://getvokel.com/mcp"
    }
  }
}
```

## 100% Offline Local CLI & Stdio MCP (Zero Install)

```bash
# Download once (zero dependencies, pure Node.js ESM)
curl -fsSL https://getvokel.com/cli.mjs -o vokel-cli.mjs

# Run as a local offline stdio MCP server
node vokel-cli.mjs --mcp

# Convert SRT -> WebVTT or plain-text YouTube/Reels description (CJK-aware)
node vokel-cli.mjs convert captions.srt --to vtt
node vokel-cli.mjs convert captions.srt --to txt

# Fix ElevenLabs / 23.976->24fps timing drift
node vokel-cli.mjs shift captions.srt --offset-ms -350 --speed 1.001

# Re-wrap long Whisper lines into punchy 4-word vertical beats + fix brand spelling
node vokel-cli.mjs rewrap captions.srt --max-words 4 --max-chars 26 --vocab '{"vocal":"Vokel","cap cut":"CapCut"}'

# Audit CPS reading speed, overlaps, and line widths
node vokel-cli.mjs lint captions.srt --profile shortform

# Merge two tracks into bilingual subtitles
node vokel-cli.mjs merge en.srt es.srt --order primary_top --to vtt

# Optionally clean vocalized filler words (um, uh, er, ähm, euh, えーと) without touching real words
node vokel-cli.mjs clean captions.srt --mode strict --to srt

# Check 2026 Reels / TikTok / Shorts safe-zone pixel collisions
node vokel-cli.mjs safezone --platform all --y 68 --lines 2 --font 56 --chars 24
```

## Available Tools (`7`)

| Tool | Purpose |
|---|---|
| `convert_subtitles` | Convert SRT/WebVTT to `srt`, `vtt`, CJK-aware plain-text `txt`, or structured `json` cues. |
| `shift_subtitle_timing` | Shift timestamps by exact `offset_ms` and/or `speed_ratio` (FPS drift) while clamping negatives and resolving overlaps. |
| `rewrap_shortform_captions` | Split long cues proportionally into punchy 1-2 line vertical video beats with optional `vocabulary` spelling fixes. |
| `lint_subtitle_readability` | Score (`0-100`) and flag overlaps, high CPS (`>20` shortform / `>17` broadcast), and overly wide lines. |
| `merge_bilingual_subtitles` | Match primary + translated tracks by temporal overlap into clean dual-language SRT/VTT. |
| `check_caption_safe_zone` | Audit 9:16 caption bounds against 2026 Reels, TikTok, and Shorts UI chrome and return safe `y_pct` + max line width. |
| `clean_filler_words` | Strip spoken hesitations (`um`, `uh`, `er`, `ähm`, `euh`, `えーと`, `음`, `呃`) cleanly in `strict` or `moderate` mode. |

## Browser & iPhone Companion

- **Browser Safe-Zone Visual Checker + 1080×1920 PNG Guide:** `https://getvokel.com/tools/caption-safe-zone/`
- **Browser SRT ↔ VTT Converter & Timing Shifter:** `https://getvokel.com/tools/srt-to-vtt/`
- **Vokel for iPhone (App Store):** `https://apps.apple.com/app/id6841313365` — 100% on-device speech recognition in 10 languages, 8 burned-in caption styles (5 free + unlimited 1080p & `.SRT` with zero watermark; Pro adds 4K60 HDR, Behind-Subject Vision Depth Mask, Neon Glow, and Read-Along at `$2.99/mo`, `$14.99/yr`, or `$24.99` Lifetime).
