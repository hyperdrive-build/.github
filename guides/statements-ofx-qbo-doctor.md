# ofx-qbo-doctor

Zero-dependency Node.js CLI & library to **audit and repair broken OFX/QBO/QFX bank files** (QuickBooks `OL-221`, `OL-222`, `Error 102`, duplicate `<FITID>`, malformed dates, inverted credit-card signs) and **convert bank CSVs to QuickBooks Web Connect (`.qbo`)** 100% locally.

0 bytes uploaded, zero external dependencies, MIT licensed, Node.js `>= 18`.

## Why

QuickBooks Online and QuickBooks Desktop routinely reject bank exports with cryptic errors caused by five preventable file defects:
1. **Missing `<INTU.BID>` (`OL-221` / `OL-222`):** Generic OFX exports omit Intuit's financial institution ID.
2. **Unescaped `&` in `<NAME>` / `<MEMO>` (`Error 102`):** Merchants like `AT&T` or `Barnes & Noble` break QuickBooks's strict parser unless escaped as `&amp;`.
3. **Duplicate `<FITID>` collisions:** QuickBooks silently drops valid transactions that reuse an existing `<FITID>`.
4. **Non-OFX dates (`YYYY-MM-DD` / `MM/DD/YYYY`):** OFX requires compact `YYYYMMDD` timestamps.
5. **Inverted credit card signs or missing `<LEDGERBAL>`:** Causes charges to import as payments.

## Quick Start

```bash
# Audit and repair the built-in broken QBO sample
node bin/ofx-qbo-doctor.mjs --sample --out fixed.qbo

# Audit a real bank .qbo / .ofx file (exits non-zero if QuickBooks errors are found)
node bin/ofx-qbo-doctor.mjs audit statement.qbo

# Repair a broken bank export into a clean QuickBooks Web Connect .qbo
node bin/ofx-qbo-doctor.mjs repair statement.ofx --intu-bid 3000 --out statement-clean.qbo

# Convert a bank CSV (Date, Description, Amount or Debit/Credit) directly into .qbo
node bin/ofx-qbo-doctor.mjs csv2qbo chase-december.csv --acct-type CREDITCARD --invert-signs --out chase.qbo
```

## Starting from a Bank Statement PDF?

`ofx-qbo-doctor` repairs OFX/QBO files and converts clean CSVs (including Bank of America & Amex multi-line summary prefaces). If your client sent a scanned or multi-page bank statement **PDF**, extract transactions locally with penny-to-penny balance reconciliation and zero cloud upload using **[Statements](https://statementspdf.com/)**:

- **Free browser-local CSV-to-QBO tool:** [statementspdf.com/tools/csv-to-qbo](https://statementspdf.com/tools/csv-to-qbo/)
- **Offline Mac & Web Bank Statement PDF -> Excel / CSV / QBO (7-Day Free Early Access through Dec 27, 2026 · 23:59 PST):** `brew install --cask hyperdrive-build/tap/statements` · [statementspdf.com](https://statementspdf.com/)

## 2026 Honest Buyer Comparison: Pick Them If / Pick Us If

| Tool | Pricing (2026) | Privacy & Architecture | Pick Them If... | Pick Statements / ofx-qbo-doctor If... |
|---|---|---|---|---|
| **Statements + ofx-qbo-doctor** (`statementspdf.com`) | CLI: **Free MIT** · Statements: Free 10-row preview, **$29 once** (30-Day Pass), **$39/mo** Pro, **$149** Firm | **100% local on-device** Mac DMG + browser WASM, **0 bytes uploaded** | — | You handle sensitive client bank/tax PDFs under strict CPA confidentiality, need penny-to-penny balance verification, and want local `.qbo`/`.xlsx`/`.csv` without uploading statements to third-party servers. |
| **DocuClipper** | `$39–$159/mo` (page limits) | Cloud SaaS | You want a hosted cloud dashboard with team logins and already process invoices, receipts, and brokerage statements in the cloud. | You want zero cloud upload, instant local processing on Mac/browser, or a `$29` one-time 30-day tax-season pass. |
| **BankStatementConverter** | `$30–$90/mo` (page credits) | Cloud SaaS | You occasionally convert non-confidential personal PDFs in a cloud web UI and prefer page-credit billing. | You want strict local-only client privacy, automatic QuickBooks `OL-221`/`Error 102`/`FITID` repair, and Homebrew/CLI automation. |
| **MoneyThumb (`pdf2qbo`)** | `$99–$399/yr` | Local desktop | Your firm is locked into legacy Windows desktop workflows and already has an active MoneyThumb license. | You are on Apple Silicon Mac or modern browser and want fast local reconciliation plus an MIT CLI (`ofx-qbo-doctor`) for broken `.qbo`/`.csv` files. |
| **QuickBooks Bank Feeds** | Included in QBO | Cloud bank sync | Your bank stays connected cleanly and you only need recent 90-day live feeds (not historical PDF cleanups). | You are doing historical year-end / tax cleanup from PDFs or fixing broken bank `.qbo` exports rejected with `OL-221`/`Error 102`. |

## License

MIT © 2026 [Hyperdrive](https://hyperdrive.build/)
