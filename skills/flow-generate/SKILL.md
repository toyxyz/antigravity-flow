---
name: flow-generate
description: >-
  Prepare video shots in Google Flow (Video -> Ingredients or Video -> Frames)
  via Antigravity's built-in browser. Enter prompts, upload and attach references,
  select models and resolution, and check the live credit cost. The user starts
  each shot in the browser. Inspect and download completed clips on request.
---

# Flow Generate (Shot Generation & Iteration)

Use Antigravity's built-in `browser` subagent to prepare individual shots or walk through the shot list in `storyboard.md`. The user starts each shot in Google Flow (`https://flow.google.com`).

## Prerequisites & Shared Rules

Follow `rules/AGENTS.md`:
- Reuse the active Flow `browser` subagent (`send_message`) whenever one is already open; otherwise invoke a new `browser` subagent (`Model: "flash"`) directly at `https://flow.google.com/` and apply the Fast-Path Authentication Check before pausing for login.
- Include the user-click boundary in the instructions sent to the browser subagent.
- Always pause for Google sign-in, CAPTCHA, or credit/payment blocks (`PAYMENT_REQUIRED`).

## Workflow

### Step 1: Resolve Shot Specifications

Determine what is being generated:
- **Single shot**: Prompt (including explicit camera direction and audio cues, since Flow has no separate Camera Control menu), Video type (`Ingredients` for Text-to-Video / Ingredients-to-Video, or `Frames` for Start/End keyframe animation), Ingredients (`@handles`), keyframes (if any), aspect ratio (`16:9` or `9:16`), model (`Omni 1.2 Flash`, `Veo 3.1 - Lite [Lower Priority]`, `Veo 3.1 - Lite`, etc.), resolution (`360p` / `720p` for Omni), duration (`4s` / `6s` / `8s` / `10s`), and output count (`x1`–`x4`).
- **Multiple shots from `storyboard.md`**: Read the shot list (`S01..Sn`) and prepare one pending shot at a time in the composer.

### Step 2: Stage Local References

For local `Start` or `End` keyframes or other references supported by the selected model and video type:
1. Copy each image, video, or other supported media file to `<Artifact Directory Path>/browser_sandbox/uploads/<filename>` (single-segment filename).
2. Pass only the bare `<filename>` to the `browser` subagent.

### Step 3: Fill the Composer and Check the Credit Cost

Instruct the `browser` subagent to prepare the composer and leave **`Start generation`** for the user:
1. Ensure the target Flow project is open.
2. **Switch to Manual Mode**: Verify the bottom composer's **`Flow Agent` toggle is OFF** (`aria-pressed="false"`), so direct generation controls are visible.
3. Click **`Settings trigger`** and configure:
   - **`Mode`**: `Video`
   - **`Video type`**:
     - `Ingredients` (for pure Text-to-Video with nothing attached, or Ingredients-to-Video using `+` `Add ingredients to the prompt box` / typing `@` -> filter tabs `All` / `Images` / `Videos` / `Voices` / `Characters` / `Avatars` / `Uploads` -> `Add to prompt`)
     - `Frames` (exposes `Start`, `Swap first and last frames`, and `End` slots in the prompt bar to upload or pick keyframes)
   - **Aspect ratio**: `16:9` or `9:16`
   - **Model (`Select model family`)**: e.g., `Omni 1.2 Flash`, `Veo 3.1 - Lite [Lower Priority]` (0 credits on ULTRA), `Veo 3.1 - Lite`, or another requested model
   - **Resolution & Length / Duration**: e.g., `360p` or `720p` and `Length` slider for `Omni 1.2 Flash`, or `4s` / `6s` / `8s` for `Veo 3.1`
   - **Output count**: `x1`, `x2`, `x3`, or `x4`
4. Upload and attach the needed Ingredients (`+` -> `Upload media` or `Add to prompt`, or an `@` mention) or fill the `Start` and `End` slots as required in `Frames` mode.
5. Enter the shot prompt into `"What do you want to create?"`. Verify the selections and attached references, then read **`Generating will use <N> credits`** from the Settings popover if shown.

### Step 4: Hand Off the Prepared Shot

Leave the prepared composer visible in the same tab. Report the shot ID, prompt summary, selected model and settings, attached references, and the live credit cost if shown. Tell the user to click **`Start generation`** (the arrow button) in the Flow browser. Wait for that click before continuing.

### Step 5: Verify the User-Started Job

After the user clicks, verify in the same tab that a new generation is in progress or that new video cards have appeared under `All media` / `Videos`. Monitor the job and report any error, policy block, or credit issue. If a retry is needed, prepare it for a fresh user click.

### Step 6: Inspect, Iterate, or Download

- **Visual verification**: Ask the `browser` subagent to inspect the rendered video card thumbnails/playback and report any obvious defects (broken anatomy, wrong Ingredient identity, cut-off framing, policy refusal).
- **Card actions available**: Hover for `Favorite`, `Reuse prompt`, or `More options` (`Add to scene`, `Add to prompt`, `Download`, `Rename`, `Copy`, `Share`, `Publish to YouTube`, `Set project cover`, `Flag output`, `Move to trash`).
- **Download submenu (`More options` -> `Download`)**: Clicking/hovering `Download` opens a 4-option format/resolution submenu:
  - `270p Animated GIF` (0 credits)
  - `720p Original size` (0 credits)
  - `1080p Upscaled` (the user selects it if it starts a new upscale)
  - `4K Upscaled · 50 credits` (the user selects this directly in Flow)
- Report the generated takes. Carry out requested organization or direct downloads of existing media. `Reuse prompt` can prepare a new take for the user to start.

### Step 7: Sync Outputs & Status

- Update shot status (e.g., `generated`, `favorited`, `added-to-scene`, `downloaded`) in `storyboard.md` if present.
- If clips were downloaded, copy/organize them into the requested local output directory (e.g., `./outputs/shots/S01.mp4`) with clean shot-numbered filenames.
- Prepare the next requested shot and hand it off for its own click.
- Hand off to `flow-scene-builder` if the user wants to sequence, extend, edit, and export the final film.
