# Talky — Mandarin, Japanese & Pronunciation MCP

Check Mandarin tones, Japanese pitch accent, and generate spoken language curveball drills via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/talky`
- **Streamable HTTP Endpoint:** `https://talkyvoice.com/mcp` (zero auth, zero installation)
- **Website:** [`https://talkyvoice.com/`](https://talkyvoice.com/)
- **Agent Skill Manifest:** [`https://talkyvoice.com/SKILL.md`](https://talkyvoice.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://talkyvoice.com/.well-known/mcp/server-card.json`](https://talkyvoice.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http talky https://talkyvoice.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "talky": {
      "url": "https://talkyvoice.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `mandarin_tones` — Analyze Mandarin Hanzi or numbered pinyin into spoken tones with Talky's Tone 3, 不, and 一 tone-sandhi rules and Chao 5-level pitch contours.
- `japanese_pitch_accent` — Look up Tokyo Japanese pitch-accent minimal pairs (はし, あめ, かき, さけ, いま, かみ, はな, たべる, おいしい, ありがとう) with mora H/L steps and が-particle drops, o
- `curveball_drill` — Generate a 4-turn unscripted speaking roleplay with real conversational surprises and single-phrase freeze-rescue hints in Japanese, Mandari
- `fsrs_schedule` — Schedule the next speaking-recall review date for a phrase using Talky's FSRS stability/difficulty model.
- `export_study_cards` — Convert spoken conversation phrases into Anki TSV, Markdown, or JSON active-recall speaking cards.
