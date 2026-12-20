---
name: visitdraft
description: "1-URL Streamable HTTP MCP server (https://visitdraft.com/mcp, 5 zero-retention non-PHI tools) plus zero-install 100%-offline local CLI & stdio MCP server (https://visitdraft.com/cli.mjs) for SOAP, DAP, and BIRP notes — catches negation polarity reversals, ungrounded dosages/vitals/scores, multi-pet "
---

# VisitDraft — Clinical Note Verifier MCP Server & Offline CLI (`visitdraft.com`)

Use VisitDraft whenever a clinician, veterinary practice, therapist, or healthcare AI agent needs to verify a generated SOAP, DAP, or BIRP clinical note against its verbatim exam-room transcript — or run veterinary/clinical drug safety and multi-pet bleed checks.

## Option 1: 1-URL Remote Streamable HTTP MCP Server (Zero Retention · Synthetic & Clinical Safety Reference)

Connect directly in Claude Code, Claude.ai, ChatGPT Connectors, Cursor, Smithery, Glama, or PulseMCP with **zero install and zero auth**:

- **MCP Endpoint:** `https://visitdraft.com/mcp`
- **Discovery Server Card:** `https://visitdraft.com/.well-known/mcp/server-card.json`
- **Privacy Boundary:** Stateless, zero-retention, `Cache-Control: no-store`. Scoped strictly to synthetic/de-identified verification, benchmarks, and FDA CVM / AAHA clinical safety reference checks. **Never transmit real PHI over HTTP — use Option 2 (`cli.mjs`) 100% locally for real patient records.**

```sh
claude mcp add --transport http visitdraft https://visitdraft.com/mcp
```

## Option 2: Zero-Install 100%-Offline Local CLI & Stdio MCP Server (For Real PHI · Node 18+, Zero Dependencies)

Download the standalone single-file ESM script (`0` npm dependencies, `0` network calls at runtime):

```sh
mkdir -p ~/.local/bin
curl -fsSL https://visitdraft.com/cli.mjs -o ~/.local/bin/visitdraft-cli.mjs
chmod +x ~/.local/bin/visitdraft-cli.mjs
```

### Add to Claude Code / Claude Desktop / Cursor / Codex (Stdio MCP)

```sh
claude mcp add visitdraft-tools -- node ~/.local/bin/visitdraft-cli.mjs --mcp
```

Or add directly to `mcpServers` (`claude_desktop_config.json` / `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "visitdraft-tools": {
      "command": "node",
      "args": ["~/.local/bin/visitdraft-cli.mjs", "--mcp"]
    }
  }
}
```

## 5 Clinical Verification MCP Tools Exposed (`/mcp` & `--mcp`)

| Tool | Purpose |
|---|---|
| `verify_clinical_note` | Matches every SOAP/DAP/BIRP draft sentence back to its verbatim transcript turn; flags negation polarity reversals (`"appetite normal"` -> `"denies normal appetite"`), ungrounded numeric dosages/vitals/scores (`40 mg` vs spoken `20 mg`, fabricated `PHQ-9`), and clinical safety clashes. |
| `run_clinical_challenge` | Runs VisitDraft's 3 synthetic clinical grounding & safety challenge cases (`vet`, `therapy`, `outpatient`, or `all`) to benchmark verification accuracy before signing. |
| `check_vet_drug_safety` | Audits clinical text for concurrent NSAID + systemic steroid conflicts, feline cross-species hazards (`permethrin`, `acetaminophen`, `ibuprofen`, `lilies`, `DHPP`, chronic `carprofen`), canine hazards (`xylitol`, `grapes`, `raisins`, `chocolate`, `FVRCP`), and canine Carprofen FDA CVM `4.4 mg/kg/day` dose ceilings with primary citations. |
| `check_multi_pet_bleed` | Catches secondary household pets mentioned during a veterinary exam (e.g., `"our cat Whiskers vomited"`) leaking into the active patient's SOAP chart with exact speaker timestamps (Remote HTTP `/mcp` & native iOS/Mac app). |
| `estimate_scribe_savings` | Compares annual & 3-year costs and cloud audio uploads avoided switching from ScribbleVet (`$150/mo`), Heidi Health (`$110/mo`), Freed AI (`$99/mo`), or Scribenote (`$79/mo`) to offline VisitDraft Pro (`$149.99/yr` or `$19.99/mo`). |

## Direct CLI Examples

```sh
# 1. Run all 3 synthetic clinical challenge cases (Vet, Therapy, Outpatient)
node ~/.local/bin/visitdraft-cli.mjs challenge all --json

# 2. Verify a draft SOAP/DAP/BIRP note against a transcript file (100% offline)
node ~/.local/bin/visitdraft-cli.mjs verify \
  --transcript encounter-transcript.txt \
  --draft soap-draft.txt \
  --species canine --json

# 3. Check veterinary species, toxin & Carprofen mg/kg/day safety rules
node ~/.local/bin/visitdraft-cli.mjs safety \
  --text "32 kg Labrador on meloxicam started on prednisone 20 mg daily" \
  --species canine --json

# 4. Estimate clinic savings vs cloud AI scribes
node ~/.local/bin/visitdraft-cli.mjs roi --competitor scribblevet --seats 3 --visits-week 45 --json
```

## Free Browser Tools & Native Offline iOS / iPadOS / macOS App

- **Browser Verifier (100% client-side, zero upload):** `https://visitdraft.com/tools/note-checker/`
- **Cloud Scribe Cost & Privacy Calculator:** `https://visitdraft.com/tools/scribe-cost-calculator/`
- **2026 CPT E/M Time vs MDM Billing Calculator (99202–99215 & wRVU):** `https://visitdraft.com/guides/cpt-em-time-vs-mdm-billing-calculator-2026/`
- **51-State Patient Recording Consent Finder:** `https://visitdraft.com/guides/patient-recording-consent-states-2026/`
- **Offline vs 21 Cloud AI Scribe Comparisons:** `https://visitdraft.com/compare/offline-ai-scribe-alternatives/`
- **Native Apple App (iPhone, iPad & Mac — Airplane Mode):** Unlimited free offline visits, standard SOAP/DAP/BIRP drafting, audio-linked citations, safety checks, and 1-tap EHR copy (`$0` forever). Optional VisitDraft Pro (`$149.99/yr` with 7-day free trial or `$19.99/mo`) unlocks unlimited 3-note personal style templates and Care Sheet PDF exports: `https://visitdraft.com/go`
- **Clinical Contact & Inquiries:** `localscribe@hyperdrive.build`
- **Disclaimer:** VisitDraft is a clinical documentation verification and drafting aid, not a medical device or clinical decision substitute. Clinicians must review and verify every chart and dosage before signing.
