---
name: flow-tools
description: >-
  Discover and configure Google Flow's Tools (/project/<id>/tools) and prepare
  custom tool prompts in Create tool (/project/<id>/create-tool) via Antigravity's
  built-in browser. Use for visual effects, posters, clip resizing or stitching,
  camera angle exploration, and custom creative tools. The user starts tool runs
  and tool generation in Flow.
---

# Flow Tools (Explore Tools & Create Custom Tools)

Operate Google Flow's **`Explore tools`** ecosystem (`/project/<projectId>/tools`) and **`Create tool`** builder (`/project/<projectId>/create-tool`) via Antigravity's built-in `browser` subagent.

## Prerequisites & Shared Rules

Follow `rules/AGENTS.md`:
- Reuse the active Flow `browser` subagent (`send_message`) whenever one is open; otherwise open `https://flow.google.com/` directly (`Model: "flash"`) and run the Fast-Path Authentication Check.
- Tell the browser subagent to leave the final tool run or creation action for the user, even if Flow shows zero credits.

## Workflow A: Run an Existing Flow Tool (`Explore tools`)

### Step 1: Select the Right Tool

Consult [Flow Tools Catalog](./references/tools-catalog.md) to match the user's goal to the right tab and tool name:
- **`Templates`** (34 curated tools across `Image`, `Video`, `Prompting`, and `Experimental`) — e.g., `Shot Explorer`, `Mask Magic`, `Transition Machine`, `Stringout Creator`, `Video Resizer`, `Type Overlays`, `Storyboard Studio`, `Whisk`.
- **`Community`** (`Spotlight creatives` + community gallery) — e.g., `Character Poster`, `Character Arc`, `Pixel Machine`, `Lucid Glass`, `Pocket Studio`, `CaptionCast`, `ThumbnailForge`.
- **`My Tools`** — previously created custom tools (`My creations`).

### Step 2: Stage Local Media (If Needed)

If the tool requires uploading a local image or video:
1. Copy the file to `<Artifact Directory Path>/browser_sandbox/uploads/<filename>` (single-segment filename).
2. Pass only the bare `<filename>` to the `browser` subagent.

### Step 3: Open, Configure, and Hand Off the Tool

Instruct the `browser` subagent:
1. Inside the active Flow project, click **`Tools`** in the left sidebar (navigates to `/project/<projectId>/tools`).
2. Select the target tab (`My Tools`, `Community`, or `Templates`) in the top radio group.
3. Locate and open the requested tool card if opening it only shows its configuration. If that action starts a run, leave it for the user.
4. Upload staged media (or select existing project assets) and configure the tool's controls. If a control immediately starts the tool, leave it for the user.
5. Report the prepared inputs, settings, and live credit cost if shown. Keep the tool visible and tell the user to click its **`Run`**, **`Apply`**, or equivalent execution control in Flow.
6. After the user starts the tool, verify the output visually. Save it to the project or download existing media if requested.

## Workflow B: Build a Custom Tool (`Create tool`)

Google Flow lets users generate custom interactive creative mini-apps from a plain-English description at zero credit cost (`"Creating tools does not currently cost credits."`).

### Step 1: Draft the Tool Specification

Before opening `Create tool`, clarify or draft a crisp specification covering:
- **Input / Drop zone**: What media or prompt inputs the tool accepts (e.g., video upload, image upload, microphone voice-over, text fields).
- **Interactive controls**: Sliders, preset buttons, style selectors, or sidebar parameters.
- **Output & export**: Preview player/canvas and save/download behavior.

### Step 2: Prepare the Tool Prompt in Browser

Instruct the `browser` subagent:
1. Click **`Create tool`** in the left sidebar (or **`Create New`** under `My Tools`), opening `/project/<projectId>/create-tool` (`New tool`).
2. Choose a starter preset if it only fills the prompt (`Voice over`, `Time stretcher`, `Style morph`), or enter the custom specification in the bottom prompt box. Leave any preset that submits immediately for the user.
3. Keep the prepared prompt visible and tell the user to click **`Start generation`** in Flow. Report the displayed credit cost if shown.
4. After the user starts generation, inspect the new tool UI and report any missing controls or layout issues. Prepare iterations or subsequent tool runs for their own user click.
