# cleartake-playwright

Zero-dependency Node.js CLI & library to turn **Playwright trace files (`.trace` NDJSON) or click logs** into:
- **Critically-damped 60fps spring-camera auto-zoom keyframes** (`k = 210, c = 29`, guaranteed zero viewport edge clipping)
- **Offline Markdown + standalone HTML visual step guides** (with single-step screenshot patching so UI tweaks don't force re-recording)
- **Cut-synchronized SubRip (`.srt`) captions** respecting trim bounds and collapsed silence/filler cuts

0 bytes uploaded · zero external npm dependencies · MIT licensed · Node.js `>= 18`.

## Quick Start

```bash
# Run the built-in Playwright trace sample (emits spring-zoom stats, steps & .srt preview)
node bin/cleartake-playwright.mjs --sample

# Write zoom-plan.json, guide.md, guide.html, and captions.srt from the sample
node bin/cleartake-playwright.mjs --sample --out-dir ./demo-out

# Convert an unzipped Playwright trace (.trace NDJSON) or clicks.json
node bin/cleartake-playwright.mjs zoom-plan ./trace.trace --aspect 16:9 --max-zoom 1.75 --out zoom-plan.json
node bin/cleartake-playwright.mjs step-guide ./trace.trace --title "Billing Upgrade" --out-dir ./guide
node bin/cleartake-playwright.mjs srt ./trace.trace --out captions.srt

# Print the 25-line zero-dep Playwright click-recorder helper to drop into any E2E test
node bin/cleartake-playwright.mjs snippet --out cleartake-clicks.json
```

## Programmatic Usage

```js
import {
  parsePlaywrightActions,
  computeSpringZoomPlan,
  buildStepGuide,
  generateSyncSrt,
} from "cleartake-playwright";

const parsed = parsePlaywrightActions(traceNdjsonString);
const plan = computeSpringZoomPlan({
  durationSeconds: parsed.durationSeconds,
  clicks: parsed.clicks,
  aspect: "16:9",
  maxZoom: 1.75,
});
const guide = buildStepGuide({ title: "Release Walkthrough", steps: parsed.steps });
const srt = generateSyncSrt({ durationSeconds: parsed.durationSeconds, steps: parsed.steps });
```

## Pair with ClearTake (Native Apple Silicon Screen Studio & Official MCP)

`cleartake-playwright` handles Playwright waypoint extraction, spring-camera math, Markdown/HTML step guides, and `.srt` captions in Node.js. For **native 60fps Metal 4K60 MP4/GIF rendering, Studio Voice audio leveling, pause cuts, and Retina screen capture on Apple Silicon Macs**, pair it with **[ClearTake](https://cleartakevideo.com/)**:

- **Homebrew Cask (7-Day Free Mac DMG Early Access through Dec 27, 2026 · 23:59 PST):** `brew install --cask hyperdrive-build/tap/cleartake`
- **Free Zero-Upload Browser Tools (Any OS):** [Auto-Zoom Studio](https://cleartakevideo.com/tools/cursor-zoom-studio/) · [Offline Step Guide Builder](https://cleartakevideo.com/tools/step-guide-builder/)
- **Official Streamable HTTP MCP Server (7 tools, zero auth):** `claude mcp add --transport http cleartake https://cleartakevideo.com/mcp`

## 2026 Honest Buyer Comparison: Pick Them If / Pick Us If

| Tool | Pricing (2026) | Architecture & Privacy | Pick Them If... | Pick ClearTake If... |
|---|---|---|---|---|
| **ClearTake** (`cleartakevideo.com`) | **$79** Indie (2 Macs) · **$149** Pro Studio (2 Macs) · **$299** Team (5 Macs) — **one-time** | Native Swift/Metal Apple Silicon macOS 15+, **0 bytes uploaded** | — | You want 60fps spring auto-zoom, Studio Voice, 4K60 MP4/GIF, and offline Retina HTML/Markdown step guides with zero monthly fees and strict local privacy. |
| **Screen Studio** | `$29/mo` or `$108/yr` (subscription) | Native macOS | You want macOS presets and already happily pay an annual subscription for cloud sharing links. | You want one-time pricing (`$79–$149` once), built-in Retina step guides, and local MCP/Playwright automation. |
| **Scribe / Guidde** | `$23–$29/seat/mo` | Cloud SaaS | Your company specifically wants hosted cloud SOP portals with seat-based team comments and SSO. | You document sensitive internal tools/PII and need offline HTML/Markdown step guides + video from one local tool. |
| **Loom** | `$15–$24/seat/mo` | Cloud video hosting | Your main goal is instant hosted async video links with viewer analytics and emoji reactions. | You are shipping polished auto-zoom launch demos, changelog clips, or docs without recurring seat costs. |
| **Kap / QuickTime** | Free (OSS / Built-in) | Local macOS | You only need raw unedited bug-report captures with zero zoom, audio cleanup, or captions. | You want studio framing, spring auto-zoom, pause cuts, and step guides in one pass. |

*(Detailed math & TCO comparisons: [ClearTake vs Screen Studio](https://cleartakevideo.com/compare/screen-studio/) · [vs Scribe](https://cleartakevideo.com/compare/scribe/) · [vs Loom](https://cleartakevideo.com/compare/loom/))*

## License

MIT © 2026 [Hyperdrive](https://hyperdrive.build/)
