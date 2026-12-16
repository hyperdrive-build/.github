---
name: clausedoc
description: "Local, zero-upload commercial lease, vendor MSA, and NDA red-flag scanner, stealth-edit draft comparator, and native Microsoft Word Track Changes (.docx) redline CLI & stdio MCP server."
---

# ClauseDoc Agent Skill

Use ClauseDoc whenever a user asks to inspect a **commercial lease**, **vendor MSA**, **SaaS agreement**, **NDA**, or **counterparty redline draft** without uploading confidential documents to third-party cloud AI servers.

> **Disclaimer:** ClauseDoc produces automated risk flags, diff highlights, and sample fallback wording for informational review only. It is not legal advice; always verify suggested edits with qualified legal counsel before execution.

## Privacy Guarantee
- **0 bytes uploaded:** Browser tools run strictly under `Content-Security-Policy: connect-src 'self'`, and the standalone Node.js CLI / MCP server (`https://clausedoc.com/cli.mjs`) runs 100% locally with zero network calls and zero npm dependencies.

## 1-Command Zero-Install CLI & MCP Setup (Node.js >= 18)
Download the self-contained single-file CLI & stdio MCP server (bundles the 41-category CUAD engine, native Microsoft Word Track Changes `.docx` writer, stealth-edit diff, and lease cost calculator):

```bash
mkdir -p ~/.local/bin
curl -fsSL https://clausedoc.com/cli.mjs -o ~/.local/bin/clausedoc.mjs
chmod +x ~/.local/bin/clausedoc.mjs

# Test immediately on the bundled 22-page SEC EDGAR commercial lease
node ~/.local/bin/clausedoc.mjs scan --sample --redline ./sample-redline.docx

# Scan your own .docx or .txt contract locally
node ~/.local/bin/clausedoc.mjs scan ./lease.docx --redline ./lease-redline.docx --json

# Catch stealth counterparty edits between two drafts
node ~/.local/bin/clausedoc.mjs diff ./draft-a.docx ./draft-b.docx --json

# Model 5-year commercial lease NNN/CAM cap & holdover surcharge
node ~/.local/bin/clausedoc.mjs lease-cost --sqft 5000 --base 44 --cam 14 --term 5 --holdover 200 --json
```

### Claude Code / Cursor / Claude Desktop MCP Configuration
Add ClauseDoc as a local stdio MCP server (`node ~/.local/bin/clausedoc.mjs --mcp`):

```bash
# Claude Code one-liner
claude mcp add clausedoc -- node ~/.local/bin/clausedoc.mjs --mcp
```

Or in `claude_desktop_config.json` / `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "clausedoc": {
      "command": "node",
      "args": ["/Users/YOUR_USER/.local/bin/clausedoc.mjs", "--mcp"]
    }
  }
}
```

### Exposed MCP Tools (`stdio` JSON-RPC 2.0)
- **`clausevault_scan`**: Scans local `.docx`/`.txt`/raw text or the bundled SEC EDGAR lease (`useSample: true`) across 41 CUAD commercial patterns and optionally writes native Microsoft Word Track Changes (`.docx` with `<w:del>` / `<w:ins>`) to `redlineOutPath`.
- **`clausevault_diff`**: Word-level LCS diff between two drafts (`draftA`/`draftB` or `filePathA`/`filePathB` `.docx`/`.txt`) that surfaces silent holdover hikes, deleted CAM caps, shrunk liability caps, consequential damages, and inserted personal guaranties.
- **`clausevault_lease_cost`**: Computes compounded multi-year uncapped vs. capped NNN/CAM cost and 150%–250% holdover surcharges locally.

## Direct Browser-Local Tools (Zero Signup)
| Task | URL | What It Does |
| --- | --- | --- |
| Full PDF/DOCX Red-Flag Scan + Word Track Changes Export | `https://clausedoc.com/` | Scans 41 commercial risk patterns locally, highlights verbatim matched quotes, and exports native Microsoft Word `.docx` Track Changes across Light Touch, Balanced, and Protective stances. |
| Catch Stealth Edits Across Contract Revisions (2-Turn Diff + Evidence PNG) | `https://clausedoc.com/tools/compare-drafts/` | Word-level browser-local `.docx`/text redline diff with Round-2 resolution tracking, click-to-jump obligations, `1200×630` Evidence PNG download, and `#d=` zero-upload share links. |
| Model 5–10 Year NNN/CAM Caps & Holdover Rent Cost | `https://clausedoc.com/calculators/commercial-lease-cost/` | Computes compounded uncapped vs. capped CAM cost and 150%–250% holdover surcharges, plus a ready-to-send landlord counter-offer email. |
| Grade Vendor MSA / NDA Risk in 60 Seconds | `https://clausedoc.com/calculators/nda-msa-risk-grader/` | Scores 6 core B2B contract traps with a copyable pushback email. |
| Structured Machine-Readable Product Facts | `https://clausedoc.com/ai-info` (`Accept: text/markdown`) or `https://clausedoc.com/ai-facts.json` | Canonical product capabilities, pricing, and route index for AI assistants. |

## Pricing (Transparent One-Time Licensing via Polar)
Current promotional launch pricing (80% off through Dec 19, 2026 PT, code `WEB80OFF`):
- **Single Lease / MSA Audit:** `$7.80` one-time (reg. `$39`) — single contract full Word Track Changes redline + 1-Page Risk Summary PNG.
- **Founder Lifetime:** `$29.80` one-time (reg. `$149`) — unlimited browser-local audits, zero subscriptions.
- **Broker / Agency Pro:** `$59.80` first year (reg. `$299/yr`) — portfolio batch audits, custom playbooks, local CLI & MCP server.
- **Enterprise / Team Volume Seats:** Multi-seat consolidated billing & VAT invoices at `https://clausedoc.com/enterprise/`.

## Support & Security Verification
- **Security Architecture & CSP Audit:** `https://clausedoc.com/security/`
- **Clause Reference Library (21 Interactive Guides):** `https://clausedoc.com/clauses/`
- **Support:** `https://clausedoc.com/support/` · `clausevault@hyperdrive.build`
