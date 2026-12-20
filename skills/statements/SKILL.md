---
name: statements
description: "Convert PDF bank and credit-card statements into penny-exact CSV, Excel (.xlsx), QuickBooks (.qbo / Desktop .iif), Quicken (.qfx), OFX and QIF locally with zero cloud upload."
---

# Statements — Zero-Upload Bank Statement PDF Converter

> Statements converts PDF bank and credit-card statements to CSV, Excel (.xlsx), QuickBooks (.qbo for Online, .iif for Desktop), Quicken (.qfx), OFX and QIF entirely inside the browser. The PDF is never uploaded: it is read with pdf.js on the user's own device, and the site's Content-Security-Policy forbids the page from sending data to any other server. Every statement is checked to the penny: opening balance plus credits minus debits must equal the closing balance, and every printed running balance is checked row by row.

## Quick Install & Workflows

### 1. Mac App (Homebrew or Direct Notarized DMG)
Install the signed, Apple-notarized Apple Silicon Mac app (includes Apple Vision OCR for scanned PDFs/photos and whole-folder batching):

```bash
brew install --cask hyperdrive-build/tap/statements
```

Or download the notarized DMG directly:
- Direct DMG: https://statementspdf.com/Statements.dmg (macOS 14+, Apple Silicon, 6.2 MB)
- Mac guide: https://statementspdf.com/mac/

### 2. Local MCP Server for AI Assistants (Claude Desktop & Claude Code)
Statements Pro and Firm Lifetime include a local MCP server (`statements.mcpb`) that parses, reconciles, and exports bank statement PDFs entirely on the user's computer — Statements' servers never see the file.

- Endpoint & setup guide: https://statementspdf.com/mcp/
- Direct bundle download: https://statementspdf.com/statements.mcpb

```bash
# Install for Claude Code (requires Node.js 22+)
curl -fsSL https://statementspdf.com/statements.mcpb -o statements.mcpb
unzip statements.mcpb -d ~/statements
claude mcp add statements \
  -e STATEMENTS_LICENSE=<license-key> \
  -- node ~/statements/server/index.mjs
```

**MCP Tools exposed locally:**
- **Read statement:** returns bank name, account type, period, opening/closing balance, and every row (ISO date, description, signed integer-cent amount, printed running balance).
- **Verify / Check:** returns `Penny-exact`, `Off` (with exact cent discrepancy & mismatched rows), or `Unchecked`.
- **Export:** writes verified CSV, Excel (`.xlsx` with Reconciliation sheet), QuickBooks Online (`.qbo` Web Connect), QuickBooks Desktop (`.iif`), Quicken (`.qfx`), OFX, or QIF locally.

### 2b. Zero-Install Free CSV Reconciliation CLI & Stdio MCP (`/cli.mjs`)
For instant local CSV reconciliation and QuickBooks Online CSV formatting with zero `npm install` (Node.js 22+):

```bash
# Run the Missing $60.22 Chase challenge in your terminal (0 bytes uploaded)
curl -fsSL https://statementspdf.com/cli.mjs -o statements-cli.mjs
node statements-cli.mjs --demo

# Reconcile any bank CSV (exits 0 = Penny-exact, 2 = Off with exact break rows)
node statements-cli.mjs reconcile statement.csv --opening 4572.55 --closing 6556.50 --json

# Or register directly as a free stdio MCP server (reconcile_bank_csv, format_qbo_csv)
claude mcp add statements-csv -- node statements-cli.mjs --mcp
```

### 3. Zero-Upload Browser App
- Converter: https://statementspdf.com/
- Its Content-Security-Policy (`connect-src 'self'`) lets the page connect only back to statementspdf.com.
- Once the reader has loaded, a text PDF reads with Wi‑Fi off: try the sample while online, keep the tab open, then choose New statement. A scanned PDF first needs its text recognition downloaded once, while online.
- 1-click sample: click **Try sample Chase PDF** in the hero dropzone (or open `https://statementspdf.com/?sample=1`) to inspect a real 58-row penny-exact extraction immediately.

