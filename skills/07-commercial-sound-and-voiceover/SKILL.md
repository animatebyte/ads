---
name: commercial-sound-and-voiceover
description: >
  Phase 07 of ads-producer. Engineers the ad's audio persuasion layer: 5-second
  sonic brand cue, voiceover cadence shift between Emotional Scope and
  Buying-Behavior Scope, SFX punctuation for hooks and visual proof reveals,
  music mood transition, sidechain ducking, and -14 LUFS social/broadcast
  loudness mastering.
---

# Commercial Sound & Voiceover (`07-commercial-sound-and-voiceover`)

Audio drives up to half of an ad's emotional impact and recall. Google ABCD research proves that **audio reinforcement (spoken brand name + sonic cue)** dramatically multiplies visual branding lift.

## Inputs → Outputs
- **Input:** `01_script/ad_script.md`, `02_psychology_scope/scope_curve.md`, `06_vids_production/exports/`.
- **Output inside `production/<campaign>/studio/07_sound/`:**
  1. `audio_spotting.json` — Timestamped VO cadence, music cue shifts, sonic logo, and SFX hits.
  2. `mix.wav` — Mastered stereo mix normalized to `-14 LUFS` integrated (`-1 dBTP` true peak).

## Scope-Driven Audio Rules
1. **Emotional Scope Audio (`0–15s`):** Intimate, relatable VO delivery (`~2.3 words/sec`), sparse emotional bed or grounded ambient SFX so the viewer feels human authenticity — never "used-car salesman" energy.
2. **Pivot Beat SFX (`14–16s`):** Use a subtle musical swell, riser, or clean beat-drop right at the System 1 → System 2 pivot to signal *"here comes the answer."*
3. **Buying-Behavior Scope Audio (`15–30s`):** Crisp, confident, energetic VO (`~2.7 words/sec`), subtle UI/proof clicks on visual demonstrations, and an upbeat rhythmic track that accelerates momentum toward the CTA.
4. **Ducking & Clarity:** Always duck music `-12 dB` to `-18 dB` under voiceover (`sidechaincompress` in FFmpeg or Vids audio track levels) so every word of the offer, guarantee, and CTA is 100% intelligible on phone speakers.
