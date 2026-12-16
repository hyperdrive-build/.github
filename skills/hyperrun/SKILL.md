---
name: hyperrun
description: "Connect coding agents to HyperRun cloud workspaces, sandboxes, and LoopOS telemetry."
---

# HyperRun — Agent & MCP Setup (`/SKILL.md`)

> LoopOS connects error traces and analytics. DeskZero links support tickets and sends transactional email. WebGrid extracts structured web data on Cloudflare Edge with `$0` failed-request billing and hard `HTTP 402` budget caps so runaway agent loops never trigger surprise scraper bills. Compare monthly bills at https://hyperrun.dev/stack-cost-calculator and check issue scoring at https://hyperrun.dev/bug-prioritization.

## 10-Second MCP Setup (Claude Code, Cursor, Claude Desktop, Codex)

```bash
# Option A: Streamable HTTP MCP (Claude Code — zero key required for webgrid_fetch & benchmark)
claude mcp add --transport http hyperrun https://hyperrun.dev/mcp

# Option B: Provision an instant free workspace key (no card, 1,000 cached extractions + 100k events/mo)
curl -s -X POST https://hyperrun.dev/v1/keys/free \
  -H 'content-type: application/json' \
  -d '{"projectName":"my-app"}'

# Option C: Stdio MCP server for Claude Desktop / Cursor (zero npm install)
curl -fsSL https://hyperrun.dev/cli.mjs -o ~/.hyperrun-cli.mjs
node ~/.hyperrun-cli.mjs mcp
```

### `.mcp.json` (Claude Code / Streamable HTTP)

```json
{
  "mcpServers": {
    "hyperrun": {
      "type": "http",
      "url": "https://hyperrun.dev/mcp",
      "headers": {
        "Authorization": "Bearer hr_free_your_key"
      }
    }
  }
}
```

### Zero-Install One-Shot CLI (Node 18+)

```bash
curl -sL https://hyperrun.dev/cli.mjs | node - fetch https://example.com --mode markdown --max-tokens 1500
curl -sL https://hyperrun.dev/cli.mjs | node - map https://hyperrun.dev --limit 20
curl -sL https://hyperrun.dev/cli.mjs | node - batch https://example.com https://hyperrun.dev/quickstart --llms-full
curl -sL https://hyperrun.dev/cli.mjs | node - audit https://hyperrun.dev
curl -sL https://hyperrun.dev/cli.mjs | node - bench --steps 6 --interrupt 3 --budget 0.025 --plan suite
curl -sL https://hyperrun.dev/cli.mjs | node - init my-app
```

## MCP Endpoint & Registry Discovery

- Streamable HTTP MCP (JSON-RPC 2.0): `https://hyperrun.dev/mcp` (supports `initialize`, `notifications/initialized`, `ping`, `tools/list`, `tools/call`, `resources/list`, `prompts/list`)
- MCP Registry Server Card: `https://hyperrun.dev/server.json` · `https://hyperrun.dev/.well-known/mcp/server-card.json`

