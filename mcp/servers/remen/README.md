# REM-en — Anki .apkg Compiler & FSRS Scheduler

Compile Schema-11 Anki .apkg decks, simulate FSRS spaced repetition schedules, and convert cards.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/remen`
- **Streamable HTTP Endpoint:** `https://getremen.com/mcp` (zero auth, zero installation)
- **Website:** [`https://getremen.com/`](https://getremen.com/)
- **Agent Skill Manifest:** [`https://getremen.com/SKILL.md`](https://getremen.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://getremen.com/.well-known/mcp/server-card.json`](https://getremen.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http remen https://getremen.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "remen": {
      "url": "https://getremen.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `remen_compile_apkg` — Compile flashcards (structured cards[] or Quizlet TSV, CSV, Markdown Q:/A:, Obsidian Front :: Back, or Cloze {{c1::...}}) into a genuine Sch
- `remen_schedule_fsrs` — Simulate an FSRS-5 spaced-repetition study plan toward an exam date: daily new-card pace, peak daily reviews, study minutes/day, exam covera
- `remen_convert_cards` — Parse and convert Quizlet TSV, CSV, Markdown Q:/A:, Obsidian Front :: Back, or fenced AI code blocks into clean JSON, TSV, CSV, or Markdown
- `remen_transfer_drill` — Generate 7-day cold clinical/exam transfer drills from missed flashcards or high-stakes exam hubs (nclex, usmle, mcat, bar-exam, jlpt) to te
- `remen_study_guide` — Return REM-en's offline iOS/iPadOS capabilities, bundled decks (NCLEX-RN 2,601 & Japanese 1,500), free browser tools, local CLI/MCP setup, a
