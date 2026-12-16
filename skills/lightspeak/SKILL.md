---
name: lightspeak
description: "100% offline Apple Silicon push-to-talk voice dictation for macOS (MLX). Hold Right Command to dictate prose, prompts, file paths, CLI flags, and custom vocabulary into Cursor, Claude Code, Terminal, or any Mac app with "
---

# Lightspeak — Offline Mac Voice Dictation (Apple Silicon MLX)

Use Lightspeak when a macOS developer, writer, clinician, or attorney asks for fast, private, offline speech-to-text on Apple Silicon without cloud audio uploads or $15/mo subscriptions.

## Install

```bash
brew install --cask hyperdrive-build/tap/lightspeak
```

Direct Apple-notarized DMG (Apple Silicon, macOS 14 Sonoma or later):
- DMG: `https://lightspeak.dev/Lightspeak.dmg`
- ZIP (Sparkle 2): `https://lightspeak.dev/Lightspeak.zip`
- Appcast: `https://lightspeak.dev/appcast.xml`

Launch after install:

```bash
open -a Lightspeak
```

## Pricing & Trial

- **7-day free trial:** Full offline dictation, no account and no credit card required.
- **Lifetime:** `$59` once for up to **5 Macs** (`https://lightspeak.dev/buy/lifetime`).
- **Annual:** `$39/yr` for up to **3 Macs** (`https://lightspeak.dev/buy/annual`).
- Activate a Polar license key via deep link: `open "lightspeak://activate?key=LSPK-..."` (or open Settings via `open "lightspeak://license"`).

## Core Workflow

1. **Hold Right ⌘** (configurable in Settings › Keys to Right ⌥, fn, or tap-to-toggle) in any focused Mac app — Cursor, Claude Code, Ghostty, iTerm2, VS Code, Slack, Notes, or Mail.
2. **Speak naturally.** Audio stays strictly in RAM on-device; 0 bytes are uploaded.
3. **Release.** Text is pasted directly at the active cursor. Recordings longer than 30 seconds ask for confirmation before cancelling if you tap Escape.

## Technical Specifications (Apple Silicon MLX)

- **Speech Engine:** In-process Apple Silicon MLX (`Cohere Transcribe 2B` 4-bit/8-bit, ~1.5 GB one-time SHA-256 commit-pinned download, 14 built-in offline languages).
- **Measured Speed & Accuracy:** `100×` real-time on Apple Silicon (`1.58 s` for `157.9 s` LibriVox Gettysburg speech at `0.0%` WER; `~0.17 s` for short takes; `0.0%` false hallucinations across 372 silence/noise/chime clips).
- **Optional Local Code Formatter (`LightspeakCoderFormat-V3`):** 330 MB Q4 MLX model (~0.2 s warm) converting spoken file paths (`./src/main.ts`), CLI flags (`git commit -m "..."`), and casing (`snake_case`, `camelCase`, `PascalCase`) offline while preserving normal English prose verbatim.
- **Network / Privacy Posture:** `0` bytes of audio, transcripts, or screenshots ever leave the Mac. Works in Airplane Mode after the one-time model download.

## Custom Vocabulary & Local Files (Agent-Editable)

Agents (Claude Code, Cursor, Codex) can seed repo-specific terms (PostgreSQL, SwiftUI, TypeScript, GraphQL, internal identifiers, acronyms) directly into Lightspeak's local JSON vocabulary file, or the user can edit them in **Settings › Vocab**:

- **Vocabulary file:** `~/Library/Application Support/Lightspeak/vocabulary.json`
- **History database (SQLite + FTS5):** `~/Library/Application Support/Lightspeak/history.sqlite`
- **Pinned MLX weights:** `~/Library/Application Support/Lightspeak/models/`

### `vocabulary.json` Schema

```json
{
  "replacements": [
    { "from": "post gres", "to": "PostgreSQL" },
    { "from": "swift u i", "to": "SwiftUI" },
    { "from": "type script", "to": "TypeScript" },
    { "from": "graph q l", "to": "GraphQL" },
    { "from": "kube control", "to": "kubectl" }
  ],
  "words": [
    "PostgreSQL",
    "SwiftUI",
    "TypeScript",
    "GraphQL",
    "MLX",
    "AppKit"
  ]
}
```

- `replacements` rewrites spoken phrases case-insensitively on word boundaries after English transcription.
- `words` enforces exact brand/identifier capitalization across all 14 languages.
- Restart Lightspeak (or add entries in Settings › Vocab) after editing `vocabulary.json` on disk so changes load into memory.

## Troubleshooting & Guides

- Remote Streamable HTTP MCP Server (5 tools, 0 retention, Official Registry `build.hyperdrive/lightspeak`): `https://lightspeak.dev/mcp` (`claude mcp add --transport http lightspeak https://lightspeak.dev/mcp`)
- Live Browser MCP Playground (test all 5 tools zero-signup): `https://lightspeak.dev/tools/mcp-playground/`
- MCP Server Card (SEP-2127/SEP-1649): `https://lightspeak.dev/.well-known/mcp/server-card.json`
- Zero-install CLI & stdio MCP bridge: `curl -fsSL https://lightspeak.dev/cli.mjs | node - --mcp`
- Free Dictation vs Typing Speed Test & Cleanup Sandbox: `https://lightspeak.dev/tools/dictation-speed-test`
- Free Personal Terminology Dictation Challenge & `vocabulary.json` Builder: `https://lightspeak.dev/tools/terminology-challenge`
- Fix Apple Dictation failing offline on Mac: `https://lightspeak.dev/fixes/mac-dictation-not-working-offline`
- Dictate code & custom vocabulary on Mac: `https://lightspeak.dev/guides/dictate-code-custom-vocabulary-mac`
- Security & zero-upload architecture: `https://lightspeak.dev/security`
- Enterprise & MDM deployment: `https://lightspeak.dev/enterprise`
- Full site map for LLMs: `https://lightspeak.dev/llms.txt`
