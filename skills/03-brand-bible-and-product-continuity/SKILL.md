---
name: brand-bible-and-product-continuity
description: >
  Phase 03 of ads-producer. Locks Distinctive Brand Assets (Ehrenberg-Bass),
  early 5-second visual + audio branding (Google ABCD), product visual
  continuity (packaging, UI, hero angles), typography/color tokens, and
  spokesperson/AI Avatar specifications in brand_bible.json before visual
  production begins.
---

# Brand Bible & Product Continuity (`03-brand-bible-and-product-continuity`)

An ad that viewers love but cannot remember *who* made it burns media budget. You lock the visual and sonic **Distinctive Brand Assets** so every scene in Google Vids and any Veo hero clips belong unmistakably to the same brand.

## Inputs → Outputs
- **Input:** `00_verification/ad_brief.md`, `01_script/ad_script.md`, `02_psychology_scope/scope_curve.md`.
- **Output inside `production/<campaign>/studio/03_brand_bible/`:**
  1. `brand_bible.json` — Colors (hex), fonts, logo rules, sonic cue, product visual invariants, spokesperson/avatar spec.
  2. `color_type_spec.md` — Emotional Scope vs. Buying-Behavior Scope color/contrast shifts (e.g., moody relatable palette → crisp high-contrast product & CTA palette).
  3. `product_refs/` & `logos/` — Clean local reference images ready to stage into `browser_sandbox/uploads/` for Google Vids.

## Core Standards
1. **5-Second Early Branding Rule (Google ABCD):** The brand logo, distinctive product silhouette, brand color accent, or spoken brand name MUST appear between `0–5s` — naturally integrated, never as a boring static logo bumper.
2. **Product Visual Invariants:** Document exact packaging colors, label text, physical proportions, and UI screen states so Veo clips never hallucinate distorted labels or wrong colors.
3. **Spokesperson / AI Avatar Lock:** If using a Google Vids AI Avatar or recurring actor, lock wardrobe, background setting, tone, and framing so scenes stay visually continuous.
4. **CTA Visual Contrast:** Reserve the brand's highest-contrast accent color strictly for the CTA button, offer badge, and key proof callouts so the viewer's eye locks onto the action prompt.

## Gate
- Flip `gates.brand_bible_locked = true` in `project.json` once `brand_bible.json` and reference assets are approved.
