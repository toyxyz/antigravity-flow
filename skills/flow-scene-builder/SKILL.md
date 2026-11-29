---
name: flow-scene-builder
description: >-
  Assemble, sequence, extend, edit, and export multi-shot videos inside Google Flow's
  Scenes view and Clip/Scene Editor (/project/<id>/edit/<clipId>) via Antigravity's
  built-in browser. Combine existing clips, extract frames, prepare extensions
  and inline edits for the user to start, or download the finished video.
---

# Flow Scene Builder (Scenes & Timeline Editor)

Operate Google Flow's **`Scenes`** view and **Clip/Scene Editor** (`/project/<projectId>/edit/<clipId>`) via Antigravity's built-in `browser` subagent to turn individual generated shots into a cohesive edited scene and download the final video.

> **UI calibration note**: Current Google Flow does not use a literal `"Scene Builder"` tab. Scenes are managed via the left sidebar **`Scenes`** view, top-right `+` -> **`New scene`**, clip card `More options` -> **`Add to scene`**, and clicking any clip/scene to enter the timeline editor (`/project/<projectId>/edit/<clipId>`).

## Prerequisites & Shared Rules

Follow `rules/AGENTS.md`:
- Reuse the active Flow `browser` subagent (`send_message`) so the project tab and generated clip library remain open.
- Create scenes, add or reorder existing clips, save frames, and directly download existing media as requested.
- Tell the browser subagent to leave controls that start extensions, inline edits, and new export processing for the user.

## Workflow

### Step 1: Confirm Timeline Order & Edit Operations

From `storyboard.md` or the user's request, identify:
- Ordered list of shots (`S01` -> `S02` -> ...) to include in the scene.
- Any clips that need AI **`Extend`** on the timeline, along with the continuation prompt.
- Any clips that need an in-place video edit (`"Describe how to edit this video..."` with `Omni 1.2 Flash` and optional `+` Ingredients).
- Any frame extractions needed for continuity (**`Save frame`** in the player controls).
- Desired export destination in the local workspace (e.g., `./outputs/final/<project-name>.mp4`).

### Step 2: Assemble Clips into a Scene

Instruct the `browser` subagent:
1. Inside the active Flow project:
   - Either hover each selected clip card in storyboard order -> click `More options` -> **`Add to scene`**, OR
   - Create a fresh scene via top-right `+` (`Add media menu`) -> **`New scene`** (or open an existing scene from the left sidebar **`Scenes`** tab), then add clips via the timeline's **`Add clip`** menu -> **`Add clip`**.
2. Click the scene / clip to open the **Clip/Scene Editor** (`/project/<projectId>/edit/<clipId>`).
3. Verify all intended clips appear on the timeline in the requested sequence (use `Zoom out` / `Zoom in` if needed to inspect the full timeline).

### Step 3: Extend, Edit, or Extract Frames

- **Save frame** (no credits): Scrub to the desired timestamp in the player and click **`Save frame`** to capture a clean keyframe asset for downstream `Frames` generation.
- **Extend**: Open the timeline **`Add clip`** menu. If **`Extend`** opens a composer, enter the continuation prompt and set the model there. If **`Extend`** starts generation immediately, leave that menu item for the user.
- **In-place video edit**: Enter the prompt in `"Describe how to edit this video..."`, attach requested Ingredients via `+`, and set `Select model family` where available. Leave **`Start generation`** for the user.
- For either generation job, keep the prepared controls visible and report the prompt, model, references, and live credit cost if shown. Tell the user which control to click in Flow. After the user starts the job, inspect the new segment or edit in the timeline.

### Step 4: Preview & Download Final Video

Instruct the `browser` subagent:
1. Use the player controls (`Play`, `Skip to previous clip`, `Skip to next clip`) to verify clip transitions and check for any error badges.
2. Locate **`Download media`** in the editor, or use **`Done editing scene`** / **`Done`** to reach the card's `More options` -> **`Download`** submenu (`270p Animated GIF`, `720p Original size`, `1080p Upscaled`, `4K Upscaled · 50 credits`). Project-wide export is available in `More options` -> **`Download project`**.
3. Select the requested option if it directly downloads existing media. If it starts a new render, upscale, or paid export, leave the final control visible for the user to click. The user selects **`4K Upscaled · 50 credits`** directly in Flow.
4. Track the download after it starts and return the downloaded file path.

### Step 5: Organize Local Output & Summarize

- Copy the downloaded final video from the browser download path into the user's requested workspace output directory (e.g., `./outputs/final/<title>.mp4`).
- Report:
  - Final local file path (clickable markdown link)
  - Included shots, extensions/edits performed, and scene URL
  - Any shots that were skipped or need manual fine-tuning in the browser pane.
