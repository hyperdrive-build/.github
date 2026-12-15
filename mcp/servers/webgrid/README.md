# WebGrid — Structured Web Extraction & Signals

Extract product prices, app reviews, and structured web data as clean JSON over Streamable HTTP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/webgrid`
- **Streamable HTTP Endpoint:** `https://webgrid.dev/mcp` (zero auth, zero installation)
- **Website:** [`https://webgrid.dev/`](https://webgrid.dev/)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http webgrid https://webgrid.dev/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "webgrid": {
      "url": "https://webgrid.dev/mcp"
    }
  }
}
```

## Live Tools (8)

- `webgrid_extract` — Extract structured JSON or Clean Markdown from any supported URL (30+ extractors + R2 cache).
- `webgrid_radar_complaints` — Query live 1-2 star App Store user meltdown clusters from our 327K+ review corpus.
- `loopos_impact_queue` — Return ranked crash traces and conversion leaks weighted by DeskZero tickets x customer MRR.
- `deskzero_resolve_ticket` — Create & resolve a support ticket grounded in the user's live LoopOS session/error traces.
- `deskzero_send_email` — Send transactional email through multi-tenant AWS SES gated by warm-up breakers & Zero-Loss guard.
- `mesh_status` — Inspect outbound-only M5 GPU mesh nodes, R2 cache stats, and queued job depth.
- `webgrid_canary_status` — Run or inspect all 34 deterministic golden-schema canaries and <3m MTTR auto-repair receipts.
- `webgrid_enrich_m5` — Stage PDF/audio/text on Cloudflare Edge into R2 and enqueue an outbound-only $0 M5 VLM/Whisper enrichment job (m5_mesh_v1).
