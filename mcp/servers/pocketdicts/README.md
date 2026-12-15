# PocketDicts — CJK & English Phonetics Toolkit

Compute Korean pronunciation rules, Mandarin tone sandhi, and Japanese pitch accent via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/pocketdicts`
- **Streamable HTTP Endpoint:** `https://pocketdicts.com/mcp` (zero auth, zero installation)
- **Website:** [`https://pocketdicts.com/`](https://pocketdicts.com/)
- **Agent Skill Manifest:** [`https://pocketdicts.com/SKILL.md`](https://pocketdicts.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://pocketdicts.com/.well-known/mcp/server-card.json`](https://pocketdicts.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http pocketdicts https://pocketdicts.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "pocketdicts": {
      "url": "https://pocketdicts.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `korean_pronunciation` — Convert any Korean Hangul word or sentence into real spoken Korean under National Institute of Korean Language Standard Pronunciation Law (표
- `mandarin_tone_sandhi` — Convert Mandarin Chinese Hanzi or numbered/marked Pinyin into real spoken Mandarin tones under Standard Tone Sandhi rules (普通话变调: 3+3 -> 2+3
- `japanese_pitch_accent` — Analyze Japanese Tokyo-standard pitch accent (高低アクセント): splits kana into morae (handling きゃ/しゃ/っ/ん), computes High/Low step contours includi
- `english_pronunciation` — Explain US English pronunciation traps deterministically: silent letters (knight, island, subtle, receipt, Wednesday, salmon), noun-vs-verb
- `pocketdicts_suite` — List PocketDicts offline iOS dictionary apps (Korean, Chinese, Japanese, English), free browser phonology tools, and App Store links.
