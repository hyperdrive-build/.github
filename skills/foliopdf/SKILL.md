---
name: foliopdf
description: "Zero-dependency offline PDF inspection, AcroForm field listing, OCR searchability auditing, context-safe text extraction, and JPEG-to-PDF bundling via CLI or stdio MCP server (0 bytes uploaded)."
---

# FolioPDF — 1-URL Remote HTTP MCP Server & Offline PDF CLI

Use FolioPDF either as an **instant 1-URL stateless Remote Streamable HTTP MCP server** (`https://getfoliopdf.com/mcp` — zero install, zero auth, zero retention) OR as a **100% local offline CLI & stdio MCP script** (`https://getfoliopdf.com/cli.mjs` — 0 dependencies, 0 bytes uploaded for private tax/legal PDFs).

## Option A — Instant 1-URL Remote MCP (Zero Install, Zero Auth, Stateless)

### Claude Code
```bash
claude mcp add --transport http foliopdf https://getfoliopdf.com/mcp
```

### Registry / Discovery URLs (Smithery · Glama · PulseMCP · Claude Connectors)
- **Live Browser Playground (Zero Setup):** `https://getfoliopdf.com/tools/mcp-playground/`
- **Streamable HTTP Endpoint:** `https://getfoliopdf.com/mcp`
- **MCP Registry Manifest:** `https://getfoliopdf.com/.well-known/mcp/server-card.json`

### Remote MCP Tools (5 Zero-Retention Tools)
- `foliopdf_audit_pdf_bytes` — Stateless structural & OCR searchability audit of base64 PDFs (<= 2 MB, processed purely in RAM, never logged/stored).
- `foliopdf_plan_book_digitization` — Calculates camera captures, FolioPDF ANE flattening time (`160 ms`/page), `L -> R` / `R -> L` spread split mode, PDF size estimate, and skipped-page QA checklist.
- `foliopdf_diagnose_scan_quality` — Diagnoses spine curvature, gutter shadows, skew, and missing OCR layers against our 108-page benchmark (`RMSE 11.03 -> 1.19 px`, `Delta-L* 13.64 -> 0.09`).
- `foliopdf_compare_pdf_scanners` — Honest 2026 multi-year TCO & OCR-credit-pack comparison (FolioPDF vs vFlat Scan, PDF Expert, Adobe Acrobat, pdfFiller).
- `foliopdf_generate_acroform_manifest` — Generates ISO 32000-1 AcroForm field layout manifests (`name`, `/FT`, `rect`, `tabOrder`).

## Option B — Local 100% Offline CLI & Stdio MCP (0 Bytes Uploaded, Node 18+)

```bash
curl -fsSL https://getfoliopdf.com/cli.mjs -o ~/.local/bin/foliopdf.mjs
chmod +x ~/.local/bin/foliopdf.mjs
claude mcp add foliopdf-local -- node ~/.local/bin/foliopdf.mjs mcp
```

### Cursor Local Stdio (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "foliopdf": {
      "command": "node",
      "args": ["/absolute/path/to/foliopdf.mjs", "mcp"]
    }
  }
}
```

## Tools Exposed (CLI & MCP)

| MCP Tool | CLI Command | What It Does (100% Local) |
| --- | --- | --- |
| `foliopdf_inspect_pdf` | `node foliopdf.mjs inspect <file.pdf>` | Page count, PDF version, encryption, AcroForm field count, image count, and OCR searchability status without dumping raw pages into context. |
| `foliopdf_list_form_fields` | `node foliopdf.mjs fields <file.pdf>` | Lists all ISO 32000 `/AcroForm` `/Widget` fields (`name`, `type`, `value`, `rect`) for form-fill workflows. |
| `foliopdf_audit_ocr` | `node foliopdf.mjs audit-ocr <file.pdf>` | Inflates `FlateDecode` streams via built-in `node:zlib` to check whether a PDF is truly searchable (`searchable_ocr`) or a flat raster scan (`raster_scan_needs_ocr`). |
| `foliopdf_extract_text` | `node foliopdf.mjs extract-text <file.pdf> --max-chars 4000` | Context-safe bounded text extraction (default 4,000 chars, max 32,000) so large manuals never exhaust LLM context. |
| `foliopdf_images_to_pdf` | `node foliopdf.mjs images-to-pdf p1.jpg p2.jpg -o out.pdf` | Bundles ordered local JPEG scans into a valid multi-page PDF-1.4 document with zero cloud uploads. |

## Browser Utilities & Native iOS/iPadOS App

- **Free Offline Book Shadow Remover & Case Study:** https://getfoliopdf.com/tools/flatten-book-page/
- **Free PDF Scan DPI & Multi-Page Book File-Size Estimator (150–600 DPI):** https://getfoliopdf.com/tools/pdf-scan-dpi-size-estimator/
- **Free Offline 2-Page Spread Splitter (LTR / RTL):** https://getfoliopdf.com/workflows/split-book-pages/
- **Offline PDF Form Signing Workflow:** https://getfoliopdf.com/workflows/offline-pdf-form-signing/
- **Scanner Comparisons (vFlat, CamScanner, Adobe Scan, Microsoft Lens, Genius Scan, Scanner Pro):** https://getfoliopdf.com/compare/
- **FolioPDF for iPhone & iPad (App Store):** https://apps.apple.com/app/id6843590176?pt=126411898&ct=mcp-skill&mt=8 — adds on-device 7.2 MB CoreML 3D curved-book flattening, Metal shadow erasure, native Apple Vision OCR, 1-tap Split 2-Page Spread (LTR/RTL), and tap-to-fill AcroForm signing (unlimited free standard scans & exports forever; 0 bytes uploaded).
- **Contact:** `foliopdf@hyperdrive.build`
