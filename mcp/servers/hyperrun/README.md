# HyperRun — Edge Web Fetch, Map & Extraction

Fetch clean Markdown, map sites, and run batch structured web extraction at the edge via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/hyperrun`
- **Streamable HTTP Endpoint:** `https://hyperrun.dev/mcp` (zero auth, zero installation)
- **Website:** [`https://hyperrun.dev/`](https://hyperrun.dev/)
- **Agent Skill Manifest:** [`https://hyperrun.dev/SKILL.md`](https://hyperrun.dev/SKILL.md)
- **SEP-1649 Server Card:** [`https://hyperrun.dev/.well-known/mcp/server-card.json`](https://hyperrun.dev/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http hyperrun https://hyperrun.dev/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "hyperrun": {
      "url": "https://hyperrun.dev/mcp"
    }
  }
}
```

## Live Tools (12)

- `webgrid_fetch` — Fetch any live public http/https URL on Cloudflare Edge and extract clean Markdown (with Next.js/Nuxt/Remix SSR hydration recovery, cookie/n
- `webgrid_map` — Discover clean, crawlable URLs on a target site from robots.txt, sitemap.xml, llms.txt, and same-origin HTML links, automatically filtering
- `webgrid_batch` — Parallel edge batch extraction for up to 10 public URLs with $0 failed-URL billing, bot-challenge detection, optional deterministic JSON sch
- `webgrid_audit` — Run a live 0-100 AI Search (AEO/GEO) & Coding-Agent Readiness Audit on any public URL: evaluates OAI-SearchBot/PerplexityBot/ClaudeBot robot
- `webgrid_diff` — Compute deterministic SHA-256 content-hash diff between previous and current extracted page content (or fetch current URL live vs previousCo
- `webgrid_extract` — Extract structured JSON or Clean Markdown from cached URLs or inline HTML across 30+ built-in schemas (use webgrid_fetch for live public URL
- `webgrid_radar_complaints` — Query live 1-2 star App Store user meltdown clusters from our 327K+ review corpus.
- `benchmark_interrupted_job` — Run HyperRun's reproducible interrupted-job checkpoint failover and strict budget-cap benchmark.
- `loopos_impact_queue` — Return ranked crash traces and conversion leaks weighted by DeskZero tickets x customer MRR (with automatic browser-noise suppression and An
- `deskzero_resolve_ticket` — Create & resolve a support ticket grounded in the user's live LoopOS session/error traces.
- `deskzero_send_email` — Send transactional email through multi-tenant AWS SES gated by warm-up breakers & Zero-Loss guard.
- `mesh_status` — Inspect outbound-only worker nodes, edge cache stats, and queued job depth.
