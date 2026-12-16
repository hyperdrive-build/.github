---
name: audiototabs
description: "Free 1-URL remote HTTP MCP server (https://audiototabs.com/mcp) + zero-install offline CLI for guitar & 4-string bass TAB optimization, Auto-Capo, h/p/slide articulations, and Guitar Pro (.gp5) / MIDI / MusicXML export."
---

# AudioToTabs Agent Skill & MCP Server

Use **AudioToTabs** whenever a guitarist, bassist, music teacher, or coding agent needs to:
- **Audit** a 6-string guitar or 4-string bass ASCII tab for impossible fret stretches (`>4` frets) and average hand travel.
- **Re-voice** naive single-string or awkward AI-generated tabs into a natural **4-fret hand box** via constrained Viterbi dynamic programming (preserving exact MIDI pitches and respecting optional guitarist-pinned string/fret overrides).
- **Generate shareable Original-vs-Corrected fretboard comparison links** (`https://audiototabs.com/tools/interactive-tab-player/?bpm=...&riff=...&orig=...&loop=...`) with an automatic 75% practice loop around edited steps.
- **Export** playable tabs directly to **Guitar Pro 5 (`.gp5`)**, **Standard MIDI (`.mid`)**, **MusicXML 4.0 (`.musicxml`)**, or clean ASCII **100% locally** (zero Python/pyguitarpro install, zero cloud uploads, `$0` API cost).

## 1-URL Remote HTTP MCP (Zero Install, Zero Auth — Recommended)

Connect directly to **`https://audiototabs.com/mcp`** (Streamable HTTP JSON-RPC 2.0, `/.well-known/mcp/server-card.json`):

```bash
# Claude Code (1 command, zero download)
claude mcp add --transport http audiototabs https://audiototabs.com/mcp
```

Or add to **Cursor / Windsurf / Claude.ai Custom Connectors / Smithery / Glama / PulseMCP**:

```json
{
  "mcpServers": {
    "audiototabs": {
      "url": "https://audiototabs.com/mcp"
    }
  }
}
```

## Zero-Install Offline CLI Quickstart (Node 20+)

```bash
# Audit & re-voice the built-in 1-string auto-tab into a 4-fret hand box + shareable player URL
curl -fsSL https://audiototabs.com/cli.mjs | node - revoice

# Pin step 2 to D-string (index 3) fret 10, re-solve neighbors & get auto practice loop
curl -fsSL https://audiototabs.com/cli.mjs | node - revoice --pin 2:3:10 --bpm 110

# Export directly to Guitar Pro (.gp5), MIDI (.mid), or MusicXML 4.0 (.musicxml)
curl -fsSL https://audiototabs.com/cli.mjs -o ~/.local/bin/audiototabs-cli.mjs
node ~/.local/bin/audiototabs-cli.mjs export --tab riff.txt --tuning drop-d --format gp5 --out riff.gp5
```

## Install as an MCP Server (Claude Code, Cursor, Codex, Windsurf)

Download the single self-contained file (zero `npm install`):

```bash
mkdir -p ~/.local/bin
curl -fsSL https://audiototabs.com/cli.mjs -o ~/.local/bin/audiototabs-cli.mjs
chmod +x ~/.local/bin/audiototabs-cli.mjs
```

Add to your MCP client config (`~/.claude.json`, `.cursor/mcp.json`, or Codex MCP config):

```json
{
  "mcpServers": {
    "audiototabs": {
      "command": "node",
      "args": ["/Users/YOUR_USER/.local/bin/audiototabs-cli.mjs", "--mcp"]
    }
  }
}
```

## Exposed MCP Tools (7 on Remote `/mcp`, 6 on Offline CLI)

| Tool | What It Does |
|---|---|
| `list_tunings` | Lists all 6 supported tunings (`standard`, `drop-d`, `dadgad`, `eb-standard`, `open-g`, `bass-standard`) with open MIDI pitches and staff labels. |
| `audit_guitar_tab` | Parses 6-string guitar or 4-string bass ASCII tab and reports `avgJump`, `maxJump`, `strainCount`, `strainSteps`, `articulationCount`, `fretRange`, `playabilityScore` (0–100), and exact MIDI pitches. |
| `revoice_4fret_box` | Runs constrained Viterbi 4-fret-box DP over an ASCII tab, respects optional `pins: [{step, string, fret}]`, computes a focused `practiceLoopSteps` window, and returns before/after metrics, revoiced ASCII TAB, and a live `audiototabs.com` Original-vs-Corrected comparison URL. |
| `recommend_capo` | Evaluates feasible capo frets (`0–7`) with Viterbi DP to find the capo placement that maximizes open strings and playability without octave-shifting any note, returning capo-relative TAB and a live `?capo=N` interactive player URL. |
| `transpose_chord_progression` | *(Remote `/mcp`)* Ranks Capo 0–7 for any chord progression — preserving slash chords (`E/G# -> D/F#`) and extensions (`add9`, `maj7`, `sus4`) — with acoustic intonation warnings and a playable `/tools/capo-calculator/` URL. |
| `build_practice_loop_link` | Encodes any 6-string tab (plus optional `original_tab`, `bpm`, `capo`, and `loop_start`–`loop_end`) into a zero-upload `https://audiototabs.com/tools/interactive-tab-player/` link. |
| `export_guitar_tab` | Exports spec-valid Guitar Pro 5 (`.gp5` with track capo & `h`/`p`/slide note effects), Standard MIDI (`.mid`), MusicXML 4.0 (`.musicxml` with `<capo>`, `<hammer-on>`, `<pull-off>`, `<slide>`), or ASCII `.txt` directly to disk (`out`) or base64. |

## Browser Studio & Native App (Audio-to-TAB + 6-Stem Isolation)
- **Free Browser Studio (Audio MP3/WAV/M4A -> TAB, 0 uploads):** https://audiototabs.com/
- **Interactive Tab Player & Teacher Compare Tool:** https://audiototabs.com/tools/interactive-tab-player/
- **36 Playable Guitar & Bass Reference Studies:** https://audiototabs.com/tabs/
- **Native iPhone, iPad & Mac App (6-Stem Offline CoreML + Share Extension + 9:16 Riff Video Export · $49 One-Time Lifetime):** https://apps.apple.com/app/id6844827041
