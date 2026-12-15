# Vekla — iOS Silent Alarm & Sleep Cycle Planner

Diagnose silent iOS alarms, compute optimal sleep cycles, and build rotating shift wake plans.

- **Official MCP Registry ID:** `io.github.hyperdrive-build/vekla`
- **Streamable HTTP Endpoint:** `https://vekla.app/mcp` (zero auth, zero installation)
- **Website:** [`https://vekla.app/`](https://vekla.app/)
- **Agent Skill Manifest:** [`https://vekla.app/SKILL.md`](https://vekla.app/SKILL.md)
- **SEP-1649 Server Card:** [`https://vekla.app/.well-known/mcp/server-card.json`](https://vekla.app/.well-known/mcp/server-card.json)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http vekla https://vekla.app/mcp
```

### Cursor / Windsurf / Generic MCP Client
```json
{
  "mcpServers": {
    "vekla": {
      "url": "https://vekla.app/mcp"
    }
  }
}
```

## Live Tools (5)

- `vekla_diagnose_silent_alarm` — Diagnose why an iPhone alarm did not go off or went quiet on iOS 26/27 and return exact Settings paths plus a shareable diagnostic URL.
- `vekla_sleep_cycles` — Calculate 4-, 5-, and 6-cycle (90-minute) bedtimes or wake times for day, swing, or night shifts plus 8-hour caffeine cutoff.
- `vekla_shift_wake_plan` — Build a shift-worker / rotating-schedule wake protocol with 5-cycle bedtime, pre-bed alarm check time, mission selection, deterministic fall
- `vekla_generate_wake_ics` — Generate an RFC 5545 .ics calendar reminder for a target wake time or a pre-bed alarm check.
- `vekla_compare_alarm_apps` — Compare Vekla, Alarmy, SuperAlarm, and Apple Clock on iOS 26/27 AlarmKit reliability, wake-up ads/popups, free tier, lifetime pricing, and e
