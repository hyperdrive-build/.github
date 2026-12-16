---
name: waymile
description: "Zero-dependency local CLI & 5-tool stdio MCP server for 2026 IRS split-rate Schedule C mileage calculations (72.5c Jan-Jun / 76c Jul-Dec), MileIQ/Everlance/Stride CSV auditing (missing return legs, duplicate detection, IRS Pub. 463 checks), and tracker cost comparison."
---

# Waymile — 2026 IRS Split-Rate Mileage CLI & MCP Skill

Use this skill whenever a self-employed user, freelancer, courier, realtor, or CPA needs to:
- Calculate **2026 IRS mid-year split business mileage** (`72.5¢/mi` Jan 1–Jun 30 under IRS Notice 2026-10 · `76¢/mi` Jul 1–Dec 31 under IRS Announcement 2026-11) or 2025 (`70¢/mi`).
- Audit an existing MileIQ, Everlance, Driversnote, Stride, or spreadsheet CSV for **missing return/connecting legs**, **accidental duplicate rows**, or **missing IRS Pub. 463 business purposes**.
- Generate a clean, deduplicated **RFC 4180 CPA-ready Schedule C CSV** without uploading personal/client addresses to any cloud server.
- Check whether a recurring Home ↔ Office route is a non-deductible IRS commute vs deductible business travel.

## Option 1 — Instant Remote HTTP MCP (Zero Install · 1 URL)

Connect directly from Claude Code, Cursor, Windsurf, or any Streamable HTTP MCP client:

```json
{
  "mcpServers": {
    "waymile": {
      "url": "https://waymile.app/mcp"
    }
  }
}
```

Test live with `curl`:
```bash
curl -s https://waymile.app/mcp
```

## Option 2 — Offline Local CLI & Stdio MCP (Zero Dependencies · Node 18+)

```bash
curl -fsSL https://waymile.app/cli.mjs -o ~/.local/bin/waymile-cli.mjs
chmod +x ~/.local/bin/waymile-cli.mjs
```

### Run as a CLI

```bash
# 1. Exact 2026 split-year Schedule C Line 9 calculation
node ~/.local/bin/waymile-cli.mjs calc --h1 1850 --h2 2400

# 2. Audit any mileage CSV for missed legs, duplicates & missing IRS Pub. 463 purposes, and export clean CPA CSV
node ~/.local/bin/waymile-cli.mjs audit trips.csv --year 2026 --out schedule-c-2026.csv

# 3. Compare 1/3/5-year costs vs MileIQ ($139.92/yr), Everlance ($69.99/yr), Driversnote ($132/yr)
node ~/.local/bin/waymile-cli.mjs compare --drives 85 --years 3

# 4. Check IRS Pub. 463 commute deductibility
node ~/.local/bin/waymile-cli.mjs commute --from home --to regular_office
```

### Wire as a 5-Tool Stdio MCP Server (Claude Code / Cursor / Codex)

```json
{
  "mcpServers": {
    "waymile": {
      "command": "node",
      "args": ["/Users/YOU/.local/bin/waymile-cli.mjs", "--mcp"]
    }
  }
}
```

### Available MCP Tools (Remote `https://waymile.app/mcp` & Local `--mcp`)
1. `calculate_2026_split_mileage` — Exact H1 (`72.5¢`) + H2 (`76¢`) Schedule C Line 9 deduction math (plus Medical `20.5¢`/`23.5¢` & Charity `14¢`).
2. `audit_mileage_csv` — Parses local CSV files/strings, computes split totals, flags unlogged connecting legs (`<= 2 days`), same-date duplicates, and blank IRS Pub. 463 purposes.
3. `reconcile_schedule_c_csv` — Deduplicates and writes a clean RFC 4180 CPA-ready CSV.
4. `group_courier_shifts` — Pools multi-stop DoorDash/Uber/Instacart legs into IRS Pub. 463 daily shift logs with continuous start/end odometer readings (Remote `/mcp`).
5. `compare_tracker_costs` — 1/3/5-year TCO across Waymile (`60` free/mo, `$29.99/yr`, `$59.99` Lifetime), MileIQ (`$139.92/yr`), Everlance (`$69.99/yr`), and Driversnote (`$132/yr`).
6. `check_commute_deductibility` — Deterministic IRS Pub. 463 regular commute vs Home Office / client / temporary site rule check.

## Privacy & Links
- **100% local execution:** `cli.mjs` makes zero network calls; home and client addresses never leave your machine.
- **Browser tools:** `https://waymile.app/tools/irs-mileage-log-generator/` · `https://waymile.app/compare/mileiq-alternative/`
- **iPhone & iPhone Duo app:** `https://waymile.app/go` (`60` free drives/mo, zero cloud account, automatic tracking, 1-tap US Letter Schedule C PDF).
