---
name: punchwalk
description: "1-URL Remote Streamable HTTP MCP server (https://getpunchwalk.com/mcp) and zero-install local CLI/stdio MCP (cli.mjs) for construction punch lists: parse walkthrough notes into auto-assigned trades, split subcontractor packets, audit Needs Proof vs Verified closeout, compute 10/20 MB MIME email limi"
---

# Punchwalk Remote MCP Server & Zero-Install CLI

Connect **Claude Desktop, Claude Code, ChatGPT MCP, Cursor, Windsurf, or Codex** in one line with **zero API key, zero login, and zero data retention** — or run locally via `cli.mjs`.

- **1-URL Remote Streamable HTTP MCP:** `https://getpunchwalk.com/mcp`
- **MCP Server Card:** `https://getpunchwalk.com/.well-known/mcp/server-card.json`
- **Local Zero-Install CLI & Stdio MCP:** `https://getpunchwalk.com/cli.mjs` (pure ESM, Node.js 18+, zero dependencies)
- **Live Browser Tools:** [Free Punch List PDF Generator](https://getpunchwalk.com/tools/punch-list-pdf-generator/) · [TradePing Zero-Login Client Sign-Off](https://getpunchwalk.com/signoff/) · [PDF Email-Size Checker](https://getpunchwalk.com/guides/punch-list-pdf-too-big-for-email/#check)
- **Walk Jobsites Offline on iPhone & iPad:** [Punchwalk on the App Store](https://getpunchwalk.com/go?src=cli_mcp)

---

## 1. Connect in 1 URL (Remote Streamable HTTP MCP — Recommended)

Zero downloads, zero auth, zero retention. Add to Claude Code (`claude mcp add --transport http punchwalk https://getpunchwalk.com/mcp`), Cursor, Windsurf, or any Streamable HTTP MCP client:

```json
{
  "mcpServers": {
    "punchwalk": {
      "url": "https://getpunchwalk.com/mcp"
    }
  }
}
```

### Exposed Remote MCP Tools (`https://getpunchwalk.com/mcp`)

| Tool | Purpose |
|---|---|
| `punchwalk_parse_notes` | Parses messy spoken/written jobsite walkthrough notes into immutable-numbered items with automatic trade routing, room extraction, and P1/P2/P3 priority. |
| `punchwalk_split_trades` | Splits a master walk into one subcontractor packet per trade while preserving original immutable walk numbers (`01`, `03`, `08`). |
| `punchwalk_audit_closeout` | Audits closeout proof readiness (`Open` vs `Needs Proof` vs `Verified`) and returns handover readiness percentage. |
| `punchwalk_email_budget` | Computes exact RFC 2045 MIME base64 email size (`floor(bytes * 137 / 100) + 2048`), optimal photo pixels, and auto-split parts for 10 MB / 20 MB caps. |
| `punchwalk_create_signoff_link` | Generates a live, zero-login **TradePing Client Sign-Off URL** (`https://getpunchwalk.com/signoff/#v1z...`) encoded strictly in the URL `#fragment` so owners/subs can confirm items, draw a signature, and download a SHA-256 stamped Completion Certificate PDF with zero server upload. |

---

## 2. Quick Start (Local Zero-Install CLI & Stdio MCP)

Download once:

```bash
curl -fsSL https://getpunchwalk.com/cli.mjs -o ~/.local/bin/punchwalk.mjs
chmod +x ~/.local/bin/punchwalk.mjs
```

### Parse raw dictated walkthrough notes → numbered JSON

```bash
cat << 'EOF' | node ~/.local/bin/punchwalk.mjs parse - --walk "Riverside Flat 4B" --company "Northline Builders" -o walk.json
Kitchen: outlet loose in wall box, refix plate, urgent
Master bath: three floor tiles missing, set and grout
Under sink: shutoff valve corroded, slow leak
Hallway: paint torn above baseboard, fill and repaint
EOF
```

### Split by trade (preserving original walk item numbers)

```bash
node ~/.local/bin/punchwalk.mjs split walk.json --out-dir ./trade-packets
```

### Audit closeout proof photos (`--strict` exits non-zero on unverified items)

```bash
node ~/.local/bin/punchwalk.mjs audit walk.json --strict
```

### Check MIME base64 email attachment budget (`+37% + 2,048 B`)

```bash
node ~/.local/bin/punchwalk.mjs budget ./report.pdf --limit 10
```

### Export valid multi-page US Letter PDF or RFC 4180 CSV locally

```bash
node ~/.local/bin/punchwalk.mjs pdf walk.json --trade Electrician -o electrician.pdf
node ~/.local/bin/punchwalk.mjs csv walk.json -o punch-list.csv
```

---

## 2. Connect as a Local Stdio MCP Server (Claude Code / Cursor / Codex)

Add this entry to `~/.claude.json`, `.cursor/mcp.json`, or Claude Desktop `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "punchwalk": {
      "command": "node",
      "args": ["/Users/YOUR_USER/.local/bin/punchwalk.mjs", "mcp"]
    }
  }
}
```

### Exposed MCP Tools

| Tool | Purpose |
|---|---|
| `punchwalk_parse_notes` | Parses raw dictated/typed site walkthrough notes into numbered items with auto-detected trade, location, and priority. |
| `punchwalk_split_trades` | Splits a master walk into one packet per trade while preserving original immutable walk numbers (`01`, `03`, `08`). |
| `punchwalk_audit_closeout` | Flags items marked `done` that still lack a follow-up proof photo (`needs_proof`) alongside `open` and `verified` counts per trade. |
| `punchwalk_email_budget` | Computes exact base64 + CRLF wire size (`floor(bytes * 137 / 100) + 2048`) against 10 MB Exchange, 20 MB Outlook, and 25 MB Gmail caps. |
| `punchwalk_export_pdf` | Generates a local multi-page US Letter `%PDF-1.4` (or RFC 4180 CSV) with `OPEN` / `NEEDS PROOF` / `VERIFIED` badges and zero uploads. |

---

## 3. Free Browser Tools & Offline iPhone/iPad App

- **Free Punch-List PDF Generator (zero upload):** `https://getpunchwalk.com/tools/punch-list-pdf-generator/`
- **Free Punch-List Photo Compression & Email Size Calculator (10/20/25 MB caps):** `https://getpunchwalk.com/tools/punch-list-photo-size-calculator/`
- **Field Guides & Comparisons (Procore, Autodesk Build, Bluebeam, Raken, Buildertrend, Fieldwire):** `https://getpunchwalk.com/guides/`
- Use **Punchwalk for iPhone & iPad** for one-thumb jobsite walks, hold-to-talk dictation, bold red photo markup, and automatic 200-photo → 10 MB email compression with no signal: `https://getpunchwalk.com/go?src=cli_mcp`.
