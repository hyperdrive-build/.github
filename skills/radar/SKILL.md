---
name: radar
description: "Find iOS app opportunities from live App Store data and turn one into a build spec. Use when the user asks what app to build, which App Store niche or keyword to target, why users hate an app, how a competitor prices, or"
---

# Radar

Radar reads the live US App Store (iTunes Search, Customer Reviews RSS, product pages) and scores two kinds of opening:

- **Meltdowns**: apps people pay for (an in-app purchase or an upfront price) whose recent reviews are turning 1–2★ (Meltdown Score 0–100, published at https://appstoreradar.com/method).
- **Keywords**: App Store searches people type, each with Popularity (0–100, from how few letters Apple's autocomplete needs to suggest it, plus Apple's own Apple Ads score, 5–100, for each genre's top 500 searches) and Difficulty (0–100, from the top 5's ratings and names). Thin ones have a #1 with proven demand over a weak #2–#5, or nobody selling a lifetime unlock (Thin-SERP Score 0–100).

## Connect

If the `radar` MCP tools aren't available, add them (no install):

```sh
claude mcp add --transport http radar https://appstoreradar.com/mcp
```

Codex: add `[mcp_servers.radar]` with `url = "https://appstoreradar.com/mcp"` to `~/.codex/config.toml`.
Cursor (1-click deeplink): `cursor://anysphere.cursor-deeplink/mcp/install?name=radar&config=eyJ1cmwiOiJodHRwczovL2FwcHN0b3JlcmFkYXIuY29tL21jcCJ9`
MCP Server Card (SEP-1649): `https://appstoreradar.com/.well-known/mcp/server-card.json` · AI Guide: `https://appstoreradar.com/ai-info`
Live scans of any app or keyword (Apple refuses review and search reads from cloud IPs, so these run on your machine): `curl -fsSLo ~/.local/share/radar-mcp.mjs https://appstoreradar.com/radar-mcp.mjs && claude mcp add radar -- node ~/.local/share/radar-mcp.mjs`.
The same file is a terminal command when given one: `node ~/.local/share/radar-mcp.mjs meltdowns --genre Finance`, `… serps --thin-only`, `… app Notion`, `… keyword "visual timer"` (`--help` lists the flags).

## Tools

| Tool | Use it for |
|---|---|
| `list_meltdowns` | Incumbents to beat. Filter `genre`, `min_score`, `query`; page with `limit` (≤ 100) and `offset` (every row with a Radar Pro key). |
| `find_thin_serps` | Keywords to rank for. `min_popularity`, `max_difficulty`, `sort` (`score`, `popularity`, `easy`), `thin_only`, `lifetime_gap_only`, `group`; `limit` and `offset` as above. |
| `get_app_dossier` | One app (id or name): complaint themes with real excerpts, IAP ladder, ASO pack, build prompt. The local server reads any app live. |
| `scan_keyword` | A search term: top 10, weak spots, lifetime gap, autocomplete, #1's complaints, ASO pack, build prompt. The local server scans any term live. |
| `generate_release_test` | Turn an app's #1 recurring 1–2★ complaint into a reproducible pre-release QA gate (Markdown + `gh issue create` CLI + T+7d check). |
| `compare_apps` | Compare 2–5 iOS apps side-by-side on Meltdown Score, recent 1–2★ share, top complaints, IAP ceiling & lifetime-unlock gap. |
| `build_launch_brief` | Single-call iOS App Store launch brief for any niche/topic: top Thin SERPs, vulnerable incumbents, pricing wedge, ASO pack & CI gate. |
| `list_breaking_movers` | Longitudinal 7-day delta from Radar's daily archive: fastest-rising 1–2★ meltdown spikes & recent top-IAP price hikes. |

## From opportunity to build

1. Shortlist with `find_thin_serps` (thin + lifetime gap first, or popular and easy: `sort: "easy"` with a `min_popularity`) and `list_meltdowns` (score ≥ 55).
2. Prefer an opening where both line up: a thin keyword whose #1 is melting.
3. Pull the dossier. Treat each acute theme as a product rule (paywall → free core and a lifetime unlock; too expensive → one fair price under the incumbent; ads → none; forced login → on-device first; broken update → stable layout).
4. Hand the dossier's build prompt to the coding agent as the spec, then use its ASO pack as the starting listing.

## Reading the numbers

- Scores come from the latest 100 written reviews. Written reviews skew negative, so compare an app with its own all-time 1–2★ share (shown in every dossier), not with the raw number.
- The IAP list is the top 10 that Apple shows on the product page. "No lifetime" means none of those is a one-time unlock.
- Quote excerpts as user evidence; never present them as Radar's opinion.

## Live Data Reports & Free Tools

- https://appstoreradar.com/tools/keyword-packer/ — Free ($0, zero-login) App Store Keyword Popularity & 100-Char Packer backed by 8,171 official US Apple Search Ads terms across 16 App Store categories; strips Title/Subtitle duplicates and packs Apple's 100-byte keyword field by character density.
- https://appstoreradar.com/reports/app-store-review-analyzer-2026 — Paste ANY iOS App Store URL, App ID, or app name (all 2M+ US iOS apps, shareable `?app=<id>`) for a live 100-review 1–2★ complaint audit + GitHub/Linear Release Test exporter.
- https://appstoreradar.com/reports/app-store-keyword-difficulty-checker-2026 — Interactive US App Store keyword popularity, Apple Ads score, difficulty & Thin-SERP checker (1,087 keywords).
- https://appstoreradar.com/reports/app-store-subscription-fatigue-2026 — High-volume US iOS apps facing subscription, paywall, and billing backlash (live DB counts & category filter).
- https://appstoreradar.com/reports/low-competition-ios-niches-2026 — Vetted indie-founder US App Store niches ranked by demand, weak #2–#5 slots, and lifetime-unlock gaps.
- https://appstoreradar.com/reports/aso-tool-alternatives-pricing-2026 — Honest 2026 indie ASO pricing comparison & 3-yr TCO calculator (Radar $49 one-time vs Astro, Appfigures, AppTweak & Sensor Tower).
- https://appstoreradar.com/playground — Live interactive 9-tool MCP Playground (also rendered when opening `https://appstoreradar.com/mcp` in a browser), including `check_app_preflight` (ASO 30/30/100 lint, live public HTTPS Privacy/Support/Terms URL checks, Guideline 5.1.1(v) in-app deletion guard, and ready-to-paste Guideline 2.1 App Review Notes).
- https://appstoreradar.com/reports/app-store-breaking-movers-2026 — Live 7-day longitudinal breaking App Store meltdown spikes & IAP price hikes (RSS: `https://appstoreradar.com/feed/movers.xml`).
- `GET https://appstoreradar.com/api/live-scan?q=<url|id|name>` — JSON lookup for Radar's indexed apps (instant edge-cached `AppDossier`).
- `GET https://appstoreradar.com/ci/radar-release-gate.yml?app=<id>` — Zero-secret GitHub Actions workflow running weekly US App Store 1–2★ release-test checks in CI (`node radar-mcp.mjs ci-init <id>`).
- `GET https://appstoreradar.com/radar-chrome-extension.zip` — Manifest V3 Chrome/Arc/Brave overlay showing live Meltdown Scores & 1–2★ themes on any `apps.apple.com` page (2M+ apps).
