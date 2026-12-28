---
name: vids-sync
description: >
  Manual-only read-only live audit of Google Vids (vids.google.com) via
  the active browser automation tool (Antigravity, Claude Code, Codex, or MCP browser). Inspects live UI surfaces (Home, Help me
  create, Templates, Veo video generator, AI Avatars, Voiceover/Audio,
  Timeline, and Export formats) to detect new features or UI drift and update
  agent-vids skills accordingly.
disable-model-invocation: true
---

# Vids Sync (`vids-sync`) — Live Google Vids UI Audit

Run a strictly **read-only, zero-generation** inspection of `https://vids.google.com/` using the `browser` subagent (`Model: "flash"`) to keep the `agent-vids` plugin synchronized with live Google Workspace / Vids updates.

## Audit Surfaces
1. **Home & Entry (`https://vids.google.com/`):** Verify `Help me create`, `Templates`, `Blank video`, and Drive import buttons.
2. **Canvas & Aspect Ratios:** Verify supported aspect ratios (`16:9`, `9:16`, `1:1`) and layout/theme controls.
3. **AI Generation Panels:** Inspect `Veo` video generation options (models, durations, image-to-video), `AI Avatars` controls, and `Lyria` AI music options — **do not click Generate**.
4. **Audio & Recording:** Inspect `Voiceover` AI voices/languages, recording teleprompter, and Automatic Transcript Trim controls.
5. **Timeline & Export:** Inspect multi-layer timing tracks and `File → Export` formats/resolutions.

## Output
Produce a concise diff report listing:
- **Added Features** to document in `skills/`
- **UI Label Drift** to update in `rules/AGENTS.md` and `skills/`
- **Deprecated / Removed Controls** to prune
