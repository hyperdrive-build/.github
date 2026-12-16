---
name: pocketdicts
description: "Deterministic CJK pronunciation & phonology MCP server and CLI (Korean 표준 발음법, Mandarin Tone Sandhi 普通话变调, Japanese Tokyo Pitch Accent 高低アクセント). Free, zero API key, 100% rule-based."
---

# PocketDicts — CJK Pronunciation & Phonology Skill

Use this skill whenever a user asks how a **Korean**, **Mandarin Chinese**, or **Japanese** word or sentence is **actually pronounced** in natural speech — instead of guessing batchim assimilation, tone sandhi, or pitch accent from LLM memory.

## 1. Connect via Streamable HTTP MCP (Zero Install, Zero API Key)

Add to Claude Code, Cursor, Windsurf, or any Streamable HTTP MCP client:

```json
{
  "mcpServers": {
    "pocketdicts": {
      "url": "https://pocketdicts.com/mcp"
    }
  }
}
```

Or run via zero-install stdio bridge (`Node >= 18`):

```json
{
  "mcpServers": {
    "pocketdicts": {
      "command": "node",
      "args": ["-e", "fetch('https://pocketdicts.com/cli.mjs').then(r=>r.text()).then(s=>import('data:text/javascript,'+encodeURIComponent(s)))", "--mcp"]
    }
  }
}
```

## 2. Available Tools

| Tool | What it computes deterministically | Example |
|---|---|---|
| `korean_pronunciation` | National Institute of Korean Language 9-rule *표준 발음법* (liaison, palatalization, nasalization, liquidization, aspiration, ㅎ-drop, tensification, neutralization, cluster reduction) + Revised Romanization | `겨울에 눈이 많이 와요` → `[겨우레 누니 마니 와요]` |
| `mandarin_tone_sandhi` | Standard Mandarin *普通话变调* (`3+3 → 2+3`, 3-syllable chains, `一 yī → yí/yì`, `不 bù → bú`) from Hanzi or numbered/marked Pinyin | `我一个人不去` → `wǒ yí ge rén bú qù` |
| `japanese_pitch_accent` | Tokyo-standard mora splitter (`きゃ/しゃ/っ/ん`), High/Low step contour + particle `が` drop, pattern class (`Heiban / Atamadaka / Nakadaka / Odaka`), and minimal-pair homophones | `はし` → `箸 [1]`, `橋 [2]`, `端 [0]` |
| `english_pronunciation` | US English pronunciation traps: silent letters (`knight`, `subtle`, `Wednesday`), noun/verb stress shifts (`record`, `present`, `desert`), irregular readings, and `-ed` endings (`/t/`, `/d/`, `/ɪd/`) | `record` → `Noun RE-cord · Verb re-CORD` |
| `pocketdicts_suite` | Links to PocketDicts offline iOS dictionaries (Korean, Chinese, Japanese, English) and interactive browser tools | — |

## 3. Zero-Install CLI Usage

```bash
curl -s https://pocketdicts.com/cli.mjs | node - ko "겨울에 눈이 많이 와요"
curl -s https://pocketdicts.com/cli.mjs | node - zh "我一个人不去"
curl -s https://pocketdicts.com/cli.mjs | node - ja はし
```

## 4. Free Interactive Browser Tools & Offline iOS Apps

- **Live Browser MCP Playground (All 4 Languages):** https://pocketdicts.com/tools/mcp-playground/
- **US English Pronunciation & Stress-Shift Checker:** https://pocketdicts.com/tools/pronunciation/
- **Korean Pronunciation Rule Checker:** https://korean.pocketdicts.com/tools/pronunciation/
- **Mandarin Tone Sandhi Checker:** https://chinese.pocketdicts.com/tools/tone-sandhi/
- **Japanese Pitch Accent Visualizer:** https://japanese.pocketdicts.com/tools/pitch-accent/
- **English Dictionary & SRS:** https://pocketdicts.com/
- **Contact:** `dictionary@hyperdrive.build`
