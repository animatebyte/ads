---
name: vids-media-and-veo
description: >
  Populate scenes inside an open Google Vids project via the active browser automation tool
  (Antigravity browser subagent, Chrome DevTools MCP, Playwright MCP, or equivalent): generate Veo AI video clips, add directable AI Avatars, insert
  built-in stock media, upload staged local product images/clips from
  browser_sandbox/uploads/, or pull assets from Google Drive/Photos.
---

# Vids Media & Veo (`vids-media-and-veo`)

Reuse the active `browser` subagent (`send_message` with its `conversationId`) on the open Google Vids editor tab to populate every scene defined in `storyboard.md`.

## Asset Staging & Upload Strategy (Before Browser Call)
Google Vids' `Assets -> Upload` and `Insert -> Upload` buttons use the browser's File System Access API (`showOpenFilePicker()`), which does not expose a standard `<input type="file">` in automated webviews. Use this exact priority order for `PRODUCT_UPLOAD` assets (logos, product photos, screen recordings, Google Flow clips):

1. **Primary Autonomous Path — Google Drive Bridge (Recommended):**
   - If the **Google Drive plugin (`gdrive`)** is installed and signed in, upload all local product JPGs/PNGs/MP4s into a dedicated Drive folder (e.g., `SnollyPaws/<campaign>/`) using the `gdrive` CLI.
   - Inside Google Vids, open **Assets → Drive & Photos**, search or open that folder, and insert every genuine product image and MP4 video directly onto the target scenes — 100% autonomous, zero OS file picker needed.
2. **Fallback Staging Path (Standard File Input):**
   - Copy each local file to `<Artifact Directory Path>/browser_sandbox/uploads/<filename>` (single-segment filename) and pass the bare `<filename>` to the `browser` subagent for any surface that exposes `<input type="file">`.
3. **If `gdrive` is not installed:**
   - Suggest installing the a **Google Drive** CLI/plugin/MCP, or pause and ask the user to drop the local files into Google Vids' `Assets` panel.

## Per-Scene Execution Rules
1. **Scene Selection / Creation:** Select the target scene in the bottom/left scene strip or click `+` (`Add scene`) to create it.
2. **By Asset Source:**
   - **`VEO_CLIP`:** Open Google Vids' AI video / Veo generator panel (`Generate video` / `Veo`), paste the scene's prompt (and attach a reference image if image-to-video is used). In `checkpoint` mode, confirm before clicking Generate; in `auto` mode, generate, wait for completion, visually verify, and insert onto the scene canvas.
   - **`AI_AVATAR`:** Open the AI Avatars panel, choose the locked brand spokesperson avatar, paste the scene's spoken script, set the emotional tone/language, confirm (in `checkpoint` mode), generate, and place on the canvas.
   - **`PRODUCT_UPLOAD`:** Open `Insert` → `Upload from computer` (or drag/drop file input) and upload the staged `<filename>` from `browser_sandbox/uploads/`. Resize/position cleanly inside platform safe zones.
   - **`STOCK_MEDIA`:** Open the Stock media sidebar, search the scene's keywords, pick a crisp, non-watermarked clip/image matching the scene mood, and insert it.
   - **`OFFER_CTA_CARD`:** Add native Vids text boxes, brand-colored shapes/buttons, guarantee badges, and high-contrast CTA text strictly inside safe zones.
3. **Visual Verification:** Capture and inspect a screenshot of each populated scene to confirm zero text clipping, clean product legibility, and visual continuity before moving to `vids-voiceover-and-audio`.
