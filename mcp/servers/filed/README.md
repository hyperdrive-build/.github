# Filed — Receipt CSV & Schedule C Tax Audit

Reconcile statement CSVs, classify IRS Schedule C expenses, and estimate 1099 tax deductions.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/filed`
- **Streamable HTTP Endpoint:** `https://filedscanner.com/mcp` (zero auth, zero installation)
- **Website:** [`https://filedscanner.com/`](https://filedscanner.com/)
- **Agent Skill Manifest:** [`https://filedscanner.com/SKILL.md`](https://filedscanner.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://filedscanner.com/.well-known/mcp/server-card.json`](https://filedscanner.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http filed https://filedscanner.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "filed": {
      "url": "https://filedscanner.com/mcp"
    }
  }
}
```

## Live Tools (4)

- `reconcile_statement_csv` — Reconcile a bank/card statement CSV (Chase, Amex, Mercury, Ramp, QuickBooks) against a receipts CSV in integer cents. Flags missing receipts
- `classify_schedule_c_expense` — Classify a business vendor or expense description into its 2026 IRS Schedule C line (8, 9, 17, 18, 20b, 22, 24a, 24b 50% meals, 25, 27b) and
- `estimate_1099_tax_savings` — Estimate 2026 US self-employment tax (15.3% on 92.35% net earnings with half-SE deduction) and federal income tax savings across IRS Schedul
- `get_missing_receipt_challenge` — Fetch the synthetic 2-period (November 2026 -> December 2026) bookkeeper reconciliation benchmark CSVs to test missing-receipt detection and
