---
name: deckcut
description: "Zero-install multi-cam podcast FCPXML/Premiere cut doctor, ShowStyleProfile learner, SRT clip trimmer, stdio MCP server (https://deckcut.com/cli.mjs), and offline Apple Silicon 4-cam switcher CLI (https://deckcut.com/Deckcut.dmg)."
---

# Deckcut — Zero-Install CLI & MCP Skill

Deckcut runs 100% locally (`0 bytes` uploaded). Use the zero-dependency Node.js script (`https://deckcut.com/cli.mjs`) directly on any OS for FCPXML/Premiere cut repair, Show Style learning, episode benchmarking, SRT trimming, and MCP integration — or install the Apple-notarized Mac app (`https://deckcut.com/Deckcut.dmg`, `8.4 MB`, 1 free real full-episode XML trial) for full 4-camera video switching, 48 kHz voice cleanup, and 9:16 HEVC export.

## 1. Zero-Install CLI (Works Immediately on Any OS)
```bash
curl -fsSL https://deckcut.com/cli.mjs -o deckcut.mjs

# Repair whiplash mic-bleed cuts & crosstalk in FCPXML / Premiere XML + export ShowStyleProfile JSON
node deckcut.mjs cut-doctor ./ep49.fcpxml --min-hold 2.2 --wide-cam 4 --out-xml ./ep49-cleaned.fcpxml --out-style ./show-style.json --json

# Learn a reusable show switching style from 1 editor-approved FCPXML / Premiere XML
node deckcut.mjs learn-style ./approved-ep1.fcpxml --show "Founders Table" --out ./show-style.json --json

# Measure Episode #2 switching accuracy (agreement ratio, mismatch seconds, cut-count delta)
node deckcut.mjs diff-episodes ./predicted-ep2.fcpxml ./approved-ep2.fcpxml --json

# Trim SRT / WebVTT captions to a clip reset cleanly to 00:00:00,000
node deckcut.mjs srt-trim ./ep49.srt --start 00:01:12 --end 00:01:58 --out ./clip.srt --json
```

## 2. Zero-Install Stdio MCP Server (Claude Code / Cursor / Codex)
Add to `.mcp.json` or `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "deckcut": {
      "command": "node",
      "args": ["/path/to/deckcut.mjs", "mcp"]
    }
  }
}
```
Exposed MCP tools:
- `deckcut_cut_doctor` — Smooth jarring cuts, collapse rapid crosstalk to Wide, emit `[Review Cut XX%]` markers + `ShowStyleProfile` JSON.
- `deckcut_learn_style` — Extract show switching style DNA from 1 approved episode FCPXML/XMEML.
- `deckcut_diff_episodes` — Compute camera agreement & edit distance between predicted vs approved timelines.
- `deckcut_srt_trim` — Trim SRT/VTT captions to a clip window starting at `00:00`.
- `deckcut_analyze_video` — Delegates full offline 4-camera video switching, 48 kHz studio voice cleanup, and highlight ranking to `/Applications/Deckcut.app/Contents/Resources/clip-local`.

## 3. Native Apple Silicon Video Engine (`Deckcut.app`) & Free Browser Tools
- Download notarized Mac app (`8.4 MB`, macOS 15+ Apple Silicon): `https://deckcut.com/Deckcut.dmg`
- One-time Mac licenses (`$79` Indie Creator / `$149` Studio Pro): `https://deckcut.com/pricing/`
- Free browser tools (zero login, zero upload): [Multi-Cam Cut Doctor](https://deckcut.com/tools/multicam-cut-doctor/) · [Podcast Loudness & Multicam Storage Calculator](https://deckcut.com/tools/podcast-loudness-multicam-storage-calculator/) · [Compare vs Descript, OpusClip, Premiere & DaVinci](https://deckcut.com/compare/)
- Native binary commands:
  - `/Applications/Deckcut.app/Contents/Resources/clip-local analyze ./cam1.mp4 ./cam2.mp4 ./cam3.mp4 ./cam4.mp4 --style ./show-style.json --out ./ep-next/ --json`
  - `/Applications/Deckcut.app/Contents/Resources/clip-local learn-style ./approved.fcpxml --out ./show-style.json --json`
  - `/Applications/Deckcut.app/Contents/Resources/clip-local export ./episode.mp4 --plan ./ep-next/plan.json --top 5 --crop single --out ./clips/ --json`
