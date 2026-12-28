---
name: vids-voiceover-and-audio
description: >
  Add and balance audio inside an open Google Vids project via the active browser automation tool
  (Antigravity browser subagent, Chrome DevTools MCP, Playwright MCP, or equivalent): generate AI Voiceovers (script, voice style, tone, pacing),
  apply Automatic Transcript Trim on recorded clips, add Lyria AI music or
  stock audio tracks, and balance track volumes so voiceover stays crisp.
---

# Vids Voiceover & Audio (`vids-voiceover-and-audio`)

Reuse the active `browser` subagent (`send_message` with its `conversationId`) on the open Google Vids editor tab to build the voiceover and music layers.

## Workflow
1. **AI Voiceover Generation:**
   - Open the `Scripts` / `Voiceover` panel in Google Vids for each scene (or across the full script).
   - Paste the exact spoken lines from `storyboard.md`.
   - Select the locked AI voice style, accent, and emotional tone (e.g., empathetic/warm for the Emotional Scope; crisp/confident for the Buying-Behavior Scope).
   - Click `Generate voiceover` and insert the generated audio track onto the timeline aligned with the target scene.
2. **Recorded Clips Cleanup (If Applicable):**
   - When using uploaded or studio-recorded presenter clips, enable Google Vids' **Automatic Transcript Trim** to strip filler words and awkward dead-air pauses, and toggle background noise reduction.
3. **Background Music (Lyria AI / Stock Audio):**
   - Open the Music / Audio panel: either generate a custom royalty-free mood track (Lyria AI music, if enabled on the account) or select a matching stock music track.
   - Place the music track on the lower audio timeline track spanning the video (or split at the Emotional → Buying-Behavior pivot for a deliberate energy shift).
4. **Audio Balance:**
   - Lower the background music track volume so the voiceover and 5-second brand cue remain 100% intelligible on mobile speakers.
   - Verify no audio tracks overlap unintentionally or extend past the final CTA scene.
