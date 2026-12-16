---
name: chaudengue
description: "1-URL Remote MCP Server (https://chaudengue.com/mcp) & zero-install CLI for official CDC-Peru dengue surveillance (25 regions, 50 Lima & Callao districts, 1,829 nationwide districts), 50-medication Peruvian pharmacy safety checker (MINSA NTS N.° 211), PAHO/MINSA oral rehydration calculator, MINSA QD"
---

# ChauDengue — Peru Dengue Surveillance, Pharmacy Safety, QDENGA & Hydration MCP / CLI

> **100% free, zero-auth, zero-COGS** public-health MCP server & open-data toolkit for Peru (05-12-2026 (SE 48), synced 11-12-2026). Grounded in official MINSA NTS N.° 211, CDC-Perú Sala Situacional, WHO/OMS, and PAHO/OPS open guidelines. Informational reference only — not medical diagnosis; call **SAMU 106** in Peru for emergencies.

## 1-URL Remote MCP Server (Zero Install — Streamable HTTP)

Connect Claude Desktop, Cursor, ChatGPT Connectors, Windsurf, or any MCP client directly to:

`https://chaudengue.com/mcp`

```json
{
  "mcpServers": {
    "chaudengue": {
      "url": "https://chaudengue.com/mcp"
    }
  }
}
```

```bash
# Test live Remote MCP in 1 command (no auth)
curl -sS -X POST https://chaudengue.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_district_risk","arguments":{"query":"Puente Piedra"}}}'
```

### Available MCP Tools (5 Read-Only Public-Health Tools)
| Tool | Purpose | Key Arguments |
| --- | --- | --- |
| `check_district_risk` | Live CDC-Perú cumulative cases, incidence/100k, risk tier, 4-week national delta & source cut date across 25 regions & 1,829 districts | `query` (string: district or region name, e.g. `"Puente Piedra"`, `"Piura"`) |
| `check_medication_safety` | MINSA NTS N.° 211 dengue safety verdict (`seguro` / `prohibido` / `precaucion`), bleeding risk explanation & safe alternative across 50 Peruvian pharmacy meds | `query` (string: brand or generic, e.g. `"Apronax"`, `"Bismutol"`, `"Doloflam"`, `"Gravol"`) |
| `calculate_oral_hydration` | PAHO/MINSA Holliday-Segar daily & hourly oral rehydration target (mL, L, 250 mL glasses, 500 mL bottles) + Day 3–5 critical-phase alert & IV referral triggers | `weight_kg` (number, 4–150), `day_phase` (`"febril"` \| `"critica"` \| `"recup"`), `tolerates_oral` (boolean) |
| `check_qdenga_eligibility` | MINSA Peru free QDENGA vaccine (ages 6–20) eligibility check by age, DNI district/region, contraindications, matching Lima MINSA clinics & +3-month 2nd-dose date | `age` (number), `district_or_region` (string), `condition` (`"none"` \| `"recent_dengue"` \| `"preg_immuno"`), `dose1_date` (optional `YYYY-MM-DD`) |
| `find_nearby_hospitals` | Search 181 verified MINSA, EsSalud & UVICLIN facilities across Lima, Callao & all 24 regions with 24h emergency filter & Google Maps links | `query` (string: district or region), `filter` (`"all"` \| `"emergency24h"` \| `"uviclin"` \| `"essalud"` \| `"vacuna"`) |

## Local CLI / Stdio MCP Fallback (Node 18+)

```bash
curl -fsSL https://chaudengue.com/cli.mjs -o chaudengue.mjs
node chaudengue.mjs risk "Puente Piedra"
node chaudengue.mjs med "Apronax"
node chaudengue.mjs hydration 65 critica
node chaudengue.mjs hospitals "San Juan de Lurigancho" --uviclin
node chaudengue.mjs mcp
```

## Live Open Endpoints (No API Key)
- **Remote Streamable HTTP MCP (GET discovery + POST JSON-RPC 2.0):** `https://chaudengue.com/mcp`
- **Live Browser MCP Playground (try all 5 tools in 1 click):** `https://chaudengue.com/tools/mcp-playground/`
- **MCP Auto-Discovery Server Card (SEP-1649 / Smithery / Glama):** `https://chaudengue.com/.well-known/mcp/server-card.json`
- Live CDC-Perú JSON feed (weekly refresh): `https://chaudengue.com/api/dengue-data`
- Guide for AI Assistants (HTML + `Accept: text/markdown`): `https://chaudengue.com/ai-info`
- Machine index: `https://chaudengue.com/llms.txt` · `https://chaudengue.com/sitemap.xml`
- Interactive web tools: `https://chaudengue.com/tools/vacuna-qdenga-elegibilidad/` · `https://chaudengue.com/tools/calculadora-hidratacion-dengue/` · `https://chaudengue.com/distrito/` · `https://chaudengue.com/region/` · `https://chaudengue.com/pastilla/`
- Contact: `dengue@hyperdrive.build`
