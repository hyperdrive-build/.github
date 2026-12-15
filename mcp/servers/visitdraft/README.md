# VisitDraft — Clinical Note & Vet Safety Check

Verify clinical documentation completeness, run clinical QA challenges, and check vet drug safety.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/visitdraft`
- **Streamable HTTP Endpoint:** `https://visitdraft.com/mcp` (zero auth, zero installation)
- **Website:** [`https://visitdraft.com/`](https://visitdraft.com/)
- **Agent Skill Manifest:** [`https://visitdraft.com/SKILL.md`](https://visitdraft.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://visitdraft.com/.well-known/mcp/server-card.json`](https://visitdraft.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http visitdraft https://visitdraft.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "visitdraft": {
      "url": "https://visitdraft.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `verify_clinical_note` — Audit a synthetic or de-identified SOAP, DAP, or BIRP draft against its verbatim transcript (zero retention). Flags negation polarity revers
- `run_clinical_challenge` — Run VisitDraft's 3 synthetic clinical grounding & safety benchmark cases (Veterinary Rocco NSAID+steroid, Therapy Maya R. polarity+PHQ-9, Ou
- `check_vet_drug_safety` — Check clinical text for concurrent NSAID + systemic steroid conflicts, feline/canine cross-species toxins/vaccines, and canine Carprofen 4.4
- `check_multi_pet_bleed` — Detect secondary household pets mentioned during a veterinary exam (e.g., 'our cat Whiskers vomited') leaking into the active patient's SOAP
- `estimate_scribe_savings` — Compare annual & 3-year clinic costs and cloud audio uploads avoided switching from ScribbleVet ($150/mo), Heidi Health ($110/mo), Freed AI
