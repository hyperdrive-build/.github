---
name: voica
description: "1-URL Remote Streamable HTTP MCP server (https://getvoica.com/mcp) + zero-install CLI for cleaning academic PDFs and arXiv papers for audio listening — fetches live arXiv papers, strips running headers, page numbers, foo"
---

# Voica Clean Flow — 1-URL Remote MCP Server & CLI Skill

Connect directly with **one URL** (zero auth, zero install, Streamable HTTP + SEP-2127 Server Card):
- **Remote MCP Endpoint:** `https://getvoica.com/mcp`
- **Live Browser Playground:** `https://getvoica.com/tools/mcp-playground/`
- **SEP-2127 Server Card:** `https://getvoica.com/.well-known/mcp/server-card.json` (and `/.well-known/mcp.json`)

## 1-Command Connect (Claude Code, Claude Desktop, Cursor, ChatGPT Connectors)

```bash
# Claude Code
claude mcp add --transport http voica https://getvoica.com/mcp
```

**Claude Desktop / Claude.ai Web:** `Settings → Connectors → Add custom connector` → URL: `https://getvoica.com/mcp`

**Cursor / Windsurf (`mcp.json`):**
```json
{
  "mcpServers": {
    "voica": {
      "url": "https://getvoica.com/mcp"
    }
  }
}
```

### 6 Remote MCP Tools (`https://getvoica.com/mcp`)
1. `voica_fetch_arxiv_clean_flow` — Fetch any live arXiv paper by ID or URL (`1706.03762`, `2106.09685`) and return a Clean Flow spoken script with citations stripped, academic pronunciations applied, and listening-time estimates.
2. `voica_clean_flow` — Strip running journal headers, arXiv margin stamps, page numbers, footnotes, and `[12, 14]` / `(Author et al., 2024)` citations while healing line-break hyphens and preserving compound hyphens (`self-attention`, `left-to-right`).
3. `voica_apply_pronunciation` — Apply Voica's 10 built-in academic/tech pronunciation rules (`arXiv → archive`, `LaTeX → lay-tech`, `NeurIPS → neuro-ips`, `PyTorch → pie-torch`, `LoRA → low-rah`, `SQL → sequel`, `RLHF → R L H F`, `LLM → L L M`, `macOS`, `iOS`) plus optional custom user overrides.
4. `voica_extract_outline` — Extract navigable sections, chapters, or paragraph jump anchors with estimated audio start timestamps (`mm:ss`).
5. `voica_estimate_listen_time` — Listening time calculator across `1.0×`, `1.25×`, `1.5×`, `1.75×`, and `2.0×`.
6. `voica_compare_raw_vs_clean` — Side-by-side noise audit quantifying silenced interruptions and spoken seconds saved.

## Zero-Install Local CLI & Offline WAV Export (`cli.mjs`)

```bash
# Clean a local PDF or text file to stdout
curl -sSL https://getvoica.com/cli.mjs | node - clean paper.pdf

# Compare raw vs Clean Flow noise reduction (JSON)
curl -sSL https://getvoica.com/cli.mjs | node - compare paper.pdf

# Estimate listening time across 1.0x-2.0x speeds
curl -sSL https://getvoica.com/cli.mjs | node - estimate paper.txt

# Render offline Clean Flow WAV audio on macOS
curl -sSL https://getvoica.com/cli.mjs | node - audio paper.txt --out clean.wav
```

## Companion Native iOS & iPadOS App
- **Voica (App Store):** https://apps.apple.com/app/id6844423761
- **Web Preview Tool:** https://getvoica.com/tools/pdf-to-clean-audio/
- **PDF & Book Listening Time + Speed Calculator:** https://getvoica.com/tools/pdf-listening-time-speed-calculator/
- **Offline iOS TTS Comparisons (Speechify, Voice Dream Reader, Éist, Speech Central, ElevenReader):** https://getvoica.com/compare/eist/ · https://getvoica.com/compare/speech-central/ · https://getvoica.com/compare/voice-dream-reader/
- 100% offline on-device PDF (geometric 2-column reordering), EPUB, and camera book-scan narration with synchronized word highlighting, section outline jump, passage bookmarks, offline pronunciation dictionary, and 15 free full documents every month.
