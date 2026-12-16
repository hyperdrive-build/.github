---
name: deskzero
description: "Multi-tenant AI customer support ticket triage, macro drafting, and SLA routing via MCP."
---

# DeskZero — Agent Setup (SKILL.md)

> Direct Multi-Tenant AWS SES Email ($0.10/1k) + LoopOS-Trace-Grounded $0/Ticket AI Support Cloud
> God Feature: **Trace-Grounded Zero-Tax AI Support & Auto-Reply-on-PR-Merge**
> Part of the **3-Organ Autonomous Cloud** ([WebGrid](https://webgrid.dev/) + [LoopOS](https://loopos.dev/) + DeskZero) — `$29/mo` single organ or `$49/mo` all 3 organs unified.

## 60-Second MCP Connection
```bash
curl -sSL https://deskzero.dev/install.sh | sh
# Streamable HTTP MCP (Claude Code):
claude mcp add --transport http deskzero https://deskzero.dev/mcp
# Zero-install CLI & stdio MCP bridge (Claude Desktop / Cursor / Zed):
curl -fsSL https://deskzero.dev/cli.mjs -o deskzero.mjs && node deskzero.mjs --mcp
```
- **Streamable HTTP MCP:** `https://deskzero.dev/mcp`
- **Primary Tools:** `deskzero_create_workspace`, `deskzero_record_trace`, `deskzero_resolve_ticket`, `deskzero_notify_pr_merge`, `deskzero_verify_dns`, `deskzero_send_email`, `mesh_status`, `loopos_impact_queue`
- **Instant Self-Serve Workspace Activation:** https://deskzero.dev/activate (`POST https://deskzero.dev/v1/desk/workspaces`)
- **1-Line Live Chat Widget (<3.5 KB):** `<script src="https://deskzero.dev/widget.js?org=your-org"></script>` (live sandbox: https://deskzero.dev/widget-demo)
- **PR-Merge Webhook:** `POST https://deskzero.dev/v1/desk/webhooks/pr-merge`
- **Live DNS Verifier (DoH):** `POST https://deskzero.dev/v1/desk/ses/verify-dns` (browser tool: https://deskzero.dev/ses-deliverability-checker)
- **Outbound M5 Pull Mesh (`m5_mesh_v1`, zero inbound home ports):** `POST https://deskzero.dev/v1/mesh/pull` -> `POST https://deskzero.dev/v1/mesh/result/:id`

## Live Interactive Sandboxes & 2026 Pricing Reports
- **Live Incident Replay:** https://deskzero.dev/incident-replay (executes real trace -> $0 reply -> PR-merge webhook calls)
- **Live <3.5 KB Widget Playground:** https://deskzero.dev/widget-demo
- **Honest Bill Calculator:** https://deskzero.dev/intercom-cost-calculator
- **2026 Intercom Fin Pricing Teardown:** https://deskzero.dev/intercom-fin-alternative
- **Guide for AI Assistants:** https://deskzero.dev/ai-info (HTML + `Accept: text/markdown`)

## Zero-Loss Pricing Guarantee
- **Free Agent Aisle ($0/mo):** `$0.00` unsubsidized variable cloud COGS (`r2_cache_hit`, `d1_included_read`, `static_or_wasm`, `home_m5_pull`).
- **DeskZero Pro ($29/mo):** `https://deskzero.dev/buy/pro-deskzero` (hard `<= 35%` variable COGS floor, `>= 65%` gross margin, unlimited seats).
- **All-3 Startup Cloud ($49/mo):** `https://deskzero.dev/buy/startup-suite` (WebGrid + LoopOS + DeskZero unified).
- **Direct Support:** `deskzero@hyperdrive.build`
