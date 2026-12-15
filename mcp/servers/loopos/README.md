# LoopOS — Crash Prioritization & Web Signals

Query crash triage signals, extract structured web data, and monitor App Store complaints via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/loopos`
- **Streamable HTTP Endpoint:** `https://useloopos.com/mcp` (zero auth, zero installation)
- **Website:** [`https://useloopos.com/`](https://useloopos.com/)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http loopos https://useloopos.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "loopos": {
      "url": "https://useloopos.com/mcp"
    }
  }
}
```

## Live Tools (10)

- `webgrid_fetch` — Fetch any live public http/https URL on Cloudflare Edge and extract clean Markdown, SaaS pricing tiers, HTML tables, or JSON-LD ($0 failed-r
- `webgrid_extract` — Extract structured JSON or Clean Markdown from cached URLs or inline HTML across 30+ built-in schemas (use webgrid_fetch for live public URL
- `webgrid_radar_complaints` — Query live 1-2 star App Store user meltdown clusters from our 327K+ review corpus.
- `benchmark_interrupted_job` — Run HyperRun's reproducible interrupted-job checkpoint failover and strict budget-cap benchmark.
- `loopos_impact_queue` — Return ranked crash traces and conversion leaks weighted by DeskZero tickets x customer MRR.
- `deskzero_resolve_ticket` — Create & resolve a support ticket grounded in the user's live LoopOS session/error traces.
- `deskzero_send_email` — Send transactional email through multi-tenant AWS SES gated by warm-up breakers & Zero-Loss guard.
- `mesh_status` — Inspect outbound-only worker nodes, edge cache stats, and queued job depth.
- `loopos_ingest_event` — Record a zero-cookie funnel event (page_view, tool_used, checkout_start) or symbolicated JS/Swift error trace.
- `loopos_queue_autopr` — Queue an outbound M5 Auto-PR reproduction job ($0 home_m5_pull by default; cloud browser_render Zero-Loss gated).
