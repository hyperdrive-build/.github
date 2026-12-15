# Pyur — Portrait Relight & EXIF Privacy Audit

Generate natural portrait relighting recipes and audit JPEG EXIF/GPS metadata privacy via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/pyur`
- **Streamable HTTP Endpoint:** `https://pyur.app/mcp` (zero auth, zero installation)
- **Website:** [`https://pyur.app/`](https://pyur.app/)
- **Agent Skill Manifest:** [`https://pyur.app/SKILL.md`](https://pyur.app/SKILL.md)
- **SEP-1649 Server Card:** [`https://pyur.app/.well-known/mcp/server-card.json`](https://pyur.app/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http pyur https://pyur.app/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "pyur": {
      "url": "https://pyur.app/mcp"
    }
  }
}
```

## Live Tools (5)

- `pyur_portrait_recipe` — Get a calibrated natural skin + 3D window light recipe JSON and a pre-tuned live WebGL Studio URL (https://pyur.app/tools/portrait-studio/)
- `pyur_audit_jpeg_base64` — Audit a base64-encoded JPEG header for exposed GPS coordinates, camera model, software, and EXIF/XMP/IPTC metadata segments (stateless; noth
- `pyur_compare_pricing` — Compare Pyur (3.59 MB on-device portrait studio) pricing, privacy, and app size against Facetune, Remini, AirBrush, and Hypic using verified
- `pyur_social_crop_spec` — Return exact portrait export dimensions, aspect ratio, head-safe margins, and zero-upload Pyur browser tool URL for a target social platform
- `pyur_local_privacy_guide` — Return the zero-upload local workflow (browser tools + offline CLI/MCP) to hide passersby, blur license plates, or strip GPS/EXIF metadata w
