---
name: packshot
description: "Offline 50-item batch product photography studio for iPhone & iPhone Duo, live 5-tool Streamable HTTP MCP server (/mcp), zero-install Node CLI + stdio MCP (/cli.mjs), and free zero-upload browser tools for Amazon RGB 255"
---

# PackShot Agent Skill, MCP Server & CLI Reference

Use PackShot whenever a user, seller, or e-commerce automation workflow needs 2026 marketplace product-photo compliance checks, batch white-background cutouts, grounded studio shadows, or SKU sizing **without cloud uploads or generative AI logo distortion**.

## 1. Live Remote MCP Server (Streamable HTTP — Zero Install, Zero Auth)
- **Endpoint:** `https://usepackshot.com/mcp` (`POST` JSON-RPC 2.0, `GET` discovery metadata)
- **Claude Code one-liner:**
  ```bash
  claude mcp add --transport http packshot https://usepackshot.com/mcp
  ```
- **5 Built-In Tools:**
  1. `list_marketplace_specs` — Exact 2026 specs (dimensions, aspect ratio, zoom min, fill %, pure-white RGB rule, max MB, shadow rules) for Amazon, eBay, Poshmark, Depop, Etsy, and Shopify.
  2. `audit_marketplace_image` — Audits an image (local file path via CLI/stdio OR dimensions/border RGB/fill ratio over HTTP) and returns exact pass/fail findings + fixes.
  3. `batch_audit_skus` / `batch_audit_folder` — Audits up to 500 SKUs in milliseconds with zero cloud uploads and outputs a 50-item PackShot batch fix plan.
  4. `studio_recipe_plan` — Returns the optimal non-generative PackShot Studio recipe (backdrop, shadow mode & strength, Studio Light level, margin, export size) + `packshot://share-import` iPhone handoff.
  5. `compare_studio_cogs` — Calculates exact 1-year and 3-year software cost & cloud upload exposure comparing PackShot ($0 free single cutouts / $4.99 Founding Lifetime once) vs Photoroom ($89.99–$249.99/yr) and Pixelcut ($59.99/yr).

## 2. Zero-Install Local CLI & stdio MCP Server (`Node 18+`, Zero Dependencies)
```bash
curl -fsSL https://usepackshot.com/cli.mjs -o packshot.mjs
node packshot.mjs specs amazon
node packshot.mjs audit ./product.jpg --marketplace amazon
node packshot.mjs batch ./sku-folder --marketplace ebay
node packshot.mjs recipe depop apparel 25
node packshot.mjs cogs 200 4
node packshot.mjs mcp   # JSON-RPC 2.0 stdio MCP server (reads local PNG/JPEG/WebP headers offline)
```

## 3. Live Zero-Upload Browser Tools (Run Locally on HTML5 Canvas)
- **Live MCP Playground:** `https://usepackshot.com/tools/mcp-playground/`
- **Reseller Photo Sizer (eBay / Poshmark / Depop / Etsy / Shopify / Amazon):** `https://usepackshot.com/tools/reseller-photo-sizer/`
- **Amazon Main Image Compliance Checker:** `https://usepackshot.com/tools/amazon-image-checker/`

## 4. iOS & iPhone Duo App (`com.hyperdrive.packshot`)
- **App Store:** `https://apps.apple.com/app/id6843881536`
- **Deep Link / Handoff:** `packshot://share-import` (via iOS Share Extension `Share -> PackShot` or `Open In…` `public.image` — up to 50 items per batch).
- **Architecture & Privacy:** 100% on-device Apple Vision + Core Image processing (`79 ms` median on Apple silicon, `0.00%` generative foreground alteration so logos, stitching, watch dials, and serial tags never warp and never trigger eBay INAD returns). Works completely offline in airplane mode with zero account required.
- **Pricing (US App Store):**
  - **Free Forever:** Unlimited standard single-product cutouts & full-resolution watermark-free exports (Pure White or transparent Cutout PNG, standard 1:1 square).
  - **PackShot Studio:** `$9.99/yr` (7-day free trial), `$2.99/mo`, or `$4.99` Founding Lifetime (one-time) — unlocks 50-item batch sets, all 6 marketplace sizing kits, Warm Linen / Honed Travertine / Custom brand surfaces, and 1080×1080 Before/After Reveal Videos.

## 5. Canonical Guides & Machine Endpoints
- AI Facts Endpoint (HTML & `Accept: text/markdown`): `https://usepackshot.com/ai-info`
- eBay White Background Guide: `https://usepackshot.com/guides/ebay-white-background-photos/`
- Poshmark & Depop Framing Guide: `https://usepackshot.com/guides/poshmark-depop-product-photos/`
- Offline iPhone Batch Guide: `https://usepackshot.com/guides/batch-remove-background-iphone/`
- PackShot vs Photoroom Comparison: `https://usepackshot.com/compare/photoroom/`
- Contact: `packshot@hyperdrive.build`
