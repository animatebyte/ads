---
name: vids-timeline-and-export
description: >
  Fine-tune the multi-layer timeline and export a finished MP4 from Google Vids
  (vids.google.com) via the active browser automation tool (Antigravity browser subagent, Chrome DevTools MCP, Playwright MCP, or equivalent): trim scene durations,
  sync kinetic text/CTA overlays and transitions, visually verify preview
  playback, and download the rendered MP4 to the local workspace.
---

# Vids Timeline & Export (`vids-timeline-and-export`)

Reuse the active `browser` subagent (`send_message` with its `conversationId`) on the open Google Vids editor tab to finalize timing, verify visual polish, and export the MP4.

## Workflow
1. **Timeline Precision Timing:**
   - Open the bottom **Timeline** view and show object timing tracks (`Show timing`).
   - Trim or extend each scene and media clip to match the exact durations in `storyboard.md` / `beat_sheet.json` (eliminating dead air at `0:00` and holding the final CTA end-card for `3–4s`).
   - Stagger kinetic text overlays, proof badges, and CTA buttons so they enter on the exact spoken cue.
   - Apply crisp scene transitions (prefer clean cuts or subtle `0.2s` dissolves; avoid distracting gimmicky wipes).
2. **Visual & Safe-Zone Preview Check:**
   - Scrub through key timestamps (`0:01` hook, `0:04` early brand cue, scope pivot second, visual proof beat, final CTA frame) and verify clean rendering, legible typography, and zero visual overlap.
3. **Export to MP4 (Preferred Autonomous Path — Export to Drive):**
   - In `checkpoint` mode, report the finalized scene count, total runtime, and aspect ratio, and ask the user to confirm before exporting.
   - Open `File` → `Export to Drive` (preferred when the `gdrive` plugin is connected) so Google Vids renders the MP4 directly into Google Drive and returns its Drive file ID/URL, then pull the MP4 straight into `production/<campaign>/studio/06_vids_production/exports/` and `production/<campaign>/finished/` using `gdrive readonly download <FILE_ID> --out <path>`.
   - Fallback (if `gdrive` is not connected): Open `File` → `Download` → `MP4 video (.mp4)` and copy the downloaded MP4 into `production/<campaign>/finished/`.
