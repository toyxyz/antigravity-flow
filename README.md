# Antigravity Flow (`antigravity-flow`)

An Antigravity plugin for **Google Flow** ([flow.google.com](https://flow.google.com)) that prepares filmmaking and creative-tool workflows in Antigravity's built-in browser. You start each Flow job directly in the browser. The plugin requires no external MCP server or local Playwright daemon.

This fork is based on [WeZZard's Antigravity Flow](https://github.com/WeZZard/antigravity-flow).

## Installation

### From GitHub (Recommended)

```bash
agy plugin install https://github.com/toyxyz/antigravity-flow
```

### Local Development (Symlink)

```bash
git clone https://github.com/toyxyz/antigravity-flow.git
ln -s "$(pwd)/antigravity-flow" ~/.gemini/config/plugins/antigravity-flow
```

Validate the plugin manifest and structure locally:

```bash
agy plugin validate . --strict
```

Then manage or toggle the plugin on Antigravity's Customizations page.

## Included Customizations

### Rules (`rules/AGENTS.md`)
Always-on operating contract when the plugin is enabled:
- Opens `https://flow.google.com/` directly and delegates Flow setup and inspection to Antigravity's built-in `browser` subagent (`Model: "flash"`), reusing the same tab and session via `send_message`.
- Runs a **Fast-Path Authentication Check** using above-the-fold visual, DOM (`Account details`, `+ New project`, `/project/<id>`), and network (`batchexecute` HTTP `200`) signals to skip unnecessary sign-in prompts when already signed in.
- Reads the live `Generating will use <N> credits` indicator when available and leaves execution controls for the user to click.
- Enforces hard safety pauses for Google sign-in, CAPTCHA, and quota/payment walls.
- Standardizes local file staging for uploads (`browser_sandbox/uploads/`) and visual references (`browser_sandbox/references/`).

### Skills (`skills/`)
1. **`flow-director`** — Turn a story idea, brief, or script into a structured `storyboard.md` with consistent Characters/Ingredients, cinematic prompts (with in-prompt camera choreography), native audio cues, and Flow model choices (`Omni 1.2 Flash`, `Veo 3.1`, `Nano Banana 2.1`; includes `references/veo-prompt-guide.md`).
2. **`flow-ingredients`** — Create or open a Flow project, organize Collections, upload supported reference media (`Upload` / `Upload media`), and prepare Characters or reusable Image Ingredients in Manual Mode (`Flow Agent` OFF).
3. **`flow-generate`** — Set up `Video` -> `Ingredients` or `Video` -> `Frames` shots with prompts, references, model, resolution, duration, and output count. Inspect and download results after the user starts each shot.
4. **`flow-scene-builder`** — Sequence existing clips in `Scenes` and the Clip/Scene Editor, extract keyframes (`Save frame`), prepare `Extend` or inline edits, and download finished media.
5. **`flow-tools`** — Find tools in `Explore tools` (`My Tools`, `Community`, and `Templates`), fill their inputs, and prepare custom prompts in `Create tool`.
6. **`flow-sync`** *(manual-only, `disable-model-invocation: true`)* — Explicitly triggered by the user (e.g., `/flow-sync`) to run a strictly read-only, zero-credit live audit of `https://flow.google.com` across 7 canonical surfaces (including `/changelogs`, model pickers, Characters, Scenes/Editor, Download tiers, and Tools; tracked in `references/audit-checklist.md`), diff against this plugin, add newly launched features, fix UI drift, and prune deprecated or removed capabilities.

## Starting a Flow Job

1. The agent writes the prompt, uploads and attaches supported references, and configures the model, resolution, and other requested settings. It leaves the prepared tab open and reports the credit cost if Flow displays it.
2. You click `Start generation` or the equivalent **in the Flow browser**. The same rule applies to tool runs, clip extensions, inline edits, and exports that start a render, an upscale, or a paid job. Free jobs also require your click. Chat approval does not start a job.
3. After you click, the agent can check the result, assemble existing clips, or download finished media when requested. Each new shot or retry needs its own browser click.
