# Agent Vids (`agent-vids`)

A cross-agent plugin and skill pack that packages **Google Vids** ([vids.google.com](https://vids.google.com)) as a modular commercial & cinematic video production workflow — compatible with **Antigravity**, **Claude Code**, **OpenAI Codex**, and other browser-capable coding agents.

## Cross-Agent Setup & Usage

`agent-vids` uses standard `SKILL.md` skills and `rules/AGENTS.md` operating rules so you can drop it into any agent runtime:

| Host Agent | How to Load | Browser Driver Used |
|---|---|---|
| **Antigravity** | Symlink into `~/.gemini/config/plugins/agent-vids` or reference directly from the workspace | Built-in `browser` subagent (`TypeName: "browser"`, `Model: "flash"`, session reuse via `send_message`) |
| **Claude Code** | Reference `agent-vids/rules/AGENTS.md` + `agent-vids/skills/*/SKILL.md` (or link into `.claude/skills/`) | Chrome DevTools MCP (`chrome-devtools-mcp`), Playwright MCP (`@playwright/mcp`), or Claude's browser tool |
| **OpenAI Codex** | Load `agent-vids/rules/AGENTS.md` as instructions and invoke skills under `agent-vids/skills/` (or link into `.agents/skills/`) | Connected browser MCP (`chrome-devtools-mcp` / `@playwright/mcp`) or native browser tool |
| **Other Agents** | Point the agent to `agent-vids/rules/AGENTS.md` and the active `skills/<skill>/SKILL.md` | Any interactive browser automation tool with an authenticated Google Workspace Chrome profile |

### Antigravity Local Symlink (Optional)

```bash
ln -s "$(pwd)/agents/agent-vids" ~/.gemini/config/plugins/agent-vids
```

## Included Customizations

### Rules (`rules/AGENTS.md`)
Always-on operating contract when using Google Vids:
- **Multi-Agent Browser Runtime Adapter:** Opens `https://vids.google.com/` directly (or `https://vids.new` for a new video) via whichever browser runtime the host agent provides (Antigravity `browser` subagent, Chrome DevTools MCP, Playwright MCP, or native browser tool), reusing the same tab/session across steps.
- **Fast-Path Authentication Check:** Uses above-the-fold visual and DOM signals (Google Account avatar, `+` / `Blank video` / `Help me create`, recent Vids gallery or editor canvas) to skip unnecessary sign-in prompts when already signed in.
- **Checkpoint Mode (default) vs. Full-Auto Mode:** Confirms before triggering AI generation quotas (Veo clips, AI Avatars, Lyria music) or final MP4 exports unless `"auto mode"` / `"full-auto"` / `"run unattended"` is requested.
- **Hard Safety Boundaries:** Always pauses for Google Workspace sign-in, CAPTCHA, and plan/quota walls.
- **Portable File Staging:** Supports Google Drive upload (`Assets → Drive & Photos`), `browser_sandbox/uploads/` on Antigravity's sandboxed browser subagent, or direct local file paths on MCP/local browser runtimes.

### Skills (`skills/`)
1. **`vids-director`** — Turn a brief or script into a Google Vids-native `storyboard.md` with scene durations, AI Voiceover/Avatar scripts, Veo clip prompts, stock media cues, text/CTA overlays, and music mood.
2. **`vids-create`** — Open `https://vids.google.com/`, start a project via `Help me create` (prompt or Google Doc/Slides import), Templates, or Blank canvas, and configure aspect ratio (`16:9`, `9:16`, `1:1`) and brand style.
3. **`vids-media-and-veo`** — Populate scenes with Veo AI video clips, directable AI Avatars, built-in royalty-free stock media, uploaded local assets, or Google Drive files (including hero clips generated with `agent-flow`).
4. **`vids-voiceover-and-audio`** — Generate natural AI Voiceovers (script, voice style, tone, language), use built-in recording + Automatic Transcript Trim, add Lyria AI music or stock audio tracks, and balance track levels.
5. **`vids-timeline-and-export`** — Sequence and trim scenes on the multi-layer timeline, time kinetic text/CTA overlays and transitions, visually inspect preview playback, and export/download the finished MP4.
6. **`vids-sync`** *(manual-only, `disable-model-invocation: true`)* — Explicitly triggered by the user (e.g., `/vids-sync`) to run a read-only live audit of `https://vids.google.com` to detect newly launched features or UI drift and keep this bundle up to date.
