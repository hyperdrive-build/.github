---
name: loupemark
description: "Identify silver hallmarks, porcelain backstamps, antique maker marks, and resale provenance."
---

# LoupeMark — Silver Hallmark, Porcelain Backstamp & eBay Flip CLI + MCP Server

> Zero-install deterministic hallmark verifier, British assay office decoder, Rookwood Pottery year calculator, and eBay 13.25% flip profit + silver melt calculator for AI agents (Claude Desktop, Cursor, Claude Code, Windsurf) and antique resellers. Zero hallucination, zero API keys, zero network calls.

- **Website:** https://loupemark.com/
- **1-URL Remote Streamable HTTP MCP Endpoint (Zero Install / Zero Auth):** https://loupemark.com/mcp
- **MCP Discovery Server Card:** https://loupemark.com/.well-known/mcp/server-card.json
- **Zero-Install Local CLI / Stdio MCP Script:** https://loupemark.com/cli.mjs
- **AI Facts Endpoint:** https://loupemark.com/ai-info (`Accept: text/markdown`)
- **iPhone App (3,723 offline marks & 2,081 assay date letters):** https://apps.apple.com/app/id6844233985

## Option 1 — 1-URL Remote Streamable HTTP MCP (Recommended — Zero Install)

Point Claude Desktop, Cursor, ChatGPT Connectors, Smithery, Glama, or PulseMCP straight at `https://loupemark.com/mcp` (stateless JSON-RPC 2.0, zero API keys, zero auth):

```json
{
  "mcpServers": {
    "loupemark": {
      "url": "https://loupemark.com/mcp"
    }
  }
}
```

Quick remote probe:

```bash
curl -sS -X POST https://loupemark.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"date_silver_hallmark","arguments":{"office":"Chester","letter":"K"}}}'
```

## Option 2 — Local Zero-Install CLI & Stdio MCP Server

```bash
curl -fsSL https://loupemark.com/cli.mjs -o ~/.local/bin/loupemark-cli.mjs && chmod +x ~/.local/bin/loupemark-cli.mjs

# 1. Verify Sterling 925 vs EPNS / 1847 Rogers Bros / Weighted / Gold-Filled traps
node ~/.local/bin/loupemark-cli.mjs check "1847 ROGERS BROS EPNS"

# 2. Compute true eBay net profit (13.25% FVF + $0.40 order fee + shipping + 925 melt floor)
node ~/.local/bin/loupemark-cli.mjs flip --buy 12 --sell 165 --ship 11 --grams 165 --purity 925 --spot 31

# 3. Decode British & Irish assay town punches (and Gorham disambiguation)
node ~/.local/bin/loupemark-cli.mjs assay anchor

# 4. Decode any of 2,081 verified British, Irish & Swedish silver date letters (1716–2026)
node ~/.local/bin/loupemark-cli.mjs date --office Chester --letter K
node ~/.local/bin/loupemark-cli.mjs date --office London --year 1894

# 5. Date Rookwood Pottery from RP flames (1887–1900) or Roman numerals (1901–1967)
node ~/.local/bin/loupemark-cli.mjs rookwood --roman XXI
```

## Connect as a 6-Tool Stdio MCP Server (Claude Desktop / Cursor / Claude Code)

Add to your MCP config (`claude_desktop_config.json` or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "loupemark": {
      "command": "node",
      "args": ["/Users/YOUR_USER/.local/bin/loupemark-cli.mjs", "--mcp"]
    }
  }
}
```

### Exposed MCP Tools
1. **`check_hallmark`** — Deterministically classifies silver, gold, and porcelain stamp clues (catches `EPNS`, `EPBM`, `1847 Rogers Bros`, `Weighted Sterling`, `14K GF/HGE`, and mixed `925 EPNS` conflicts without inventing values).
2. **`calculate_ebay_flip`** — Computes exact eBay `13.25%` final value fee, `$0.40` per-order fee, promoted listing %, net profit, ROI %, margin %, break-even sell price, and optional silver melt floor (`925`, `958`, `900`, `800`, `weighted` ~12% shell, `epns` 0%).
3. **`lookup_assay_office`** — Decodes London, Birmingham, Sheffield, Edinburgh, Chester, Dublin, Glasgow, Exeter assay punches and disambiguates American Gorham Lion-Anchor-G.
4. **`date_silver_hallmark`** — Deterministically decodes all **2,081 verified British, Irish & Swedish silver date letters (1716–2026)** forward by office + letter or reverse by exact year (with typeface cycle & shield outline).
5. **`date_rookwood_mark`** — Exact Rookwood Pottery year from RP flame count (`1–14`) or Roman numeral (`I–LXVII`).
6. **`lookup_guide`** — Returns structured canonical URLs and Markdown fetch hints for all LoupeMark hallmark/porcelain guides, Date Letter Decoder, and Flip Profit Calculator.

## Canonical Web Tools & Markdown Reference Guides
- Silver Hallmark Checker: https://loupemark.com/
- British, Irish & Swedish Silver Date Letter Decoder (2,081 Marks): https://loupemark.com/silver-date-letters/
- eBay Antique & Silver Flip Profit Calculator: https://loupemark.com/ebay-flip-profit-calculator/
- EPNS vs Sterling 925: https://loupemark.com/epns-vs-sterling/
- 1847 Rogers Bros Marks: https://loupemark.com/1847-rogers-bros/
- British Silver Hallmarks: https://loupemark.com/british-silver-hallmarks/
- Wm Rogers & Community Plate: https://loupemark.com/wm-rogers-silver-marks/
- 925 Silver Mark & Weighted Sterling: https://loupemark.com/925-silver-mark/
- Rookwood Pottery Marks (1880–1967): https://loupemark.com/rookwood-pottery-marks/
- Wedgwood Date Marks (1860–1929): https://loupemark.com/wedgwood-date-marks/
- Meissen Crossed Swords: https://loupemark.com/meissen-crossed-swords/
- Limoges Porcelain Dual Stamps: https://loupemark.com/limoges-porcelain-marks/
