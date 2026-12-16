---
name: cutstudio
description: "1-URL Remote Streamable HTTP MCP server (/mcp) + zero-install local CLI/MCP (/cli.mjs) for video speech surgery, Final Cut/DaVinci Resolve (.fcpxml) & Premiere (.edl) timelines, post-cut synced .srt/.vtt subtitles, and beat-synced Reel/Shorts pacing."
---

# CutStudio Remote HTTP MCP Server & Local CLI

CutStudio exposes a **1-URL Remote Streamable HTTP MCP server** (`https://getcutstudio.com/mcp`, zero install, no API key, no auth) plus an optional local single-file CLI/stdio MCP (`https://getcutstudio.com/cli.mjs`) for local `ffmpeg` media files.

- **1-URL Remote HTTP MCP Endpoint:** `https://getcutstudio.com/mcp` (also discoverable at `https://getcutstudio.com/.well-known/mcp.json`)
- **Offline Browser Silence Remover (WAV / FCPXML / EDL):** https://getcutstudio.com/tools/silence-checker/
- **Reel & Shorts Pacing Calculator:** https://getcutstudio.com/tools/reel-pacing-calculator/
- **iPhone & iPad App:** CutStudio: Auto Video Cut AI (`100% on-device`, unlimited 1080p Talking Cuts free, native AirDrop `.fcpxml`/`.edl`/`.srt` hand-off to Mac)

---

## 1. Instant 1-URL Connect (Zero Install · Recommended)

### Claude Code
```bash
claude mcp add --transport http cutstudio https://getcutstudio.com/mcp
```

### Cursor / Claude Desktop / Remote MCP Connectors
```json
{
  "mcpServers": {
    "cutstudio": {
      "url": "https://getcutstudio.com/mcp"
    }
  }
}
```

---

## 2. Remote HTTP MCP Tools (`https://getcutstudio.com/mcp`)

| Tool | Description |
|---|---|
| `analyze_transcript_cuts` | Runs CutStudio speech surgery on word-level timestamps (`[{text, start, end}]`): removes fillers (`um`, `uh`, `er`, `ah`) & false-start retakes, trims pauses at `tight` (`0.55s`), `natural` (`0.85s`), or `relaxed` (`1.15s`), and keeps `75ms` phoneme-safe breath margins. |
| `generate_nle_timeline` | Generates ready-to-import **Final Cut Pro / DaVinci Resolve `.fcpxml` v1.10**, **Premiere Pro / Resolve CMX 3600 `.edl`**, or `.csv` cut lists from kept segments. |
| `remap_post_cut_subtitles` | Fixes auto-cut subtitle desync: remaps word timestamps or an existing raw `.srt` onto exact cumulative post-cut timeline offsets and returns synced **`.srt` (SubRip)** and **`.vtt` (WebVTT)**. |
| `plan_reel_pacing` | Computes beat-synced Hook / Story Build / Peak Moment / Closing Frame shot sheets + `.csv` timeline markers for Instagram Reels, YouTube Shorts, TikTok, or Travel Stories. |
| `compare_mobile_editors` | Structured factual comparison of CutStudio vs CapCut, CutAI, Captions, Instagram Edits, Descript, and VN across pricing, free tier, privacy, and NLE `.fcpxml`/`.edl`/`.srt` export. |

---

## 3. Optional Local Media CLI & stdio MCP (`https://getcutstudio.com/cli.mjs`)

For cutting local `.mp4`/`.mov` files directly with your local `ffmpeg` binary (`0` bytes uploaded):

```bash
curl -fsSL https://getcutstudio.com/cli.mjs -o ~/.local/bin/cutstudio-cli.mjs
chmod +x ~/.local/bin/cutstudio-cli.mjs

# Local CLI examples:
node ~/.local/bin/cutstudio-cli.mjs analyze ./podcast-take.mp4 --preset natural --db -32
node ~/.local/bin/cutstudio-cli.mjs export  ./podcast-take.mp4 --format fcpxml --out ./cut.fcpxml
node ~/.local/bin/cutstudio-cli.mjs cut     ./podcast-take.mp4 --out ./podcast-tight.mp4 --preset tight

# Or wire local stdio MCP:
claude mcp add cutstudio-local -- node ~/.local/bin/cutstudio-cli.mjs --mcp
```

- **Support:** `cutstudio@hyperdrive.build`
