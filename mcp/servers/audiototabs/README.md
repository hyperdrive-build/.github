# AudioToTabs — Guitar & Bass TAB Toolkit

Audit guitar/bass TAB, list tunings, and revoice playable 4-fret boxes over Streamable HTTP MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/audiototabs`
- **Streamable HTTP Endpoint:** `https://audiototabs.com/mcp` (zero auth, zero installation)
- **Website:** [`https://audiototabs.com/`](https://audiototabs.com/)
- **Agent Skill Manifest:** [`https://audiototabs.com/SKILL.md`](https://audiototabs.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://audiototabs.com/.well-known/mcp/server-card.json`](https://audiototabs.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http audiototabs https://audiototabs.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "audiototabs": {
      "url": "https://audiototabs.com/mcp"
    }
  }
}
```

## Live Tools (7)

- `list_tunings` — List all 6 supported guitar and 4-string bass tunings with open MIDI pitches and staff labels.
- `audit_guitar_tab` — Audit a 6-string guitar or 4-string bass ASCII tab for average fret jump, stretches >4 frets, h/p/slide articulations, fret range, playabili
- `revoice_4fret_box` — Optimize any guitar or bass ASCII tab into a playable 4-fret hand box using constrained Viterbi DP. Preserves exact MIDI pitches, respects o
- `recommend_capo` — Evaluate feasible capo frets (0-7) via Viterbi DP to maximize open strings and playability without octave-shifting any note, returning capo-
- `build_practice_loop_link` — Generate a zero-upload shareable audiototabs.com/tools/interactive-tab-player/ link carrying a playable riff, optional Original-vs-Corrected
- `transpose_chord_progression` — Find the best guitar capo fret (0-7) for any chord progression — including slash chords (D/F#, E/G#) and extensions (add9, maj7, sus4) — ran
- `export_guitar_tab` — Export an ASCII guitar or 4-string bass tab (with optional Viterbi 4-fret-box optimization, capo 0-12, and h/p/slide articulations) to spec-
