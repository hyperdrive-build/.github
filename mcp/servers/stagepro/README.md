# StagePro — Real Estate ANSI Z765 & AB-723

Generate California AB-723 disclosures, compute ANSI Z765 GLA, and create DXF floorplans via MCP.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/stagepro`
- **Streamable HTTP Endpoint:** `https://stageproapp.com/mcp` (zero auth, zero installation)
- **Website:** [`https://stageproapp.com/`](https://stageproapp.com/)
- **Agent Skill Manifest:** [`https://stageproapp.com/SKILL.md`](https://stageproapp.com/SKILL.md)
- **SEP-1649 Server Card:** [`https://stageproapp.com/.well-known/mcp/server-card.json`](https://stageproapp.com/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http stagepro https://stageproapp.com/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "stagepro": {
      "url": "https://stageproapp.com/mcp"
    }
  }
}
```

## Live Tools (6)

- `ab723_disclosure` — Generate California AB 723 (CA B&P Code § 10140.8) & CRMLS Rule 11.5.2 compliant MLS public remarks, photo caption stamp, and paired filenam
- `ansi_gla_calculate` — Calculate exact ANSI Z765-2021 Above-Grade GLA vs. <5 ft sloped-ceiling, below-grade basement, and exterior patio/garage exclusions.
- `dxf_floorplan_generate` — Generate an 8-layer AutoCAD R12 (.dxf) architectural floor plan offline from room coordinates, with optional MLS Visual-Only mode (dimension
- `staging_roi_estimate` — Estimate monthly & annual savings and optimal StagePro StoreKit 2 pack/plan vs. outsourced virtual staging (BoxBrownie) and floor plan (Cubi
- `ab723_pair_check` — Audit listing image filenames against CRMLS Rule 11.5.2 / CA AB 723 adjacent Staged (01a-...) + Original (01b-...) pairing requirements.
- `multi_angle_style_lock` — Generate a deterministic Multi-Angle Room Style Lock anchor, structural geometry-lock directives (walls, windows, beams, flooring), and pair
