# Hyperdrive

Local-first Apple Silicon, iOS, and zero-upload WebAssembly software built for speed, privacy, and deterministic accuracy — **[hyperdrive.build](https://hyperdrive.build/)**.

## Zero-Upload Web & MCP Utilities

- **[OfflineTabTools](https://offlinetabtools.com/)** — 42 free browser tools to merge/redact PDFs, clean bank CSVs, scrub EXIF, cut WAV audio, and encrypt files locally in-tab (`0` bytes uploaded). Remote MCP server: [`offlinetabtools.com/mcp`](https://offlinetabtools.com/mcp) ([`hyperdrive-build/offlinetabtools-mcp`](https://github.com/hyperdrive-build/offlinetabtools-mcp)).
- **[Statements](https://statementspdf.com/)** — Zero-upload bank statement PDF to reconciled Excel, CSV & QuickBooks (`.qbo`) converter (`Opening + Credits − Debits = Closing` verified locally). macOS app via Homebrew (`brew install --cask hyperdrive-build/tap/statements`).
- **[Radar](https://appstoreradar.com/)** — Daily US App Store review & keyword competition intelligence index across 3,400+ apps. Remote & stdio MCP server: [`appstoreradar.com/mcp`](https://appstoreradar.com/mcp) ([`hyperdrive-build/radar-mcp`](https://github.com/hyperdrive-build/radar-mcp)).
- **[PassFast](https://getpassfast.com/)** — FAA Part 107 commercial drone license readiness diagnostic, interactive VFR sectional & [live METAR/TAF legality decoder](https://getpassfast.com/tools/metar-decoder/).

## Native Apple Silicon & iOS Apps

- **[Lightspeak](https://lightspeak.dev/)** — 100% local Apple Silicon push-to-talk voice dictation powered by MLX (`brew install --cask hyperdrive-build/tap/lightspeak`).
- **[PocketDicts](https://pocketdicts.com/)** — Offline Japanese ([Jisho](https://apps.apple.com/us/app/id6836851258)), Chinese ([App Store](https://apps.apple.com/us/app/id6836852853)), Korean ([App Store](https://apps.apple.com/us/app/id6836852162)), and English ([App Store](https://apps.apple.com/us/app/id6836853997)) dictionaries with pitch accent, stroke order, and offline camera OCR.
- **[Tuck](https://tuckvideo.com/)** — On-device hardware-accelerated video compressor for iPhone & Mac ([App Store](https://apps.apple.com/us/app/id6841309891)).
- **[Screen View](https://screenviewapp.com/)** — Fast native VNC & remote desktop client for iOS & macOS ([App Store](https://apps.apple.com/us/app/id6840185544)).
- **[Gomoku Duo](https://gomokuduo.com/)** — Tabletop Five-in-a-Row with offline AI & Game Center multiplayer ([App Store](https://apps.apple.com/us/app/id6832158954)).

## Open-Source Packages & Taps

- [`hyperdrive-build/radar-mcp`](https://github.com/hyperdrive-build/radar-mcp) — Official MCP server (`build.hyperdrive/radar`) for US App Store review & keyword intelligence.
- [`hyperdrive-build/offlinetabtools-mcp`](https://github.com/hyperdrive-build/offlinetabtools-mcp) — Official MCP server (`build.hyperdrive/offlinetabtools`) for local zero-upload calculators & document utilities.
- [`hyperdrive-build/homebrew-tap`](https://github.com/hyperdrive-build/homebrew-tap) — Official Homebrew Cask tap for Hyperdrive macOS apps.
