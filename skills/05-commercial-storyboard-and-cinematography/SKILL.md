---
name: commercial-storyboard-and-cinematography
description: >
  Phase 05 of ads-producer. Builds the production-ready storyboard.md and
  camera_and_safezone_plan.json with mobile-first tight framing, platform UI
  safe zones (TikTok, Reels, Shorts, YouTube), motivated product lighting,
  eye-trace into CTA, and per-scene Google Vids asset sourcing tags.
---

# Commercial Storyboard & Cinematography (`05-commercial-storyboard-and-cinematography`)

You translate the locked script, psychology curve, and demo choreography into a **Google Vids-ready visual blueprint** where every scene is legible on a 6-inch smartphone screen and leads the viewer's eye directly into the final CTA.

## Inputs → Outputs
- **Input:** `01_script/beat_sheet.json`, `02_psychology_scope/scope_curve.md`, `03_brand_bible/brand_bible.json`, `04_choreography/demo_proof_beats.json`.
- **Output inside `production/<campaign>/studio/05_storyboard/`:**
  1. `storyboard.md` — Complete scene-by-scene production table compatible with `agent-vids` (`vids-director` / `vids-create` / `vids-media-and-veo`) and/or `agent-flow` (`flow-director` / `flow-generate`).
  2. `camera_and_safezone_plan.json` — Framing, lighting, aspect-ratio safe zones, eye-trace targets, and asset source per scene.

## Commercial Visual Rules
1. **Tight Mobile-First Framing:** Prefer close-ups and medium close-ups over distant wide shots; faces and product labels must read cleanly on mobile.
2. **Platform Safe Zones (`9:16` Vertical):**
   - Keep critical text, faces, and CTA badges inside the **center 65% vertical band**:
     - Top `14%` reserved for status bar / platform header.
     - Bottom `25%` reserved for caption/handle/CTA bar overlays.
     - Right `15%` reserved for like/comment/share icons.
3. **Scope Visual Shift:** Shift lighting and pacing cleanly at the Emotional → Buying-Behavior pivot (e.g., warmer/moodier naturalistic lighting in the Emotional Scope → brighter, crisp, high-contrast studio/product clarity in the Buying-Behavior Scope).
4. **Google Vids Asset Source Tagging:** Every scene in `storyboard.md` MUST specify its exact asset source:
   - `VEO_CLIP` (generated via Veo inside Google Vids — or via `agent-flow` for cinema hero shots)
   - `AI_AVATAR` (Google Vids directable AI Avatar spokesperson)
   - `PRODUCT_UPLOAD` (local product photo/clip/screen-recording staged via `browser_sandbox/uploads/`)
   - `STOCK_MEDIA` (Google Vids built-in royalty-free stock library)
   - `OFFER_CTA_CARD` (native Google Vids typography, shapes, value stack & CTA end-card)

## Gate
- Flip `gates.storyboard_locked = true` in `project.json` once the user approves `storyboard.md` and `camera_and_safezone_plan.json`.
