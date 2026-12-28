# Agent Flow (`agent-flow`)

A cross-agent plugin and skill pack that packages **Google Flow** ([flow.google.com](https://flow.google.com)) as a modular AI filmmaking and creative-tools workflow — compatible with **Antigravity**, **Claude Code**, **OpenAI Codex**, and other browser-capable coding agents.

## Cross-Agent Setup & Usage

`agent-flow` uses standard `SKILL.md` skills and `rules/AGENTS.md` operating rules so you can drop it into any agent runtime:

| Host Agent | How to Load | Browser Driver Used |
|---|---|---|
| **Antigravity** | Symlink into `~/.gemini/config/plugins/agent-flow` or reference directly from the workspace | Built-in `browser` subagent (`TypeName: "browser"`, `Model: "flash"`, session reuse via `send_message`) |
| **Claude Code** | Reference `agent-flow/rules/AGENTS.md` + `agent-flow/skills/*/SKILL.md` (or link into `.claude/skills/`) | Chrome DevTools MCP (`chrome-devtools-mcp`), Playwright MCP (`@playwright/mcp`), or Claude's browser tool |
| **OpenAI Codex** | Load `agent-flow/rules/AGENTS.md` as instructions and invoke skills under `agent-flow/skills/` (or link into `.agents/skills/`) | Connected browser MCP (`chrome-devtools-mcp` / `@playwright/mcp`) or native browser tool |
| **Other Agents** | Point the agent to `agent-flow/rules/AGENTS.md` and the active `skills/<skill>/SKILL.md` | Any interactive browser automation tool with an authenticated Chrome profile |

### Antigravity Local Symlink (Optional)

```bash
ln -s "$(pwd)/agents/agent-flow" ~/.gemini/config/plugins/agent-flow
```

## Included Customizations

### Rules (`rules/AGENTS.md`)
Always-on operating contract when using Google Flow:
- **Multi-Agent Browser Runtime Adapter:** Drives `https://flow.google.com/` directly through whichever browser runtime the host agent provides (Antigravity `browser` subagent, Chrome DevTools MCP, Playwright MCP, or native browser tool), reusing the same tab/session across steps.
- **Fast-Path Authentication Check:** Uses above-the-fold visual, DOM (`Account details`, `+ New project`, `/project/<id>`), and network (`batchexecute` HTTP `200`) signals to skip unnecessary sign-in prompts when already signed in.
- **Checkpoint Mode (default) vs. Full-Auto Mode:** Reads live `Generating will use <N> credits` and confirms before clicking `Start generation` or paid `4K Upscaled · 50 credits` exports unless `"auto mode"` / `"full-auto"` / `"run unattended"` is requested.
- **Hard Safety Boundaries:** Always pauses for Google sign-in, CAPTCHA, and quota/payment walls.
- **Portable File Staging:** Uses `browser_sandbox/uploads/` on Antigravity's sandboxed browser subagent, or direct local file paths on MCP/local browser runtimes.

### Skills (`skills/`)
1. **`flow-director`** — Turn a story idea, brief, or script into a structured `storyboard.md` with consistent Characters/Ingredients, cinematic prompts (with in-prompt camera choreography), native audio cues, and Flow model choices (`Omni 1.2 Flash`, `Veo 3.1`, `Nano Banana 2.1`; includes `references/veo-prompt-guide.md`).
2. **`flow-ingredients`** — Create/open a Flow project, organize Collections (`New collection`), create consistent Characters (`/project/<id>/character` with 6 archetypes), upload local reference media (`Upload` / `Upload media`), or generate reusable Image Ingredients in Manual Mode (`Flow Agent` OFF, `Nano Banana 2.1` / `Pro`).
3. **`flow-generate`** — Generate video shots (`Video` -> `Ingredients` or `Video` -> `Frames`) single-shot or in batch from `storyboard.md`, read exact live credit costs (`Generating will use <N> credits`), visually inspect outputs, and download clips across the 4-tier Download submenu (`270p Animated GIF`, `720p Original size`, `1080p Upscaled`, `4K Upscaled · 50 credits`).
4. **`flow-scene-builder`** — Sequence generated clips in Flow's `Scenes` view and Clip/Scene Editor (`/project/<id>/edit/<clipId>`), extract frames (`Save frame`), extend or edit clips (`Extend` / inline video edit), and download the finished video (`Download media` / `Download project`).
5. **`flow-tools`** — Discover and operate Flow's `Explore tools` gallery (`/project/<id>/tools`: `My Tools`, `Community` spotlight creatives, and 34 curated `Templates` cataloged in `references/tools-catalog.md`) and build custom zero-credit interactive creative apps in `Create tool` (`/project/<id>/create-tool`).
6. **`flow-sync`** *(manual-only, `disable-model-invocation: true`)* — Explicitly triggered by the user (e.g., `/flow-sync`) to run a strictly read-only, zero-credit live audit of `https://flow.google.com` across 7 canonical surfaces (including `/changelogs`, model pickers, Characters, Scenes/Editor, Download tiers, and Tools; tracked in `references/audit-checklist.md`), diff against this bundle, add newly launched features, fix UI drift, and prune deprecated or removed capabilities.
