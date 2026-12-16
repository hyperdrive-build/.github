---
name: filed
description: "Stateless IRS Schedule C expense classification, 2026 1099 SE tax savings estimation, and bank/card statement CSV vs receipts reconciliation with learned merchant aliases from Filed (filedscanner.com)."
---

# Filed — Receipt Reconciliation & Schedule C Agent Skill

Use Filed's stateless MCP server (`https://filedscanner.com/mcp`) or zero-dependency offline CLI (`https://filedscanner.com/cli.mjs`) to reconcile bank/card statement CSVs against receipts, flag missing slips and tip discrepancies, transfer learned merchant aliases across months, classify 2026 IRS Schedule C lines, and estimate 1099 tax savings.

## Connect via Remote MCP (Zero Auth, Zero Storage)

**Claude Code:**
```bash
claude mcp add --transport http filed https://filedscanner.com/mcp
```

**Cursor / Windsurf / Generic Streamable HTTP MCP config:**
```json
{
  "mcpServers": {
    "filed": {
      "type": "http",
      "url": "https://filedscanner.com/mcp"
    }
  }
}
```

## Run 100% Offline via Zero-Dependency CLI (Node 18+)

```bash
curl -sSL https://filedscanner.com/cli.mjs -o filed-cli.mjs
node filed-cli.mjs reconcile --demo
node filed-cli.mjs reconcile --statement chase-nov.csv --receipts filed-nov.csv --aliases aliases.json --out missing-nov.csv
node filed-cli.mjs classify "Sweetgreen" 21.13
node filed-cli.mjs estimate --travel 3837.81 --rent 2122.08 --meals 348.91 --bracket 0.22
```

## Available MCP Tools

1. **`reconcile_statement_csv`** — Reconciles Chase/Amex/Mercury/Ramp/QuickBooks statement CSVs against receipts CSVs in exact integer cents. Returns `missing`, `alias_candidates` (with `learned_alias_suggestions`), `amount_checks`, `learned` auto-matches, formula-safe `missing_receipts_csv`, and a ready-to-send `follow_up_email`.
2. **`classify_schedule_c_expense`** — Maps any merchant/descriptor + amount to its 2026 IRS Schedule C line (`Line 8`, `9`, `17`, `18`, `20b`, `22`, `24a`, `24b` 50% meals, `25`, `27b`) and checks IRS Pub. 463 `$75` / lodging documentary rules.
3. **`estimate_1099_tax_savings`** — Computes 2026 US self-employment tax (`15.3%` on `92.35%` net earnings with half-SE deduction) + federal marginal bracket savings with automatic 50% Line 24b meals adjustment.
4. **`get_missing_receipt_challenge`** — Returns the synthetic 2-period (`November 2026` -> `December 2026`) bookkeeper reconciliation benchmark CSVs to verify Period 1 -> Period 2 merchant-alias learning transfer.

## Privacy & iOS Companion

- `/mcp` is strictly stateless: zero authentication, zero database persistence of uploaded CSVs.
- `/cli.mjs` runs 100% locally offline on your machine.
- To turn physical paper receipts into an indexed CPA PDF + matching Schedule C CSV on iPhone (100% on-device Vision/ANE, no account required, 30 free scans/month), use **Filed: Receipt Scanner** at `https://filedscanner.com/`.
