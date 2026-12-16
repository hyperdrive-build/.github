---
name: talky
description: "Real-time AI voice conversation tutor and fluency practice tools via talkyvoice.com MCP."
---

# Talky CLI & MCP Server (`talkyvoice.com`)

> Zero-install, offline-capable language speaking toolkit & MCP server by Talky (Hyperdrive). Run Mandarin tone-sandhi checks, Tokyo Japanese pitch-accent minimal-pair lookups, 4-language unscripted curveball speaking drills, FSRS spaced-repetition scheduling, and Anki speaking-card export directly from Claude, Cursor, Codex, or your terminal.

## 1-Click Remote MCP (Streamable HTTP — Zero Install)
Connect any MCP-compatible client directly to:
```
https://talkyvoice.com/mcp
```
Auto-discovery Server Card (SEP-1649 / SEP-2127): `https://talkyvoice.com/.well-known/mcp/server-card.json` (`/.well-known/mcp.json`).
Live Browser MCP Playground: `https://talkyvoice.com/tools/mcp-playground/` (run all 5 tools live + copy 1-click configs for Claude Desktop, Cursor, Claude Code, and Codex).

## Zero-Install Local CLI & Stdio MCP (Node 20+, Zero Dependencies)
```bash
# Inspect CLI help
curl -fsSL https://talkyvoice.com/cli.mjs | node - --help

# Run Mandarin tone sandhi check (Tone 3, 不, 一)
curl -fsSL https://talkyvoice.com/cli.mjs | node - mandarin "你好 不要 买菜"

# Look up Japanese pitch accent minimal pairs (はし / あめ / かき / さけ)
curl -fsSL https://talkyvoice.com/cli.mjs | node - japanese はし

# Generate a 4-turn unscripted Missed-Train Curveball speaking drill (ja|zh|ko|en)
curl -fsSL https://talkyvoice.com/cli.mjs | node - curveball ja missed_train

# Run as a local stdio MCP server (e.g. Claude Desktop / Claude Code / Cursor)
curl -fsSL https://talkyvoice.com/cli.mjs -o ~/.local/bin/talky-cli.mjs && chmod +x ~/.local/bin/talky-cli.mjs
node ~/.local/bin/talky-cli.mjs mcp
```

### Claude Desktop / Cursor MCP Config
```json
{
  "mcpServers": {
    "talky": {
      "url": "https://talkyvoice.com/mcp"
    }
  }
}
```

## Tools (5)
1. **`mandarin_tones`** (`mandarin <text>`) — Applies Talky's Mandarin tone-sandhi rules (`Tone 3-3 -> 2-3`, `不` bú before Tone 4, `一` yí/yì sandhi) and outputs spoken pinyin + Chao 5-level contours (`55 / 35 / 214 / 51`).
2. **`japanese_pitch_accent`** (`japanese <word>`) — Splits Japanese words into morae and reports Tokyo pitch-accent patterns (`Heiban / Atamadaka / Nakadaka / Odaka`) + `が`-particle drop diagrams for key minimal pairs.
3. **`curveball_drill`** (`curveball [ja|zh|ko|en] [missed_train|sold_out_menu]`) — Produces a structured unscripted speaking roleplay with unexpected conversational twists and single-phrase freeze-rescue hints across Talky's 4 commercial languages.
4. **`fsrs_schedule`** (`fsrs <rating 1-4> [prevJson]`) — Runs Talky's exact FSRS stability/difficulty/interval algorithm to compute next speaking review dates and leech status.
5. **`export_study_cards`** (`cards <jsonArray> [anki_tsv|markdown|json]`) — Formats spoken phrases into ready-to-import Anki TSV, Markdown, or JSON active-recall speaking cards.

## Free Browser Companion Tools
- **Missed-Train Curveball Challenge:** https://talkyvoice.com/tools/missed-train-challenge
- **Mandarin 4-Tone Pitch Studio:** https://talkyvoice.com/tools/mandarin-tone-checker
- **Japanese Pitch Accent Studio:** https://talkyvoice.com/tools/japanese-pitch-accent
- **Talky for iPhone (Live Voice Tutor):** https://apps.apple.com/app/id6826937872?pt=126411898&ct=TalkySkill&mt=8
