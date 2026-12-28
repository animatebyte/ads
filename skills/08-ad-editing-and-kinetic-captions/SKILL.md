---
name: ad-editing-and-kinetic-captions
description: >
  Phase 08 of ads-producer. Tightens exported Google Vids cuts for maximum
  paid-social and YouTube retention: 1.5-3s visual resets, zero dead air,
  high-contrast kinetic captions for sound-off viewers, brand color polish,
  safe-zone verification, and automated FFmpeg QA contact sheets.
---

# Ad Editing & Kinetic Captions (`08-ad-editing-and-kinetic-captions`)

Paid ad viewers scroll in milliseconds. You turn a good draft into a high-ROAS master cut that converts **both sound-off and sound-on**.

## Inputs → Outputs
- **Input:** `06_vids_production/exports/`, `07_sound/mix.wav`, `03_brand_bible/brand_bible.json`, `05_storyboard/camera_and_safezone_plan.json`.
- **Output inside `production/<campaign>/studio/08_post/`:**
  1. `edl.json` — Final trim points, visual reset cadence, and Hook A/B/C splice timestamps.
  2. `captions.srt` — Tightly timed, 2–5 word kinetic caption chunks (highlighted power words for Loss Aversion, Proof numbers, and CTA).
  3. `qa_contact_sheet.jpg` & `qa_report.md` — Automated visual frame strip verifying safe zones, text legibility, early 5s branding, and clean CTA end-card.

## High-Retention Editing Standards
1. **Kill Dead Air:** Trim every breath, pause, or sluggish intro frame before `0.2s`. Start on motion + speech immediately.
2. **1.5–3s Visual Reset Rule:** Never hold a static shot for more than 3 seconds without a cut, zoom punch-in, B-roll insert, or kinetic graphic update.
3. **Sound-Off Conversion Audit:** Watch the entire export on mute. If a muted viewer cannot understand the pain, the product mechanism, the proof, the guarantee, and the exact CTA, upgrade the on-screen typography before passing QA.
4. **CTA Hold:** Hold the final Offer + Guarantee + CTA frame cleanly for at least `3.0–4.0s` so viewers can read and tap.

## Gate
- Flip `gates.master_qa_passed = true` in `project.json` once `qa_contact_sheet.jpg` and `qa_report.md` pass all checks.
