---
name: webgrid
description: "24/7 self-healing headless web scraping, structured extraction, and selector monitoring via MCP."
---

# WebGrid — Agent Setup (SKILL.md)

> 24/7 Self-Healing Web & App Store Extractor Cloud + $0 M5 VLM/Whisper Enrichment
> Part of the **3-Organ Autonomous Cloud** (`WebGrid` + `LoopOS` + `DeskZero`) — `$29/mo` single organ or `$49/mo` all 3 organs unified.

## 60-Second MCP Connection
- **Streamable HTTP MCP:** `https://webgrid.dev/mcp`
- **Primary Tool:** `webgrid_extract`
- **God Feature:** Self-Healing Schema Canary + Zero-COGS M5 Multimodal Enrichment Mesh

## MCP Tools (`POST https://webgrid.dev/mcp`)
1. `webgrid_extract` — Extract structured JSON/Markdown across 34 self-healing extractors (R2 cache hit first at `$0.00`, Zero-Loss 402 gate on variable browser/proxy tiers, outbound M5 pull enqueue for PDF/audio).
2. `webgrid_radar_complaints` — Query 1–2★ App Store meltdown clusters & wedges across 327K+ indexed reviews at `$0.00`.
3. `webgrid_canary_status` — Run or inspect all 34 deterministic golden-schema canaries and `<3m` MTTR auto-repair receipts.
4. `webgrid_enrich_m5` — Stage raw PDF/audio/text on Cloudflare Edge into R2 and enqueue outbound-only `m5_mesh_v1` VLM OCR / Whisper ASR jobs at `$0.00` (0 inbound home ports, 0 home-IP 3rd-party scrapes).
5. `mesh_status` — Inspect active outbound-only M5 worker nodes, queue depth, and 100% unplug-all-Macs Edge readiness.

## REST API Surface
- `GET  https://webgrid.dev/healthz` — Edge readiness, extractor count, canary summary, Radar corpus stats
- `GET  https://webgrid.dev/v1/grid/extractors` — Full catalog of 34 extractors
- `POST https://webgrid.dev/v1/grid/extract` — Run extraction (auto-detect or explicit extractor)
- `POST https://webgrid.dev/v1/grid/enrich` — Enqueue outbound-only M5 VLM/Whisper enrichment (`m5_mesh_v1`)
- `GET  https://webgrid.dev/v1/grid/canaries` · `POST https://webgrid.dev/v1/grid/canaries/run` · `POST https://webgrid.dev/v1/grid/canaries/repair`
- `GET  https://webgrid.dev/v1/grid/radar/complaints` · `GET https://webgrid.dev/v1/grid/radar/clusters` · `GET https://webgrid.dev/v1/grid/radar/wedges/:appId`
- `POST https://webgrid.dev/v1/mesh/pull` · `POST https://webgrid.dev/v1/mesh/result/:id` · `GET https://webgrid.dev/v1/mesh/jobs/:id` · `POST https://webgrid.dev/v1/mesh/jobs/:id/spillover` · `GET https://webgrid.dev/v1/mesh/status`
- `GET  https://webgrid.dev/v1/zero-loss/status` — Inspect tenant COGS cap & guaranteed `>=65%` gross margin floor

## Pricing & Zero-Loss Guarantee
- **Free (`$0/mo`):** `$0.00` unsubsidized variable cloud COGS; runs `r2_cache_hit`, `d1_included_read`, `static_or_wasm`, and `home_m5_pull` jobs at `$0.00`.
- **WebGrid Pro (`$29/mo`):** `$9.2365` cycle variable COGS usageCap (`<=35%` of net revenue, `>=65%` gross margin floor) -> `https://webgrid.dev/buy/pro-webgrid`
- **All-3 Startup Suite (`$49/mo`):** `WebGrid + LoopOS + DeskZero` unified (`$15.6065` COGS usageCap, `>=65%` floor) -> `https://webgrid.dev/buy/startup-suite`
