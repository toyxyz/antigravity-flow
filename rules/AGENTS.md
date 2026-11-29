# Google Flow Plugin Operating Rules

These rules apply whenever the user works with **Google Flow** (`https://flow.google.com`) using this plugin.

## 1. Browser Delegation, Entry URL & Session Reuse

- Always drive Google Flow through Antigravity's built-in `browser` subagent (`invoke_subagent` with `TypeName: "browser"`, `Model: "flash"` unless the user specifies another model). Do not use `curl`, Playwright scripts, or external browser launchers to access Flow.
- Always open **`https://flow.google.com/`** directly as the canonical entry URL. Avoid navigating through legacy redirect URLs such as `https://labs.google/fx/tools/flow`, which can trigger an unnecessary `accounts.google.com` SSO hop even when the user is already signed in.
- Within a Flow production session, reuse the same `browser` subagent via `send_message` using its `conversationId` so the open project tab and authenticated session stay intact. Do not kill an idle `browser` subagent between steps.
- Give the `browser` subagent **semantic UI goals** (visible labels, controls, visual verification criteria) rather than brittle CSS selectors, so workflows remain resilient across Flow UI updates.

## 2. Fast-Path Authentication Check (Signed-In Shortcut)

Before assuming the user needs to sign in, always verify whether an authenticated Flow session is already active:

- **Check the current tab first** (if already on `https://flow.google.com/...`); otherwise navigate directly to `https://flow.google.com/`.
- **Verify signed-in state using visual, DOM, and network signals together**:
  - **Above-the-fold visual & DOM signals**: Presence of the top-right `Account details` button (user profile avatar and optional plan badge such as `ULTRA`/`PRO`), the floating `+ New project` button, the `Sort projects` control, or existing `/project/<id>` project cards (`Open project`), with no `Sign in` button.
  - **URL & network signals**: Page remains on `https://flow.google.com/` (for example `/?pli=1` or `/project/...`) and Flow's frontend RPC (`POST https://flow.google.com/_/AiSandboxAngularFrontend/data/batchexecute`) returns HTTP `200`.
  - **Sandbox constraint**: Do not attempt to read `document.cookie`, `localStorage`, or `sessionStorage` via `page.evaluate`, as those APIs are blocked by the sandboxed browser runtime.
- **Shortcut**: As soon as the signed-in signals are confirmed, skip all authentication prompts and proceed directly to the user's task.
- Only pause with `LOGIN_REQUIRED` when opening `https://flow.google.com/` directly blocks on `accounts.google.com` or renders a logged-out page with a `Sign in` button.

## 3. The User Starts Each Flow Job

- **Prepare in the browser.** Open the requested project, write and enter prompts, upload and attach supported reference media, and set the requested model, resolution, aspect ratio, duration, and output count where available. Read the live credit cost when Flow displays it.
- **Leave execution to the user.** The user clicks the final control directly in the open Flow browser. This applies to `Start generation` for video, images, characters, and custom tools, generation for `Extend` or inline edits, actions that run a Flow tool, and exports that start a render, an upscale, or a paid job. It applies even when the displayed cost is zero. If an earlier control starts the job immediately, stop at that control.
- **Check what a control does before using it.** When it is unclear whether a control opens settings or starts a job, leave it for the user to click. If it opens settings, resume preparation in that tab.
- **Pass the boundary to the browser subagent.** In every delegated request that prepares or inspects a job, tell the subagent to leave all execution controls to the user. Do not launch jobs by clicking, pressing a submit shortcut, using an API, or delegating the action. Chat approval and storyboard metadata do not replace the user's browser click.
- **Hand off the prepared tab.** Keep the same tab open with the prompt, attachments, and settings in place. Tell the user which control to click and summarize the prepared settings, references, and live cost if shown. Ask the user to reply after clicking, then wait.
- **Resume from the observed state.** After the user starts the job, use the same tab to verify that it started or produced a new result. Then monitor or inspect the result and carry out requested scene assembly or direct downloads of existing media. Prepare each later shot, retry, or new processing job for its own user click.

## 4. Hard Safety & Platform Boundaries

Pause and hand control to the user when the `browser` subagent encounters:

- **Google Sign-In / Authentication**: Protected auth origins cannot be automated. Ask the user to sign in inside the browser pane, then resume the same `browser` subagent via `send_message`.
- **CAPTCHA / Anti-Bot Verification**: Never attempt to solve or bypass challenges. Pause and ask the user to complete verification.
- **Credit / Quota Exhaustion or Payment Pages (`PAYMENT_REQUIRED`)**: Pause and ask the user to top up or adjust the model tier (e.g., switch from Veo Quality to Veo Fast/Lite).

## 5. Local File Staging Contract

The `browser` subagent is sandboxed and cannot read arbitrary workspace paths directly:

- **For web uploads** (supported reference images, videos, audio, and start/end keyframes): Copy each file to `<Artifact Directory Path>/browser_sandbox/uploads/<filename>` (single-segment filename) and pass the bare `<filename>` to the `browser` subagent.
- **For visual reference inspection**: Copy reference images to `<Artifact Directory Path>/browser_sandbox/references/<filename>` and pass the full path.
- **For downloaded outputs**: Record the downloaded file paths returned by the `browser` subagent and copy/organize final assets into the user's workspace output directory when requested.
