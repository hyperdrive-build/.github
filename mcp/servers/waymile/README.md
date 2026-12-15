# Waymile — 2026 IRS Mileage & Schedule C Audit

Calculate 2026 IRS mileage deductions, audit mileage CSV logs, and reconcile Schedule C expenses.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/waymile`
- **Streamable HTTP Endpoint:** `https://waymile.app/mcp` (zero auth, zero installation)
- **Website:** [`https://waymile.app/`](https://waymile.app/)
- **Agent Skill Manifest:** [`https://waymile.app/SKILL.md`](https://waymile.app/SKILL.md)
- **SEP-1649 Server Card:** [`https://waymile.app/.well-known/mcp/server-card.json`](https://waymile.app/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http waymile https://waymile.app/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "waymile": {
      "url": "https://waymile.app/mcp"
    }
  }
}
```

## Live Tools (6)

- `calculate_2026_split_mileage` — Compute exact IRS Schedule C Line 9 deductions across the July 1, 2026 split rate (72.5c/mi Jan-Jun Notice 2026-10 · 76c/mi Jul-Dec Ann. 202
- `audit_mileage_csv` — Audit any MileIQ, Everlance, Stride, Driversnote, or Waymile CSV for 2026 split-rate totals, missing return/connecting legs, accidental dupl
- `reconcile_schedule_c_csv` — Deduplicate a mileage CSV and return a clean RFC 4180 CPA-ready Schedule C CSV with exact per-row 2026 split rates.
- `group_courier_shifts` — Group multi-stop DoorDash/Uber/Instacart legs into IRS Pub. 463 audit-ready daily courier shift rows with continuous start/end odometer read
- `compare_tracker_costs` — Compare 1/3/5-year costs across Waymile (60 free/mo, $29.99/yr, $59.99 Lifetime), MileIQ ($139.92/yr verified Dec 2026), Everlance ($69.99/y
- `check_commute_deductibility` — Apply IRS Publication 463 rules to distinguish non-deductible regular Home <-> Office commuting from deductible Home Office, client, or mult
