# CourtLog — US Family Court Exhibit Toolkit

Check state family-court exhibit rules, generate numbered exhibit indexes, and summarize logs.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/courtlog`
- **Streamable HTTP Endpoint:** `https://courtlogexhibits.com/mcp` (zero auth, zero installation)
- **Website:** [`https://courtlogexhibits.com/`](https://courtlogexhibits.com/)
- **Agent Skill Manifest:** [`https://courtlogexhibits.com/SKILL.md`](https://courtlogexhibits.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://courtlogexhibits.com/.well-known/mcp/server-card.json`](https://courtlogexhibits.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http courtlog https://courtlogexhibits.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "courtlog": {
      "url": "https://courtlogexhibits.com/mcp"
    }
  }
}
```

## Live Tools (5)

- `get_state_exhibit_rules` — Look up official US family-court exhibit labeling conventions, authentication statutes, and privacy redaction rules (ca, tx, fl, ny, il, ga,
- `generate_exhibit_index` — Generate a sequential court exhibit numbering table and continuous Bates page ranges (CL-0001) in state family-court style (ca, tx, fl, ny,
- `summarize_custody_log` — Sort custody & co-parenting incident entries chronologically, group counts by category, and total unreimbursed expenses.
- `draft_rule901_declaration_template` — Draft a state-aware Rule 901 authenticating declaration template (ca, federal, tx, fl, ny, general) with statutory perjury clause and SHA-25
- `compare_court_text_tools` — Compare verified 2026 pricing, privacy/upload architecture, co-parent requirements, and SHA-256 sealing across CourtLog, OurFamilyWizard, Ta
