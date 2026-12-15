# Voica — Academic PDF & arXiv Clean Flow

Clean academic PDFs and arXiv papers for narration with deterministic pronunciation rules via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/voica`
- **Streamable HTTP Endpoint:** `https://getvoica.com/mcp` (zero auth, zero installation)
- **Website:** [`https://getvoica.com/`](https://getvoica.com/)
- **Agent Skill Manifest:** [`https://getvoica.com/SKILL.md`](https://getvoica.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://getvoica.com/.well-known/mcp/server-card.json`](https://getvoica.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http voica https://getvoica.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "voica": {
      "url": "https://getvoica.com/mcp"
    }
  }
}
```

## Live Tools (6)

- `voica_fetch_arxiv_clean_flow` — Fetch a live arXiv paper by ID or URL (e.g. 1706.03762) and return a Clean Flow spoken script with citations stripped, academic pronunciatio
- `voica_clean_flow` — Strip running headers, page numbers, arXiv margin stamps, footnotes, and [12, 14]/(Author et al., 2024) citations from raw PDF or academic t
- `voica_apply_pronunciation` — Apply Voica offline academic & tech pronunciation rules (arXiv, LaTeX, NeurIPS, PyTorch, LoRA, SQL, RLHF, LLM, macOS, iOS) plus optional cus
- `voica_extract_outline` — Extract navigable section/chapter headings (or paragraph jump anchors) with estimated audio start timestamps from a paper or document.
- `voica_estimate_listen_time` — Estimate spoken audiobook/narration duration across 1.0x, 1.25x, 1.5x, 1.75x, and 2.0x playback speeds.
- `voica_compare_raw_vs_clean` — Audit raw PDF text vs Voica Clean Flow side-by-side, quantifying silenced headers, footnotes, citations, and spoken seconds saved.
