# Vokel — Subtitle Converter & Short-Form Wrap

Convert SRT/VTT/ASS subtitles, shift timestamps, and rewrap short-form captions for 9:16 video.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/vokel`
- **Streamable HTTP Endpoint:** `https://getvokel.com/mcp` (zero auth, zero installation)
- **Website:** [`https://getvokel.com/`](https://getvokel.com/)
- **Agent Skill Manifest:** [`https://getvokel.com/SKILL.md`](https://getvokel.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://getvokel.com/.well-known/mcp/server-card.json`](https://getvokel.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http vokel https://getvokel.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "vokel": {
      "url": "https://getvokel.com/mcp"
    }
  }
}
```

## Live Tools (7)

- `convert_subtitles` — Convert SRT or WebVTT subtitles into clean SRT, WebVTT (.vtt), CJK-aware plain-text transcript (.txt for YouTube/Reels descriptions), or str
- `shift_subtitle_timing` — Shift all SRT/VTT timestamps by exact milliseconds (offset_ms) and/or apply frame-rate drift scaling (speed_ratio, e.g. 1.001 for 23.976->24
- `rewrap_shortform_captions` — Re-wrap long Whisper/YouTube SRT or VTT lines into punchy short-form Reels/TikTok/Shorts beats with proportional millisecond splitting, CJK
- `lint_subtitle_readability` — Audit any SRT/VTT track for reading speed (CPS), overlapping cues, inverted/short/long durations, and line-width violations across shortform
- `merge_bilingual_subtitles` — Merge primary and translated secondary SRT/VTT subtitle tracks by temporal overlap into a clean dual-language bilingual SRT or WebVTT track.
- `check_caption_safe_zone` — Check whether centered vertical video captions collide with 2026 Instagram Reels, TikTok, or YouTube Shorts UI chrome (top nav, bottom capti
- `clean_filler_words` — Optionally strip spoken hesitations (um, uh, er, hm, ähm, euh, えーと, 음, 呃) from SRT/VTT captions without touching real words in strict mode,
