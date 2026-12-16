---
name: pyur
description: "Offline, lossless JPEG EXIF & GPS metadata auditor and stripper CLI + stdio MCP server by Pyur (pyur.app). 0 dependencies, 0 KB uploaded."
---

# Pyur Portrait & Photo Privacy Skill (`pyur.app`)

## 1-URL Remote MCP Server (Zero Install · Claude Code / Cursor / Smithery / Glama / PulseMCP)

Connect directly to Pyur's stateless Streamable HTTP MCP endpoint at **`https://pyur.app/mcp`** with zero downloads:

```bash
claude mcp add --transport http pyur https://pyur.app/mcp
```

Exposes 5 live tools: `pyur_portrait_recipe` (returns calibrated skin + 3D window light JSON + pre-tuned live WebGL Studio deep link + `pyur://look?...` iOS Look Link), `pyur_audit_jpeg_base64` (binary JPEG EXIF/GPS audit), `pyur_compare_pricing`, `pyur_social_crop_spec`, and `pyur_local_privacy_guide`. Auto-discovery card: `https://pyur.app/.well-known/mcp/server-card.json`.

## Offline Lossless CLI & Local stdio MCP (`https://pyur.app/cli.mjs`)

Use Pyur's zero-dependency Node.js CLI & stdio MCP server (`https://pyur.app/cli.mjs`) to audit and losslessly strip hidden GPS coordinates, camera model/lens EXIF, XMP, and IPTC metadata from JPEG photos 100% locally — without re-encoding pixels or uploading photos to any server.

## Quick Start (Zero npm Install)

```bash
curl -fsSL https://pyur.app/cli.mjs -o pyur-privacy.mjs

# 1. Inspect a photo for exposed GPS & camera EXIF
node pyur-privacy.mjs inspect ./photo.jpg

# 2. Losslessly strip EXIF/GPS/XMP/IPTC (keeps exact compressed pixels, writes photo-clean.jpg)
node pyur-privacy.mjs strip ./photo.jpg

# 3. Audit an entire repo or web asset folder before deploying (exits 2 if GPS exposed)
node pyur-privacy.mjs audit ./public/images --fail-on-gps
```

## MCP Server Configuration (Claude Code / Cursor / Codex)

Download `pyur-privacy.mjs` once (or cache in `~/.local/bin/pyur-privacy.mjs`), then register as a local stdio MCP server:

```json
{
  "mcpServers": {
    "pyur-photo-privacy": {
      "command": "node",
      "args": ["/path/to/pyur-privacy.mjs", "--mcp"]
    }
  }
}
```

### Exposed MCP Tools
- **`pyur_inspect_exif(path)`** — Reads binary JPEG APP1 EXIF/GPS/XMP, APP13 IPTC, and COM segments offline and returns structured JSON (`gps_exposed`, `gps_latitude`, `gps_longitude`, `camera_make`, `camera_model`, `lens_model`, `date_taken`, `metadata_bytes`).
- **`pyur_strip_exif(path, in_place?, out_path?)`** — Losslessly strips APP1, APP13, and COM metadata segments while keeping the exact DCT scan bitstream untouched (zero re-encoding loss), then re-parses the output to prove `verified_remaining_tags: 0` and `verified_gps_exposed: false`.
- **`pyur_audit_dir(directory, max_files?)`** — Recursively scans a folder of JPEGs and reports any images exposing GPS coordinates or camera EXIF.

## Free Browser Tools (Zero Upload · No Sign-In · Watermark-Free)
- **Tools Hub:** https://pyur.app/tools/
- **Face & License Plate Privacy Blur:** https://pyur.app/tools/privacy-blur/
- **Before & After Portrait Split Maker:** https://pyur.app/tools/before-after/
- **Photo EXIF & GPS Stripper:** https://pyur.app/tools/strip-exif/

## Pyur for iPhone (`3.59 MB` · 100% On-Device Vision + Metal)
Natural skin retouching without plastic blur, interactive 3D Window Light, subject-aware Hide Passersby, and 1-tap Saved Looks: https://pyur.app/
