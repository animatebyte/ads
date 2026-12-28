---
name: ad-packaging-and-ab-variants
description: >
  Phase 09 of ads-producer. Exports QA-verified final ad masters across target
  aspect ratios (16:9, 9:16, 1:1), splices Hook A/B/C split-test variants,
  extracts high-CTR thumbnails, finalizes captions.srt, and writes
  campaign_launch_kit.md inside production/<campaign>/finished/.
---

# Ad Packaging & A/B Variants (`09-ad-packaging-and-ab-variants`)

Never launch a single creative without hook tests. You package the QA-verified ad into a complete, media-buyer-ready launch kit inside `production/<campaign>/finished/`.

## Prerequisites (Hard Gate)
- `gates.master_qa_passed` MUST be `true` in `project.json`.

## Deliverables in `production/<campaign>/finished/`
1. **Master Exports:**
   - `<campaign>_master_16x9.mp4` (YouTube In-Stream / CTV / Landing Page)
   - `<campaign>_vertical_9x16.mp4` (TikTok / Instagram Reels / YouTube Shorts)
   - `<campaign>_square_1x1.mp4` (Meta / LinkedIn Feed — when requested)
2. **Hook Split-Test Variants (`variants/`):**
   - `<campaign>_hookA_emotional.mp4`
   - `<campaign>_hookB_pattern_interrupt.mp4`
   - `<campaign>_hookC_direct_proof.mp4`
   *(Same proven body + Buying-Behavior Scope, swapping only the `0–3s` opening hook to isolate thumbstop rate.)*
3. **Thumbnails (`thumbnails/`):** 2–3 crisp, high-contrast cover frames with legible text inside safe zones.
4. **Subtitles (`captions.srt`)** & **`campaign_launch_kit.md`:**
   - Ad Primary Copy (short & long variants), Headlines, Description, CTA button label (`Shop Now` / `Try Free` / `Get Offer`), Audience Awareness targeting notes, and 7-day A/B testing metrics (`Thumbstop 3s %`, `Hold Rate 15s %`, `CTR`, `CPA/ROAS`).
