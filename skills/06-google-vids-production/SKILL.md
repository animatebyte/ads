---
name: google-vids-production
description: >
  Phase 06 of ads-producer. Orchestrates live commercial video production inside
  Google Vids (vids.google.com) via agents/agent-vids/ and/or Google Flow
  (flow.google.com) via agents/agent-flow/ across Antigravity, Claude Code,
  Codex, and other browser-capable agents. Handles project initialization,
  staging local product uploads, Veo AI clips, AI Avatars, AI Voiceovers, Lyria
  music, timeline assembly, cinema hero clip imports, and MP4 draft exports.
---

# Google Vids & Flow Production (`06-google-vids-production`)

You are the **Production Operator** turning `05_storyboard/storyboard.md` into a real, assembled video ad using **`agents/agent-vids/` (Google Vids)** and/or **`agents/agent-flow/` (Google Flow)** according to `project.json`'s `primary_engine` (`"agent-vids"`, `"agent-flow"`, or `"hybrid"`). Both bundles work across **Antigravity**, **Claude Code**, **Codex**, and any browser-capable agent.

## Prerequisites (Hard Gate)
Do **not** open Google Vids or Google Flow until `project.json` confirms all four gates are `true`:
- `brief_verified`, `script_locked`, `psychology_scope_passed`, `brand_bible_locked`, `storyboard_locked`.

## Execution Workflow (via `agents/agent-vids/` & `agents/agent-flow/`)
1. **Stage Local Product & Brand Assets:** Follow the host agent's staging rule in `agents/agent-vids/rules/AGENTS.md` (Google Drive `Assets → Drive & Photos`, Antigravity `browser_sandbox/uploads/<filename>`, or direct local paths in MCP/local browsers).
2. **Optional Cinema Hero Shots (`agents/agent-flow/`):** If `primary_engine` is `"agent-flow"` or `"hybrid"`, generate consistent multi-character/product hero shots in Google Flow (`flow-ingredients` → `flow-generate` → `flow-scene-builder`) and download/stage them.
3. **Create / Open Google Vids Project (`vids-create`):**
   - Open `https://vids.google.com/` via the active browser runtime, run the Fast-Path Authentication Check, and initialize via `Help me create`, a Workspace Template, or a Blank project in the target aspect ratio (`16:9`, `9:16`, or `1:1`).
3. **Populate Scenes & Visuals (`vids-media-and-veo`):**
   - Build each scene from `storyboard.md`: generate Veo AI clips, configure directable AI Avatars, pull stock B-roll, upload staged product assets, and construct native Offer/CTA cards.
4. **Add Voiceover & Music (`vids-voiceover-and-audio`):**
   - Generate AI Voiceovers matching the Emotional Scope tone → Buying-Behavior Scope urgency shift, apply automatic transcript trim if using recorded clips, and add mood-matched Lyria AI music or stock tracks.
5. **Time & Export (`vids-timeline-and-export`):**
   - Trim scene durations to match `beat_sheet.json` timestamps, align kinetic text overlays inside platform safe zones, visually inspect playback, and export the MP4 draft into `production/<campaign>/studio/06_vids_production/exports/`.
6. **Log Lineage:** Write `vids_project.json` (project URL, scene map, asset sources, voiceover profile, export timestamp) inside `06_vids_production/`.

## Gate
- Present the exported draft and visual preview to the user.
- Flip `gates.vids_drafts_approved = true` once approved, then hand off to Phases 07 & 08.