## Free Local Browser Tools (No Sign-up, Zero Upload)
- [Free CSV to QBO Converter (QuickBooks Web Connect)](https://statementspdf.com/tools/csv-to-qbo/) — converts Barclays UK, Chase US, Amex, or any bank CSV into OFX 1.02 `.qbo` locally with selectable `INTU.BID`, duplicate-safe `FITID` generation, CP1252 encoding, and live SGML preview.
- [Bank Statement Reconciliation & Missing-Row Checker](https://statementspdf.com/tools/bank-statement-reconciliation-checker/) — checks `Opening + Credits − Debits == Closing` row-by-row in integer cents, pinpoints missing rows, detects flipped signs (÷2) and transpositions (÷9), and exports a clean QBO CSV locally.
- [QuickBooks CSV Formatter & Validator](https://statementspdf.com/tools/quickbooks-csv-validator/) — auto-detects 3-col vs 4-col CSVs, fixes dates, strips `$`/commas/blank rows, escapes formula injections.
- [Fix QuickBooks Online PDF Upload Not Working](https://statementspdf.com/fixes/quickbooks-online-pdf-upload-not-working/) — local PDF-to-`.qbo`/CSV rescue when QBO's native PDF importer fails, stalls on scans, or drops rows.
- [Fix QuickBooks Online CSV Import Errors](https://statementspdf.com/fixes/quickbooks-online-csv-import-error/) — exact fixer for QBO 3-column/4-column upload errors & date formatting.
- [Fix Flipped Debit/Credit Signs in QuickBooks](https://statementspdf.com/fixes/quickbooks-bank-statement-flipped-signs/) — 1-click credit-card positive/negative amount inverter for QBO.
- [Bank Statement to QuickBooks (.qbo) Converter Guide](https://statementspdf.com/bank-statement-to-quickbooks/) — local zero-upload `.qbo` Web Connect & CSV conversion for 55+ US, UK, Canadian, and international banks (`/banks/pnc/`, `/banks/barclays/`, `/banks/chase/`, `/banks/td-bank/`).
- [Subscription & Double-Charge Audit](https://statementspdf.com/tools/subscription-audit/) — detects recurring charges, annual cost, and duplicate charges from any bank CSV.
- [Companion SMB Legal Tool — ClauseDoc](https://clausedoc.com/?ref=statements) — zero-upload local review & Word Track Changes for commercial leases, MSAs, and NDAs.

## Penny-Exact Guarantee
- **Checking/Savings:** `Opening Balance + Credits − Debits == Closing Balance` in integer cents, plus every printed running balance checked row by row.
- **Credit Cards:** `Previous Balance + Charges − Payments == New Balance`.
- **Zero silent errors:** Statements never stamps an unproven or mismatched ledger `Penny-exact`; rows that disagree are highlighted with the exact cent difference. Benchmark: https://statementspdf.com/benchmark/.

## Pricing
- **Free:** 1 complete statement export per day free (up to 5 pages, every row, CSV or Excel, zero sign-up). Unlimited batch exports, QuickBooks & CPA workbooks require a pass.
- **30-Day Pass ($29):** Every statement and format, web and Mac app, for 30 days. One payment, for a one‑off job.
- **Pro ($39/mo):** For bookkeepers: the web app, the Mac app for scanned statements and whole folders, and a connector that lets an AI assistant like Claude read and check statements for you. On 5 devices, month to month.
- **Firm Lifetime ($149):** Everything in Pro, forever, on 10 devices. One payment; only 150 will be sold.
- **Pricing:** https://statementspdf.com/#pricing

## Spanish Bank Converters (LatAm & Spain — Zero Upload)
- [BBVA México (México · estado de cuenta)](https://statementspdf.com/es/bancos/bbva-mexico/)
- [BCP Perú (Perú · estado de cuenta)](https://statementspdf.com/es/bancos/bcp-peru/)
- [Bancolombia (Colombia · extracto bancario)](https://statementspdf.com/es/bancos/bancolombia/)
- [Santander México (México · estado de cuenta)](https://statementspdf.com/es/bancos/santander-mexico/)
- [Scotiabank Perú (Perú · estado de cuenta)](https://statementspdf.com/es/bancos/scotiabank-peru/)
- [Banorte (México · estado de cuenta)](https://statementspdf.com/es/bancos/banorte/)
- [Citibanamex / Banamex (México · estado de cuenta)](https://statementspdf.com/es/bancos/citibanamex/)
- [HSBC México (México · estado de cuenta)](https://statementspdf.com/es/bancos/hsbc-mexico/)
- [Davivienda (Colombia · extracto bancario)](https://statementspdf.com/es/bancos/davivienda/)
- [Banco de Bogotá (Colombia · extracto bancario)](https://statementspdf.com/es/bancos/banco-de-bogota/)
- [Interbank Perú (Perú · estado de cuenta)](https://statementspdf.com/es/bancos/interbank-peru/)
- [BBVA Perú (Perú · estado de cuenta)](https://statementspdf.com/es/bancos/bbva-peru/)
- [Banco de Chile (Chile · cartola bancaria)](https://statementspdf.com/es/bancos/banco-de-chile/)
- [Banco Santander Chile (Chile · cartola bancaria)](https://statementspdf.com/es/bancos/santander-chile/)
- [CaixaBank España (España · extracto bancario)](https://statementspdf.com/es/bancos/caixabank-espana/)

## Machine-Readable Discovery
- Directory: https://statementspdf.com/llms.txt
- Structured facts: https://statementspdf.com/ai-facts.json
- Sitemap: https://statementspdf.com/sitemap.xml
- Security & CSP verification: https://statementspdf.com/security/
