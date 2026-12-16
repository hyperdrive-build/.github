---
name: roomier
description: "Decode macOS System Data, HuggingFace/Ollama/LM Studio AI caches, Xcode DerivedData, iOS Simulators, and duplicate photos locally via the native `roomier` APFS CLI with exact Trash-first dry-run previews."
---

# Roomier — Native macOS Storage Decoder & Trash-First Cleaner Skill

Use this skill whenever a macOS user asks why their Mac SSD is full, why **System Data** is huge, which HuggingFace / Ollama / LM Studio / Xcode / Docker / Homebrew caches are safe to clean, or wants to find local duplicate photos without uploading anything to the cloud.

## 1. Install (One-Line Verified SHA-256 Installer)

Check if `roomier` is already available (`command -v roomier || test -x ~/.local/bin/roomier`). If not, install the Apple-notarized app (`GVGTU9VW3J`) and bundled CLI:

```sh
curl -fsSL https://useroomier.com/install.sh | sh
```

The installer verifies the DMG's exact `SHA-256` before mounting, installs `/Applications/Roomier.app` (5.75 MB native Apple Silicon), and symlinks `~/.local/bin/roomier`.

Alternative browser-only tool (no install required): https://useroomier.com/tools/system-data-decoder/

## 2. Read-Only & Dry-Run Commands (Safe to Run Automatically)

Every command runs 100% locally on Apple Silicon with `--json` support for structured agent reasoning:

```sh
# 1. Decode System Data, local AI models, Xcode, Simulators, Docker, Homebrew & app leftovers
roomier system-data --json

# 2. Sub-second native APFS catalog scan (up to 19.7x faster cold than `du`)
roomier scan ~ --json

# 3. Find local perceptual duplicate photos & bursts (Apple Vision + Keep-Sharpest)
roomier duplicates ~/Pictures --json

# 4. Preview exact Trash-reversible cleanup plan (deletes NOTHING)
roomier clean --dry-run --json

# 5. Reproduce head-to-head APFS scan benchmark vs macOS `du`
roomier bench ~
```

## 3. Ironclad Safety Contract (Mandatory for Agents)

1. **Always inspect before cleaning:** Run `roomier system-data --json` and `roomier clean --dry-run --json` first and present the itemized paths, safety verdicts, and exact reclaimable GB to the user.
2. **Never execute cleanup without explicit user confirmation:** Only run `roomier clean --execute` after the user explicitly confirms the dry-run list.
3. **Trash-first reversibility:** `roomier clean --execute` moves validated safe caches to the macOS Finder Trash (`FileManager.trashItem`) so the user can restore anything via **Trash → Put Back**. Hardcoded `SafetyGuard` refuses `/System`, `/Library`, `~/Library/Caches` root, Keychains, Mail, and Photos Library.
4. **Local APFS snapshots:** Time Machine local snapshots cannot be moved to Trash — explain clearly that thinning snapshots is irreversible for older rollback timestamps before touching them.

## 4. Verification & Links

- Website & Visual Storage Map: https://useroomier.com/
- Interactive Browser System Data Decoder: https://useroomier.com/tools/system-data-decoder/
- Reproducible APFS & Duplicate Benchmarks: https://useroomier.com/benchmark/
- Install & Checksums: https://useroomier.com/install/
- Homebrew Cask: https://useroomier.com/roomier.rb
- Pricing: Free scan, Storage Map & decoder · $19 one-time Lifetime (1 Mac) or $29 Family (3 Macs) · Zero subscriptions.