Available tools (12):
- `webgrid_fetch`: Fetch any live public `http`/`https` URL on Cloudflare Edge as clean Markdown (with Next.js `__NEXT_DATA__`/Nuxt/Remix SSR hydration recovery, cookie-banner pruning & heading-aware `maxTokens` budgeting), SaaS pricing JSON, HTML tables, JSON-LD, or raw `hydration` JSON (`$0` failed-request billing, bot-challenge detection, SSRF-safe, edge-cached).
- `webgrid_map`: Discover clean, crawlable URLs on any site from `robots.txt`, `sitemap.xml`, `llms.txt`, and HTML links (`include`/`exclude` filters, automatic auth & static-asset pruning).
- `webgrid_batch`: Parallel edge batch extraction for up to 10 URLs with `$0` failed-URL billing, Cloudflare/CAPTCHA challenge detection, deterministic JSON schema validation, and optional compiled `llms-full.txt` digest.
- `webgrid_audit`: Run a live 0–100 AI Search (AEO/GEO) & Coding-Agent Readiness Audit (`/ai-readiness`) checking AI search vs training crawlers, `/llms.txt` spec, JS-independence, JSON-LD, MCP discovery, and generating a starter `/llms.txt`.
- `webgrid_diff`: Compute deterministic SHA-256 content-hash diff between previous and live extracted page content with optional HMAC-SHA256 webhook signatures.
- `webgrid_extract`: Extract typed JSON or clean Markdown from cached URLs or inline HTML across 30+ built-in schemas.
- `webgrid_radar_complaints`: Query live 1–2 star App Store complaint clusters across 327K+ indexed reviews.
- `benchmark_interrupted_job`: Run HyperRun's reproducible checkpoint failover and hard budget-cap benchmark.
- `loopos_impact_queue`: List open production crash clusters ranked by occurrences, linked tickets and affected MRR — with automatic browser-noise suppression (`ResizeObserver`, `Script error.`, browser extensions) and Anti-Agentjacking prompt-injection sanitization.
- `deskzero_resolve_ticket`: Draft or send a customer support reply grounded in the customer's live failing trace (`$0.00/ticket`) with Anti-Agentjacking input sanitization.
- `deskzero_send_email`: Send transactional email via direct AWS SES v2 with automatic IP warm-up and `<0.1%` complaint protection.
- `mesh_status`: Inspect live queue health, edge cache hit rate, and worker throughput.

## REST Endpoints

- `POST /v1/keys/free` — Instant self-serve free API key & MCP config (`{"projectName":"my-app"}`, no card required)
- `GET /v1/keys/me` — Verify Bearer API key & inspect workspace usage
- `POST /v1/benchmark/interrupted-job` — Reproducible budget-capped & interrupted-job failover recovery benchmark (`/benchmark`)
- `POST /v1/grid/fetch` — Zero-auth public URL extractor (`{"url":"https://example.com","mode":"markdown|pricing|tables|jsonld|hydration","maxTokens":1500}`, SSRF-safe, edge-cached)
- `POST /v1/grid/map` — Site URL discovery via `robots.txt`, `sitemap.xml`, `llms.txt`, and HTML links (`{"url":"https://hyperrun.dev","limit":40}`)
- `POST /v1/grid/batch` — Parallel edge batch extraction (up to 10 URLs) with `$0` failed-URL billing, deterministic schema validation, and optional `compileLlmsFull` digest
- `POST /v1/grid/extract` — Structured web extraction (30+ built-in schemas, instant cached reads + full browser rendering on paid plans)
- `GET /v1/grid/canaries` — Live self-healing extractor health across all 30 schemas
- `POST /v1/loop/ingest` — `<1.5 KB` analytics & error trace ingestion
- `GET /v1/loop/bugs` — Open crash clusters ranked by monthly revenue affected
- `POST /v1/desk/tickets` — Create & resolve a trace-grounded support ticket (`$0.00/ticket`)
- `POST /v1/desk/email/send` — Direct AWS SES v2 transactional email dispatch
- `GET /api/traffic?days=7` — First-party bot-filtered web traffic summary (`schemaVersion: 2`)

## Plans & Flat Monthly Pricing

- **Free (`$0/mo`):** 1,000 cached WebGrid extractions, 100k LoopOS events/mo, status & changelog pages, and `/SKILL.md` + `/mcp` access. No credit card required.
- **Single Product (`$29/mo`):** Pick WebGrid, LoopOS, or DeskZero with 50k cached extractions or 1M events/mo on the applicable plan and unlimited team seats.
- **Complete Suite (`$49/mo`):** WebGrid + LoopOS + DeskZero on one shared customer record, support replies with trace context, prioritized fix proposals, and `$0.10/1k` direct AWS SES email.
- **Scale (`$299/mo`):** High-volume browser renders, dedicated SES IP pool & warm-up, priority processing, and `99.99%` custom SLA.
