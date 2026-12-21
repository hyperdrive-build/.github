# Lightspeak MCP & Offline Dictation CLI (`lightspeak-mcp`)

Official MIT companion CLI, local `vocabulary.json` repository extractor, deterministic rolling `.srt`/`.vtt` transcript cleaner, and stdio MCP bridge for **[Lightspeak](https://lightspeak.dev/)** — 100% offline Apple Silicon MLX voice dictation (`0` cloud audio uploaded).

- **Streamable HTTP MCP Endpoint (7 tools, zero auth, 0 data retention):** `https://lightspeak.dev/mcp`
- **Official MCP Registry:** `build.hyperdrive/lightspeak`
- **Agent Skill Card:** [lightspeak.dev/SKILL.md](https://lightspeak.dev/SKILL.md)
- **Free Browser Transcript Cleaner & MCP Playground:** [lightspeak.dev/tools/transcript-cleaner/](https://lightspeak.dev/tools/transcript-cleaner/) · [lightspeak.dev/tools/mcp-playground/](https://lightspeak.dev/tools/mcp-playground/)
- **Homebrew Cask (7-Day Free Mac DMG Early Access through Dec 27, 2026 · 23:59 PST):** `brew install --cask hyperdrive-build/tap/lightspeak`

## Quick Connect (Zero Install)

### Claude Code
```bash
claude mcp add --transport http lightspeak https://lightspeak.dev/mcp
```

### Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.lightspeak]
url = "https://lightspeak.dev/mcp"
```

### Cursor / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "lightspeak": {
      "url": "https://lightspeak.dev/mcp"
    }
  }
}
```

## Offline CLI Quick Start (Zero Dependencies · 0 Bytes Uploaded)

```bash
# Scan your current repo and generate a ready-to-drop Lightspeak vocabulary.json
node bin/lightspeak-mcp.mjs scan . --out ~/Library/Application\ Support/Lightspeak/vocabulary.json

# Clean rolling 3-line-duplicated YouTube yt-dlp / Zoom .vtt or .srt captions locally
node bin/lightspeak-mcp.mjs clean-vtt lecture.en.vtt

# Run Cleanup.swift-parity English dictation cleanup locally
node bin/lightspeak-mcp.mjs cleanup "um run cube cuddle on post gres q l and uh check the the swift u i build"

# Or bridge any stdio-only MCP client to https://lightspeak.dev/mcp
node bin/lightspeak-mcp.mjs --mcp
```

## Live Remote MCP Tools (`https://lightspeak.dev/mcp`)

| Tool | Description |
|---|---|
| `lightspeak_cleanup_dictation` | Deterministic `Cleanup.swift`-parity engine: strips English fillers, collapses stutters, applies longest-match-first replacements across 14 languages. |
| `lightspeak_clean_srt_vtt` | Converts rolling YouTube `yt-dlp` / Zoom `.vtt` and `.srt` files into deduplicated prose/Markdown. |
| `lightspeak_generate_vocabulary` | Generates a ready-to-import `vocabulary.json` from technical terms or code snippets. |
| `lightspeak_get_starter_pack` | Returns Lightspeak's built-in `engineering`, `medical`, or `legal` vocabulary packs. |
| `lightspeak_benchmark_savings` | Calculates annual hours saved and 3-year TCO vs Wispr Flow, Superwhisper, and MacWhisper. |
| `lightspeak_info_and_install` | Verified Apple-notarized DMG SHA-256, Homebrew Cask, and native `lightspeak mcp` info. |
| `send_feedback` | Reports bugs, unexpected output, or missing capabilities directly to maintainers. |

## 2026 Honest Buyer Comparison: Pick Them If / Pick Us If

| App | Pricing (2026) | Privacy / Audio Processing | Pick Them If... | Pick Lightspeak If... |
|---|---|---|---|---|
| **Lightspeak** (`lightspeak.dev`) | **$99 once** (Lifetime, 2 Macs) or **$39/yr** (3 Macs) | **100% on-device Apple Silicon MLX** (Whisper Large v3 Turbo / Cohere Transcribe + local 0.6B code formatter), **0 bytes uploaded** | — | You dictate proprietary code, client notes, or medical/legal text on Apple Silicon, want `vocabulary.json` + CLI + local `lightspeak mcp`, and refuse `$180/yr` cloud subscriptions. |
| **Wispr Flow** | `$15/mo` (`$180/yr` Pro) | Cloud audio + cloud LLM rewriting | You want heavy cloud LLM rewriting across Windows, iOS, and Mac and do not mind uploading microphone audio to cloud servers. | You want strict airplane-mode offline privacy on macOS, predictable deterministic cleanup, and a `$99` one-time license. |
| **Superwhisper** | `$249` Lifetime (or `$8.49/mo`) | Local + optional cloud modes | You already own Superwhisper or rely on its custom multi-mode cloud prompt templates. | You want native MLX speed, built-in IDE code formatting, native `lightspeak` CLI/MCP, and `$150` lower lifetime cost (`$99` vs `$249`). |
| **MacWhisper** | Free / `€59` Pro | Local macOS | Your primary workflow is batch-transcribing long recorded podcast/meeting files with speaker diarization UI. | Your primary workflow is fast cursor-anywhere push-to-talk dictation into Cursor, Claude Code, Terminal, and Slack. |
| **Apple Dictation** | Free (built-in) | Mixed local/Apple servers | You only dictate short casual messages and don't need technical vocabulary (`kubectl`, `PostgreSQL`, `SwiftUI`) or code formatting. | You dictate technical identifiers, want custom `vocabulary.json` replacements, and need consistent accuracy across 14 languages. |

*(Full breakdowns: [Lightspeak vs Wispr Flow](https://lightspeak.dev/compare/lightspeak-vs-wispr-flow) · [vs Superwhisper](https://lightspeak.dev/compare/lightspeak-vs-superwhisper) · [vs MacWhisper](https://lightspeak.dev/compare/lightspeak-vs-macwhisper))*

## License

MIT © 2026 [Hyperdrive](https://hyperdrive.build/)
