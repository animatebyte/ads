# Agent Flow (`agent-flow`) Operating Rules

These rules apply whenever an agent works with **Google Flow** (`https://flow.google.com`) using `agent-flow`. They are designed to work cleanly in **Antigravity**, **Claude Code**, **OpenAI Codex**, and other browser-capable agents.

## 1. Cross-Agent Browser Delegation, Entry URL & Session Reuse

- **Use your host agent's active browser automation tool** to drive Google Flow (never use raw `curl` or unauthenticated scraping scripts):
  - **Antigravity:** Delegate to the built-in `browser` subagent (`invoke_subagent` with `TypeName: "browser"`, `Model: "flash"` unless the user specifies another model) and reuse the same subagent via `send_message` using its `conversationId`. Do not kill an idle `browser` subagent between steps.
  - **Claude Code / Codex / Cursor / Other Agents:** Use the connected interactive browser tool (`chrome-devtools-mcp`, `@playwright/mcp`, or native browser automation) attached to an authenticated Chrome profile, keeping the same page/tab open across steps.
- Always open **`https://flow.google.com/`** directly as the canonical entry URL. Avoid navigating through legacy redirect URLs such as `https://labs.google/fx/tools/flow`, which can trigger an unnecessary `accounts.google.com` SSO hop even when the user is already signed in.
- Drive UI interactions with **semantic UI goals** (visible labels, controls, visual verification criteria) rather than brittle CSS selectors, so workflows remain resilient across Flow UI updates.

## 2. Fast-Path Authentication Check (Signed-In Shortcut)

Before assuming the user needs to sign in, always verify whether an authenticated Flow session is already active:

- **Check the current tab first** (if already on `https://flow.google.com/...`); otherwise navigate directly to `https://flow.google.com/`.
- **Verify signed-in state using visual, DOM, and network signals together**:
  - **Above-the-fold visual & DOM signals**: Presence of the top-right `Account details` button (user profile avatar and optional plan badge such as `ULTRA`/`PRO`), the floating `+ New project` button, the `Sort projects` control, or existing `/project/<id>` project cards (`Open project`), with no `Sign in` button.
  - **URL & network signals**: Page remains on `https://flow.google.com/` (for example `/?pli=1` or `/project/...`) and Flow's frontend RPC (`POST https://flow.google.com/_/AiSandboxAngularFrontend/data/batchexecute`) returns HTTP `200`.
  - **Sandbox constraint**: Do not attempt to read `document.cookie`, `localStorage`, or `sessionStorage` via `page.evaluate`, as those APIs may be blocked by sandboxed browser runtimes.
- **Shortcut**: As soon as the signed-in signals are confirmed, skip all authentication prompts and proceed directly to the user's task.
- Only pause with `LOGIN_REQUIRED` when opening `https://flow.google.com/` directly blocks on `accounts.google.com` or renders a logged-out page with a `Sign in` button.

## 3. Autonomy Mode (Checkpoint vs. Full-Auto)

Two execution modes govern credit-consuming actions (generating images/Ingredients when credits > 0, generating video shots, extending clips, inline video edits, and `4K Upscaled · 50 credits` downloads):

- **`checkpoint` mode (default)**: Prepare prompts, stage assets, open the Flow project, and configure parameters automatically (reading the live `Generating will use <N> credits` indicator when shown), then **pause and ask the user to confirm** before clicking `Start generation` or triggering a paid `4K Upscaled` export.
- **`auto` mode (full-auto)**: Execute preparation, Ingredient/Character creation, multi-shot generation, visual verification, Scene assembly, and downloads end-to-end without per-shot confirmation.

### Detecting Mode from the User's Prompt

- Automatically enable `auto` mode whenever the user's prompt signals unattended or batch execution in any language — for example: `"auto mode"`, `"full-auto"`, `"run unattended"`, `"without asking"`, `"don't ask for confirmation"`, or `"batch generate all"`.
- If the user does not specify a mode, use `checkpoint` mode by default and mention that they can switch to `auto` mode at any time (e.g., by replying `"switch to auto mode"`).

## 4. Hard Safety & Platform Boundaries (Both Modes)

Even in `auto` mode, always pause and hand control to the user when the browser encounters:

- **Google Sign-In / Authentication**: Protected auth origins cannot be automated. Ask the user to sign in inside the browser window, then resume in the same open tab/session.
- **CAPTCHA / Anti-Bot Verification**: Never attempt to solve or bypass challenges. Pause and ask the user to complete verification.
- **Credit / Quota Exhaustion or Payment Pages (`PAYMENT_REQUIRED`)**: Pause and ask the user to top up or adjust the model tier (e.g., switch from Veo Quality to Veo Fast/Lite).

## 5. Local File Staging Contract

- **Antigravity (sandboxed `browser` subagent):**
  - **Web uploads** (Ingredients images, start/end keyframes): Copy each file to `<Artifact Directory Path>/browser_sandbox/uploads/<filename>` (single-segment filename) and pass the bare `<filename>` to the `browser` subagent.
  - **Visual reference inspection**: Copy reference images to `<Artifact Directory Path>/browser_sandbox/references/<filename>` and pass the full path.
- **Claude Code / Codex / Local MCP Browser:** Pass the absolute local file path directly to the browser tool's file-upload action (no sandbox copy needed).
- **Downloaded outputs (all agents):** Record every downloaded file path and copy/organize final assets into the project's workspace output directory when requested.
