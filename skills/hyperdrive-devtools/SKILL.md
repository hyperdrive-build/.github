---
name: hyperdrive-devtools
description: "One-install umbrella skill for the Hyperdrive local-first DevTools & MCP stack: App Store intelligence (Radar), zero-upload utilities (OfflineTabTools), TikTok/Reels carousels (UGCam Slides), contract/PDF/video/Mac CLI & MCP tools, plus the expanding pre-ship suite."
---

# Hyperdrive DevTools Suite — Umbrella Agent Skill

Install once to give Claude Code, Codex, Cursor, OpenCode, or any MCP-compatible agent direct access to the live Hyperdrive local-first DevTools & Streamable HTTP MCP stack (zero cloud telemetry, zero account setup for free endpoints, optional universal `HYPR-*` suite key for Pro unlocks).

```bash
npx skills add hyperdrive-build/.github --skill hyperdrive-devtools
```

## Live Zero-Auth Streamable HTTP MCP Servers

Connect any server below in one command — every endpoint speaks Streamable HTTP MCP (`POST /mcp`) and exposes a `/SKILL.md` manifest plus `/.well-known/mcp/server-card.json`:

| Tool | Best For | Streamable HTTP Endpoint | Official MCP Registry ID |
|---|---|---|---|
| **UGCam Slides** | 1080×1920 TikTok Photo Mode & Reels photo carousels, silent hook scoring, 9:16 safe-zone validation | `https://getugcam.com/mcp` | `io.github.hyperdrive-build/ugcam-slides` |
| **Radar** | Live US App Store review meltdowns, thin-SERP keyword scoring, competitor pricing dossiers | `https://appstoreradar.com/mcp` | `build.hyperdrive/radar` |
| **OfflineTabTools** | 42 zero-upload browser/MCP calculators & file utilities (PDF, CSV, EXIF, AES-256, Schedule C) | `https://offlinetabtools.com/mcp` | `build.hyperdrive/offlinetabtools` |
| **ClearTake** | Auto-zoom demo timelines, SRT captions, visual step guides & Screen Studio alternative | `https://cleartakevideo.com/mcp` | `io.github.hyperdrive-build/cleartake` |
| **Lightspeak** | Local Apple Silicon MLX dictation cleanup & `vocabulary.json` builder | `https://lightspeak.dev/mcp` | `build.hyperdrive/lightspeak` |
| **Miter** | Blueprint scale parsing, takeoff quantities & bid revision checks | `https://miter.build/mcp` | `io.github.hyperdrive-build/miter` |
| **StagePro** | CA AB-723 disclosures, ANSI Z765 GLA & DXF floorplan workflows | `https://stageproapp.com/mcp` | `io.github.hyperdrive-build/stagepro` |
| **Situation** | Zero-politics AI & tech breaking news + extended-hours stock wire | `https://situationnews.com/mcp` | `build.hyperdrive/situation` |
| **ClauseDoc** | Zero-upload contract redline comparison & clause review (`/SKILL.md`, `clausedoc.com`) | `https://clausedoc.com/SKILL.md` | — |
| **Deckcut** | Multi-cam FCPXML/Premiere cut doctor & SRT trimmer (`/cli.mjs`, `deckcut.com`) | `https://deckcut.com/SKILL.md` | — |
| **Roomier** | Decode macOS System Data, Xcode DerivedData & Docker/Homebrew cache bloat | `https://useroomier.com/SKILL.md` | — |
| **Statements** | Local PDF bank statement to reconciled Excel/CSV/QBO converter | `https://statementspdf.com/SKILL.md` | — |

## Free Zero-Login Browser Tools

- **App Store Keyword Popularity & 100-Char Packer:** `https://appstoreradar.com/tools/keyword-packer/` — Search 8,171 official US Apple Search Ads terms & pack Apple's 100-byte keyword field locally.
- **Offline PDF Compression & Signing:** `https://offlinetabtools.com/tools/compress-pdf-under-2mb-offline` · `https://offlinetabtools.com/tools/sign-pdf-offline` — Zero-upload in-browser PDF tools.

## Quick Connect (Claude Code)

```bash
claude mcp add --transport http ugcam-slides https://getugcam.com/mcp
claude mcp add --transport http radar https://appstoreradar.com/mcp
claude mcp add --transport http offlinetabtools https://offlinetabtools.com/mcp
claude mcp add --transport http cleartake https://cleartakevideo.com/mcp
claude mcp add --transport http lightspeak https://lightspeak.dev/mcp
```

## Local Zero-Install CLI & Homebrew Tap

```bash
# Run UGCam Slides local stdio MCP & carousel generator:
npx -y ugcam-slides mcp

# Install native Apple Silicon macOS apps via Homebrew:
brew tap hyperdrive-build/tap
brew install --cask deckcut lightspeak statements gloss ugcam cleartake
```

## Self-Improving Agent Feedback

Every upgraded Hyperdrive MCP server accepts an optional `intent` string on tool calls and exposes a `send_feedback` tool so agents can report schema friction or missing capabilities directly to the maintainers.
