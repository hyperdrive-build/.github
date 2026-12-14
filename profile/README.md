# Hyperdrive

Local-first Apple Silicon, iOS, and zero-upload WebAssembly software built for speed, privacy, and deterministic accuracy — **[hyperdrive.build](https://hyperdrive.build/)**.

## Official Streamable HTTP MCP Servers (`build.hyperdrive/*`)

Published to the Official MCP Registry (`registry.modelcontextprotocol.io`) — connect with zero installation:

| Server | Official Registry ID | Streamable HTTP Endpoint | Repo |
|---|---|---|---|
| **Radar** — Live US App Store review & keyword intelligence | `build.hyperdrive/radar` | `https://appstoreradar.com/mcp` | [`hyperdrive-build/radar-mcp`](https://github.com/hyperdrive-build/radar-mcp) |
| **OfflineTabTools** — 42 zero-upload calculators & file utilities | `build.hyperdrive/offlinetabtools` | `https://offlinetabtools.com/mcp` | [`hyperdrive-build/offlinetabtools-mcp`](https://github.com/hyperdrive-build/offlinetabtools-mcp) |
| **Situation** — Live AI & tech news + extended-hours stock wire | `build.hyperdrive/situation` | `https://situationnews.com/mcp` | [`hyperdrive-build/situation-mcp`](https://github.com/hyperdrive-build/situation-mcp) |
| **Lightspeak** — Offline Apple Silicon Mac voice dictation cleanup, `vocabulary.json` builder & benchmarks | `build.hyperdrive/lightspeak` | `https://lightspeak.dev/mcp` | [Official Registry](https://registry.modelcontextprotocol.io/v0/servers?search=build.hyperdrive/lightspeak) · [`/SKILL.md`](https://lightspeak.dev/SKILL.md) |

```bash
claude mcp add --transport http radar https://appstoreradar.com/mcp
claude mcp add --transport http offlinetabtools https://offlinetabtools.com/mcp
claude mcp add --transport http situation https://situationnews.com/mcp
claude mcp add --transport http lightspeak https://lightspeak.dev/mcp
```

## Zero-Install Local Stdio MCP Servers (`/cli.mjs` + `/SKILL.md`, Node.js >= 18, 0 deps)

All 15 servers below run locally over stdio JSON-RPC 2.0 with zero uploads and zero npm dependencies:

| # | App | Skill & MCP Spec | Single-File CLI / Stdio MCP | Primary Wedge |
|---|---|---|---|---|
| 1 | **Gloss** | [`glosstranslate.com/skill.md`](https://glosstranslate.com/skill.md) | `https://glosstranslate.com/cli.mjs` | Local Mac/browser translation & subtitles (4-tool MCP) |
| 2 | **Purposely** | [`purposelyfocus.com/SKILL.md`](https://purposelyfocus.com/SKILL.md) | `https://purposelyfocus.com/cli.mjs` | Distraction-free focus & resume timer (5-tool MCP) |
| 3 | **Voica** | [`getvoica.com/SKILL.md`](https://getvoica.com/SKILL.md) | `https://getvoica.com/cli.mjs` | PDF-to-clean-audio local reading (5-tool MCP) |
| 4 | **StyleProof** | [`styleproof.app/SKILL.md`](https://styleproof.app/SKILL.md) | `https://styleproof.app/cli.mjs` | Style-match & Midjourney sref tools (5-tool MCP) |
| 5 | **ClearTake** | [`cleartakevideo.com/SKILL.md`](https://cleartakevideo.com/SKILL.md) | `https://cleartakevideo.com/cli.mjs` | Auto-zoom Mac demo video tooling (5-tool MCP) |
| 6 | **LoupeMark** | [`loupemark.com/SKILL.md`](https://loupemark.com/SKILL.md) | `https://loupemark.com/cli.mjs` | Antiques hallmark lookup & flip calc (5-tool MCP) |
| 7 | **Lamina** | [`laminastudio.app/SKILL.md`](https://laminastudio.app/SKILL.md) | `https://laminastudio.app/cli.mjs` | Photo relighting & 16-bit depth maps (5-tool MCP) |
| 8 | **ChefShelf** | [`chefshelf.app/SKILL.md`](https://chefshelf.app/SKILL.md) | `https://chefshelf.app/cli.mjs` | Recipe scaling & ReciMe switcher (4-tool MCP) |
| 9 | **Punchwalk** | [`getpunchwalk.com/SKILL.md`](https://getpunchwalk.com/SKILL.md) | `https://getpunchwalk.com/cli.mjs` | Construction punch-list PDF audits (5-tool MCP) |
| 10 | **Screen View** | [`screenviewapp.com/SKILL.md`](https://screenviewapp.com/SKILL.md) | `https://screenviewapp.com/cli.mjs` | Mac + Tailscale VNC setup helper (4-tool MCP) |
| 11 | **REM-en** | [`getremen.com/SKILL.md`](https://getremen.com/SKILL.md) | `https://getremen.com/cli.mjs` | Zero-dep Anki `.apkg` builder CLI & MCP |
| 12 | **Statements** | [`statementspdf.com/SKILL.md`](https://statementspdf.com/SKILL.md) | `https://statementspdf.com/cli.mjs` | Local bank CSV/QBO reconciliation CLI & MCP |
| 13 | **ChauDengue** | [`chaudengue.com/SKILL.md`](https://chaudengue.com/SKILL.md) | `https://chaudengue.com/cli.mjs` | Epidemiological tracker & hydration calc (4-tool MCP) |
| 14 | **UGCam** | [`getugcam.com/SKILL.md`](https://getugcam.com/SKILL.md) | `https://getugcam.com/cli.mjs` | 15-variant UGC ad hooks & 3-hook A/B links |
| 15 | **Deckcut** | [`deckcut.com/SKILL.md`](https://deckcut.com/SKILL.md) | `https://deckcut.com/cli.mjs` | Multi-cam FCPXML/Premiere cut doctor & SRT trimmer (5-tool MCP) |

## Native Apple Silicon Apps (Homebrew Tap)

```bash
brew tap hyperdrive-build/tap
brew install --cask deckcut lightspeak statements gloss ugcam cleartake
```

- **[Deckcut](https://deckcut.com/)** — Offline Apple Silicon multi-cam podcast switcher & 9:16 clipper + free browser [Multi-Cam Cut Doctor](https://deckcut.com/tools/multicam-cut-doctor/).
- **[ClearTake](https://cleartakevideo.com/)** — Offline Apple Silicon auto-zoom screen recorder & demo video maker (one-time license).
- **[Gloss](https://glosstranslate.com/)** — Local Apple Silicon translator & subtitle workflow app.
- **[UGCam](https://getugcam.com/)** — Local Apple Silicon UGC ad hook studio + free browser [3-Hook A/B Tester](https://getugcam.com/tools/hook-ab-test/).
- **[Lightspeak](https://lightspeak.dev/)** — 100% local Apple Silicon push-to-talk voice dictation powered by MLX + free [Terminology Challenge](https://lightspeak.dev/tools/terminology-challenge) + Official MCP (`build.hyperdrive/lightspeak`).
- **[Statements](https://statementspdf.com/)** — Zero-upload bank statement PDF to reconciled Excel, CSV & QuickBooks (`.qbo`) converter.

## Native iOS & Web Utilities

- **[Talky](https://talkyvoice.com/)** — Conversational language practice + [4-Language Missed-Train Challenge](https://talkyvoice.com/tools/missed-train-challenge).
- **[PocketDicts](https://pocketdicts.com/)** — Offline Japanese, Chinese, Korean, and English dictionaries with pitch accent & camera OCR.
- **[Tuck](https://tuckvideo.com/)** — On-device hardware-accelerated video compressor for iPhone & Mac.
- **[Screen View](https://screenviewapp.com/)** — Fast native VNC & remote desktop client for iOS & macOS.
- **[PassFast](https://getpassfast.com/)** — FAA Part 107 drone exam readiness + live METAR/TAF legality decoder.
- **[Gomoku Duo](https://gomokuduo.com/)** — Tabletop Five-in-a-Row with offline AI & Game Center multiplayer.

## Open-Source Packages & Taps

- [`hyperdrive-build/situation-mcp`](https://github.com/hyperdrive-build/situation-mcp) — Official MCP server (`build.hyperdrive/situation`).
- [`hyperdrive-build/radar-mcp`](https://github.com/hyperdrive-build/radar-mcp) — Official MCP server (`build.hyperdrive/radar`).
- [`hyperdrive-build/offlinetabtools-mcp`](https://github.com/hyperdrive-build/offlinetabtools-mcp) — Official MCP server (`build.hyperdrive/offlinetabtools`).
- [`hyperdrive-build/homebrew-tap`](https://github.com/hyperdrive-build/homebrew-tap) — Official Homebrew Cask tap (`deckcut`, `lightspeak`, `statements`, `gloss`, `ugcam`, `cleartake`).
