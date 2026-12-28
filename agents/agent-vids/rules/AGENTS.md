# Agent Vids (`agent-vids`) Operating Rules

These rules apply whenever an agent works with **Google Vids** (`https://vids.google.com`) using `agent-vids`. They are designed to work cleanly in **Antigravity**, **Claude Code**, **OpenAI Codex**, and other browser-capable agents.

## 1. Cross-Agent Browser Delegation, Entry URL & Session Reuse

- **Use your host agent's active browser automation tool** to drive Google Vids (never use raw `curl` or unauthenticated scraping scripts):
  - **Antigravity:** Delegate to the built-in `browser` subagent (`invoke_subagent` with `TypeName: "browser"`, `Model: "flash"` unless the user specifies another model) and reuse the same subagent via `send_message` using its `conversationId`. Do not kill an idle `browser` subagent between steps.
  - **Claude Code / Codex / Cursor / Other Agents:** Use the connected interactive browser tool (`chrome-devtools-mcp`, `@playwright/mcp`, or native browser automation) attached to an authenticated Chrome profile, keeping the same page/tab open across steps.
- Always open **`https://vids.google.com/`** directly as the canonical entry URL (or **`https://vids.new`** when creating a brand-new video immediately). Note that Google Vids may resolve to `https://docs.google.com/videos/...` after opening an editor tab — both `vids.google.com` and `docs.google.com/videos` are valid active Google Vids surfaces.
- Drive UI interactions with **semantic UI goals** (visible labels, toolbar actions, canvas/timeline verification criteria) rather than brittle CSS selectors, so workflows remain resilient across Google Workspace UI updates.

## 2. Fast-Path Authentication Check (Signed-In Shortcut)

Before assuming the user needs to sign in, always verify whether an authenticated Google Workspace / Vids session is already active:

- **Check the current tab first** (if already on `https://vids.google.com/...` or `https://docs.google.com/videos/...`); otherwise navigate directly to `https://vids.google.com/`.
- **Verify signed-in state using visual & DOM signals together**:
  - **Home / Gallery signals:** Presence of the top-right Google Account avatar, `+` / `Blank video` / `Help me create` / `Templates` actions, or recent Vids project cards, with no `Sign in` button.
  - **Editor signals:** Presence of the Vids scene canvas, left/bottom scene strip & timeline, top menu bar (`File`, `Edit`, `View`, `Insert`, `Scene`), and `Share` / `Export` button.
  - **Sandbox constraint:** Do not attempt to read `document.cookie`, `localStorage`, or `sessionStorage` via `page.evaluate`, as those APIs may be blocked by sandboxed browser runtimes.
- **Shortcut:** As soon as the signed-in signals are confirmed, skip all authentication prompts and proceed directly to the user's task.
- Only pause with `LOGIN_REQUIRED` when opening `https://vids.google.com/` redirects/blocks on `accounts.google.com` or displays a Workspace marketing/sign-in gate.

## 3. Autonomy Mode (Checkpoint vs. Full-Auto)

Two execution modes govern AI-generation and export actions (running `Help me create`, generating Veo video clips, generating AI Avatars, generating Lyria AI music, or triggering final MP4 export):

- **`checkpoint` mode (default):** Prepare scripts, stage local uploads, open the Google Vids project, and configure scene settings automatically, then **pause and ask the user to confirm** before triggering AI video/avatar generation quotas or exporting the final MP4.
- **`auto` mode (full-auto):** Execute project creation, media/Veo/avatar population, AI voiceover & music insertion, timeline timing, visual verification, and MP4 export end-to-end without per-scene confirmation.

### Detecting Mode from the User's Prompt

- Automatically enable `auto` mode whenever the user's prompt signals unattended or batch execution in any language — for example: `"auto mode"`, `"full-auto"`, `"run unattended"`, `"without asking"`, `"don't ask for confirmation"`, or `"batch build all scenes"`.
- If the user does not specify a mode, use `checkpoint` mode by default and mention that they can switch to `auto` mode at any time (e.g., by replying `"switch to auto mode"`).

## 4. Hard Safety & Platform Boundaries (Both Modes)

Even in `auto` mode, always pause and hand control to the user when the browser encounters:

- **Google Sign-In / Workspace SSO:** Protected auth origins cannot be automated. Ask the user to sign in inside the browser window, then resume in the same open tab/session.
- **CAPTCHA / Anti-Bot Verification:** Never attempt to solve or bypass challenges. Pause and ask the user to complete verification.
- **Workspace Plan / Quota / Payment Walls (`PAYMENT_REQUIRED`):** Google Vids AI features (Veo, AI Avatars, Gemini) depend on the user's Google Workspace / AI plan tier. Pause and notify the user if a feature is gated by plan upgrade or daily quota.

## 5. Local File Staging Contract

- **Preferred cross-agent autonomous path:** Upload local files (product photos, logos, screen recordings, `agent-flow` hero clips) to Google Drive (via Drive CLI/plugin/MCP), then pick them inside Google Vids via **Assets → Drive & Photos** (cleanly bypasses Google Vids' native `showOpenFilePicker()` dialog across every agent runtime).
- **Antigravity (sandboxed `browser` subagent):** Copy each file to `<Artifact Directory Path>/browser_sandbox/uploads/<filename>` (single-segment filename) for `<input type="file">` surfaces, and `<Artifact Directory Path>/browser_sandbox/references/<filename>` for visual reference inspection.
- **Claude Code / Codex / Local MCP Browser:** Pass the absolute local file path directly when a standard file input is available, or use the Google Drive path above.
- **Downloaded exports (all agents):** Record the downloaded MP4 path and copy/organize final assets into the project's workspace output directory (e.g., `06_vids_production/exports/` or `06_flow_production/`) when requested.
