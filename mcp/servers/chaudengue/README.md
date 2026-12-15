# ChauDengue — Peru Dengue Risk & Hydration

Check Peru district dengue risk, medication safety, and oral hydration plans via Streamable HTTP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/chaudengue`
- **Streamable HTTP Endpoint:** `https://chaudengue.com/mcp` (zero auth, zero installation)
- **Website:** [`https://chaudengue.com/`](https://chaudengue.com/)
- **Agent Skill Manifest:** [`https://chaudengue.com/SKILL.md`](https://chaudengue.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://chaudengue.com/.well-known/mcp/server-card.json`](https://chaudengue.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http chaudengue https://chaudengue.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "chaudengue": {
      "url": "https://chaudengue.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `check_district_risk` — Query live official CDC-Perú dengue surveillance data (25 regions, 50 Lima & Callao districts, 1,829 nationwide districts) including cumulat
- `check_medication_safety` — Verify whether a Peruvian pharmacy brand or active ingredient (50 local medications: Apronax, Bismutol, Doloflam, Aflamax, Ibuprofeno, Doloc
- `calculate_oral_hydration` — Compute daily and hourly oral rehydration targets (mL, liters, 250 mL glasses, 500 mL bottles) by weight (4-150 kg) and illness phase (febri
- `check_qdenga_eligibility` — Check eligibility for Peru MINSA free QDENGA dengue vaccine (ages 6-20, 2 doses spaced 3 months apart, DNI jurisdiction, 6-month post-dengue
- `find_nearby_hospitals` — Search 181 verified MINSA, EsSalud, and UVICLIN health facilities across Lima, Callao, and all 24 regions of Peru with 24h emergency filteri
