---
name: vids-create
description: >
  Create, open, and initialize a Google Vids (vids.google.com) project via
  the active browser automation tool (Antigravity, Claude Code, Codex, or MCP browser): run Fast-Path Auth check, launch via Help me
  create (prompt or Google Doc/Slides import), Templates, or Blank video, set
  aspect ratio (16:9, 9:16, 1:1), title the project, and apply brand styling.
---

# Vids Create (`vids-create`)

Open **Google Vids (`https://vids.google.com/`)** via the active browser automation tool (Antigravity `browser` subagent with `Model: "flash"`, Chrome DevTools MCP, Playwright MCP, or equivalent) and initialize a clean project ready for scene building.

## Workflow
1. **Fast-Path Auth Check:**
   - Check the current tab if already on `vids.google.com` or `docs.google.com/videos`; otherwise navigate directly to `https://vids.google.com/` (or `https://vids.new` for a direct new video).
   - Confirm signed-in Workspace state via visible Google Account avatar, `Help me create` / `Blank video` / `Templates`, or editor toolbar. Pause with `LOGIN_REQUIRED` only if blocked on `accounts.google.com` or a sign-in page.
2. **Choose Creation Path:**
   - **Help me create (AI Storyboard Draft):** Click `Help me create`, enter the structured prompt (or attach a referenced Google Doc / Google Slides file from Drive), select a visual style/color palette, and confirm before generating (in `checkpoint` mode).
   - **Template:** Open `Templates`, pick a matching commercial/pitch/product template, and apply it.
   - **Blank Video (Recommended for precision ads):** Open a blank project, set the project title in the top-left title field, configure the canvas aspect ratio (`16:9` widescreen, `9:16` vertical, or `1:1` square) via canvas/format settings, and apply brand colors/fonts from `brand_bible.json` if available.
3. **Return Session State:** Return the `browser` subagent `conversationId` and the live Google Vids project URL (`https://docs.google.com/videos/d/<id>/edit`) so downstream skills (`vids-media-and-veo`, `vids-voiceover-and-audio`, `vids-timeline-and-export`) reuse the exact same tab and session.
