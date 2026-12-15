# DeskZero — Support Triage & Web Extraction

Triage support signals, extract structured web data, and query App Store complaint trends via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/deskzero`
- **Streamable HTTP Endpoint:** `https://deskzero.dev/mcp` (zero auth, zero installation)
- **Website:** [`https://deskzero.dev/`](https://deskzero.dev/)
- **Agent Skill Manifest:** [`https://deskzero.dev/SKILL.md`](https://deskzero.dev/SKILL.md)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http deskzero https://deskzero.dev/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "deskzero": {
      "url": "https://deskzero.dev/mcp"
    }
  }
}
```

## Live Tools (12)

- `webgrid_fetch` — Fetch any live public http/https URL on Cloudflare Edge and extract clean Markdown, SaaS pricing tiers, HTML tables, or JSON-LD ($0 failed-r
- `webgrid_extract` — Extract structured JSON or Clean Markdown from cached URLs or inline HTML across 30+ built-in schemas (use webgrid_fetch for live public URL
- `webgrid_radar_complaints` — Query live 1-2 star App Store user meltdown clusters from our 327K+ review corpus.
- `benchmark_interrupted_job` — Run HyperRun's reproducible interrupted-job checkpoint failover and strict budget-cap benchmark.
- `loopos_impact_queue` — Return ranked crash traces and conversion leaks weighted by DeskZero tickets x customer MRR.
- `deskzero_resolve_ticket` — Create & resolve a support ticket grounded in the user's live LoopOS session/error traces.
- `deskzero_send_email` — Send transactional email through multi-tenant AWS SES gated by warm-up breakers & Zero-Loss guard.
- `mesh_status` — Inspect outbound-only worker nodes, edge cache stats, and queued job depth.
- `deskzero_notify_pr_merge` — Trigger Auto-Reply-on-PR-Merge for all DeskZero tickets linked to a merged LoopOS fix PR (in-app $0 reply + Zero-Loss/breaker-guarded SES em
- `deskzero_create_workspace` — Provision a persisted DeskZero Free workspace (orgId) and return ready-to-use MCP, <3.5 KB widget embed, GitHub PR-merge webhook, and Polar
- `deskzero_record_trace` — Record a live production error stack trace and optional customer identity/MRR so DeskZero resolves incoming tickets at $0.00/ticket.
- `deskzero_verify_dns` — Run live Cloudflare DoH verification for SPF, DKIM, and DMARC records on a sending domain before enabling Direct AWS SES ($0.10/1k).
