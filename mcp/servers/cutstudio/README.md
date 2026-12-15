# CutStudio — Transcript Cuts & NLE Timelines

Analyze video transcripts for cuts, generate NLE timelines, and remap post-cut subtitles via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/cutstudio`
- **Streamable HTTP Endpoint:** `https://getcutstudio.com/mcp` (zero auth, zero installation)
- **Website:** [`https://getcutstudio.com/`](https://getcutstudio.com/)
- **Agent Skill Manifest:** [`https://getcutstudio.com/SKILL.md`](https://getcutstudio.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://getcutstudio.com/.well-known/mcp/server-card.json`](https://getcutstudio.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http cutstudio https://getcutstudio.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "cutstudio": {
      "url": "https://getcutstudio.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `analyze_transcript_cuts` — Run CutStudio speech surgery on word-level timestamps (Whisper/Deepgram/SFSpeechRecognizer): excises verbal fillers (um/uh/er/ah) and false-
- `generate_nle_timeline` — Generate ready-to-import Final Cut Pro / DaVinci Resolve (.fcpxml v1.10), Premiere Pro / Resolve (.edl CMX 3600), or .csv cut lists from kep
- `remap_post_cut_subtitles` — Fix subtitle desync after auto-cutting silence: remaps word timestamps (or an existing raw .srt) onto exact cumulative post-cut timeline off
- `plan_reel_pacing` — Calculate a beat-synced Hook / Story Build / Peak Moment / Closing Frame shot sheet and CSV markers for Instagram Reels, YouTube Shorts, Tik
- `compare_mobile_editors` — Structured comparison of CutStudio vs CapCut, CutAI, Captions, Instagram Edits, Descript, and VN across pricing, free tier, offline privacy,
