---
name: remen
description: "Zero-install CLI & stdio MCP server for creating, inspecting, and extracting Anki & REM-en .apkg flashcard decks locally (Schema 11 SQLite + ZIP, Cloze, Reversed cards, Tags) with zero dependencies and zero uploads."
---

# REM-en `.apkg` Remote HTTP MCP Server & Zero-Install CLI

Build, convert, schedule, and inspect genuine Anki & REM-en `.apkg` flashcard decks from **Claude Web, Claude Desktop, Claude Code, ChatGPT Connectors, Cursor, Codex, or any terminal** — with **zero `npm install`**, **zero Python/`genanki`**, and **zero data retention**.

- **1-URL Remote Streamable HTTP MCP:** `https://getremen.com/mcp` (Discovery card: `https://getremen.com/.well-known/mcp/server-card.json` · [Live Browser Playground](https://getremen.com/tools/mcp-playground/))
- **Zero-Install Local CLI & Stdio MCP:** `https://getremen.com/cli.mjs` (pure ESM, Node.js 18+, zero dependencies)
- **Browser Tools:** [Quizlet & CSV → `.apkg` Maker](https://getremen.com/tools/apkg-maker/) · [`.apkg` Deck Viewer](https://getremen.com/tools/apkg-viewer/) · [Exam Review Calculator](https://getremen.com/tools/review-calculator/)
- **Study Offline on iPhone & iPad (Free `.apkg` Import):** [Download REM-en on the App Store](https://getremen.com/go?src=remote_mcp)

---

## 1. Connect in 1 URL — Remote HTTP MCP (`https://getremen.com/mcp`)

Zero local install. Add this single URL in **Claude Desktop / Claude Web (Connectors), Cursor, Windsurf, Smithery, Glama, or PulseMCP**:

```json
{
  "mcpServers": {
    "remen": {
      "url": "https://getremen.com/mcp"
    }
  }
}
```

### Exposed Remote HTTP MCP Tools (5 Tools, Zero Auth, Zero Retention)

| Tool | Purpose |
|---|---|
| `remen_compile_apkg` | Compiles structured `cards[]` or raw Quizlet TSV / CSV / Markdown `Q:/A:` / Obsidian `::` / Cloze `{{c1::...}}` into a genuine Schema-11 `.apkg` binary (`apkg_base64`, SQLite 3 + ZIP). |
| `remen_schedule_fsrs` | Simulates an FSRS-5 exam study plan (`total_cards`, `daily_new`, `days_until_exam`, `target_retention`) returning peak daily reviews, study minutes/day, coverage, and estimated reviews saved vs SM-2. |
| `remen_convert_cards` | Auto-detects & converts between Quizlet TSV, RFC-4180 CSV, Markdown `Q:/A:`, Obsidian `::`, and structured Anki JSON with header auto-skip and Cloze validation. |
| `remen_transfer_drill` | Generates 7-day cold clinical/exam transfer drills from missed flashcards or exam hubs (`nclex`, `usmle`, `mcat`, `bar-exam`, `jlpt`) to test applied mastery without cues. |
| `remen_study_guide` | Returns REM-en's offline iOS capabilities, bundled decks (`NCLEX-RN 2,601`, `Japanese 1,500`), web tools, and App Store link. |

---

## 2. Quick Start — Local Zero-Install CLI & Stdio MCP (`getremen.com/cli.mjs`)

Download once (or pipe directly to `node`):

```bash
curl -fsSL https://getremen.com/cli.mjs -o ~/.local/bin/remen-apkg.mjs
chmod +x ~/.local/bin/remen-apkg.mjs
```

### Convert Markdown, Quizlet TSV, CSV, or Cloze notes → `.apkg`

```bash
# From Markdown Q: / A: notes
node ~/.local/bin/remen-apkg.mjs build notes.md --deck "USMLE::Cardiology" -o cardio.apkg

# From a Quizlet export (Tab-separated) with Reversed (Back -> Front) cards
node ~/.local/bin/remen-apkg.mjs build quizlet-export.tsv --deck "JLPT::N3 Kanji" --reverse -o jlpt-n3.apkg

# Pipe straight from stdin
cat << 'EOF' | node ~/.local/bin/remen-apkg.mjs build - --deck "NCLEX::Pharm" -o pharm.apkg
Front	Back	Tags
Heparin overdose antidote is {{c1::protamine sulfate}}; monitor {{c2::aPTT::lab}}.	Therapeutic aPTT 1.5-2.5x baseline.	nclex pharm
Digoxin toxicity visual sign	Yellow-green halos (xanthopsia); worsened by K+ < 3.5 mEq/L.	nclex cardio
EOF
```

### Inspect any `.apkg` or `.colpkg` locally

```bash
node ~/.local/bin/remen-apkg.mjs inspect cardio.apkg --json
```

### Export `.apkg` notes back to Markdown, CSV, TSV, or JSON

```bash
node ~/.local/bin/remen-apkg.mjs export cardio.apkg --format md -o cardio.md
node ~/.local/bin/remen-apkg.mjs export cardio.apkg --format json
```

---

## 2. Connect as a Local Stdio MCP Server (Claude Code / Cursor / Codex)

Download `cli.mjs` locally (`curl -fsSL https://getremen.com/cli.mjs -o ~/.local/bin/remen-apkg.mjs`), then add this entry to your MCP config (`~/.claude.json`, `.cursor/mcp.json`, or Claude Desktop `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "remen-apkg": {
      "command": "node",
      "args": ["/Users/YOUR_USER/.local/bin/remen-apkg.mjs", "mcp"]
    }
  }
}
```

### Exposed MCP Tools

| Tool | Purpose |
|---|---|
| `remen_build_apkg` | Compiles structured `cards[]` or raw Markdown/CSV/Quizlet/Cloze text into a valid Schema-11 `.apkg` binary on disk (`Basic`, `Basic (and reversed card)`, and `Cloze` note types + tags). |
| `remen_inspect_apkg` | Reads any local `.apkg`/`.colpkg` (ZIP/ZIP64 + pure-JS SQLite B-tree reader; detects zstd `anki21b`) and returns decks, note/card counts, media count, and sample notes. |
| `remen_extract_cards` | Extracts notes (`front`, `back`, `tags`, `isCloze`) as clean JSON so your AI assistant can quiz you or author delayed clinical/exam transfer questions. |

---

## 3. Study Your Generated `.apkg` Offline on iPhone or iPad

1. AirDrop the `.apkg` file to your iPhone/iPad (or save it to iCloud Drive / Files).
2. Share it to **REM-en** (or open REM-en → tap **+** → **Import**).
3. Unlimited `.apkg`, `.colpkg`, CSV, and TSV imports are **free** in REM-en with adaptive spaced repetition and zero account lock-in: `https://getremen.com/go?src=cli_mcp`.
