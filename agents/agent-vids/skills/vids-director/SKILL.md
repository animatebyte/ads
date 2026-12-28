---
name: vids-director
description: >
  Plan a Google Vids (vids.google.com) video or commercial ad production: break
  a brief, script, or Google Doc into a structured Vids-native storyboard.md
  with scene durations, Emotional vs. Buying-Behavior scope labels, AI Voiceover
  or AI Avatar scripts, Veo clip prompts, stock media cues, text/CTA overlays,
  and music mood choices.
---

# Vids Director (`vids-director`)

Plan a clean, production-ready **`storyboard.md`** tailored specifically to **Google Vids (`https://vids.google.com`)**'s scene-based editor, AI Voiceovers, AI Avatars, built-in Veo clip generation, stock media library, and multi-layer timeline.

## Storyboard Contract

Every scene in `storyboard.md` must specify:
1. **Scene ID & Timing:** `S01 (0:00–0:03, 3.0s)` — sum of scenes must match target runtime (`15s`, `30s`, `45s`, `60s`).
2. **Scope & Psychological Job:** `Emotional Scope` | `Bridge Pivot` | `Buying-Behavior Scope` + intensity (`1–10`) + injected trigger (if commercial ad).
3. **Asset Source:**
   - `VEO_CLIP` — Exact concise Veo visual prompt (subject, motion, lighting, framing, no garbled text inside Veo).
   - `AI_AVATAR` — Spokesperson persona, emotional tone, framing, and spoken script.
   - `PRODUCT_UPLOAD` — Exact local filename to stage into `browser_sandbox/uploads/`.
   - `STOCK_MEDIA` — Exact search keywords for Google Vids' stock video/image library.
   - `OFFER_CTA_CARD` — Native Vids layout (headline, value stack bullets, guarantee badge, CTA button text).
4. **On-Screen Text Overlay:** Short, high-contrast copy (max 6–8 words per scene) kept inside platform safe zones.
5. **Voiceover & Audio:** Exact spoken script (~2.5 words/sec), AI voice style/tone, and background music mood (e.g., *emotional piano build → energetic modern synth beat*).

## Output
Save to `storyboard.md` (inside `production/<campaign>/studio/05_storyboard/` when running inside `ads-producer`, or the user's working directory), then hand off to `vids-create`.
