# FolioPDF — PDF Structure & Book Scan Audit

Audit PDF bytes, diagnose scan quality, and plan offline book digitization batches via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/foliopdf`
- **Streamable HTTP Endpoint:** `https://getfoliopdf.com/mcp` (zero auth, zero installation)
- **Website:** [`https://getfoliopdf.com/`](https://getfoliopdf.com/)
- **Agent Skill Manifest:** [`https://getfoliopdf.com/SKILL.md`](https://getfoliopdf.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://getfoliopdf.com/.well-known/mcp/server-card.json`](https://getfoliopdf.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http foliopdf https://getfoliopdf.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "foliopdf": {
      "url": "https://getfoliopdf.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `foliopdf_audit_pdf_bytes` — Stateless, zero-retention structural audit of a base64-encoded PDF (<= 2 MB, processed purely in memory, never logged or stored): returns PD
- `foliopdf_plan_book_digitization` — Calculate a complete physical book digitization plan: total camera captures, estimated on-device FolioPDF ANE flattening time (160 ms/page),
- `foliopdf_diagnose_scan_quality` — Diagnose crooked book scans, spine gutter shadows, missing OCR text layers, or non-fillable raster forms, and return quantified repair presc
- `foliopdf_compare_pdf_scanners` — Honest 2026 multi-year total-cost-of-ownership (TCO), OCR-credit-pack, and offline privacy comparison between FolioPDF, vFlat Scan, PDF Expe
- `foliopdf_generate_acroform_manifest` — Generate a clean ISO 32000-1 AcroForm field layout manifest (field names, /FT types, page rects in points, default appearances, and tab orde
