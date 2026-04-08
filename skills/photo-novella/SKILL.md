---
name: photo-novella
disable-model-invocation: true
description: Coach the user through creating an AI-generated photo novella or comic book from scratch. Guides through defining characters, sets/backgrounds, narrative arc, and then generating and iterating on scenes. Use when the user wants to create a comic, graphic novel, photo novella, visual story, or sequence of illustrated scenes. Triggers on "novella", "comic", "graphic novel", "visual story", "photo story", "scene generation", or requests to create illustrated narratives.
---

# Photo Novella Scene Generation

Guide users through creating an AI-generated comic book / photo novella from concept to finished scenes.

## Phase 1: Story Setup

Before generating any scenes, establish these foundations with the user. Ask about each if not provided.

### 1. Characters

For each character, collect:
- **Name** and role (protagonist, sidekick, antagonist, etc.)
- **Visual description** — detailed enough for consistent generation (hair, build, skin, clothing, distinguishing features)
- **Prompt keywords** — a condensed phrase to paste into every scene prompt for consistency

Generate a **character sheet** (multi-pose reference) for each character as a base asset:

```bash
uv run .claude/skills/photo-novella/scripts/generate_image.py \
  --prompt "Character sheet, multiple poses and expressions: DESCRIPTION" \
  --filename "PROJECT_DIR/base_assets/CHARACTER_v1.png"
```

Generate 3+ variants, let user pick the best, rename to drop suffix.

### 2. Sets / Backgrounds

For each location in the story, collect a description and generate a background:

```bash
uv run .claude/skills/photo-novella/scripts/generate_image.py \
  --prompt "SET DESCRIPTION, no characters, establishing shot" \
  --filename "PROJECT_DIR/base_assets/LOCATION_v1.png"
```

### 3. Narrative Arc

Ask the user for a scene-by-scene outline (or help them create one). Even a rough list like:
- Scene 1: Character A arrives at the cafe
- Scene 2: Character A meets Character B
- ...

### 4. Create CONTEXT.md

Save all the above into a `CONTEXT.md` file in the project directory. This becomes the source of truth for the story. Structure:

```markdown
# [Story Title]
## Characters
### Name (role)
- **Asset**: `base_assets/name_v1.png`
- **Description**: ...
- **Prompt keywords**: "..."
## Sets / Backgrounds
| Asset | Description |
|-------|-------------|
| `base_assets/location.png` | ... |
## Narrative Arc
1. Scene 01: ...
2. Scene 02: ...
```

## Phase 2: Scene Generation

### Single Scene Workflow

1. **Generate 3+ variants** with suffix `_v1.png`, `_v2.png`, `_v3.png`:
   ```bash
   uv run .claude/skills/photo-novella/scripts/generate_image.py \
     --prompt "SCENE DESCRIPTION with CHARACTER PROMPT KEYWORDS" \
     --filename "PROJECT_DIR/scenes/scene_XX_vN.png"
   ```
2. **Show all variants** — read each image so the user can compare
3. **User picks favorite** — delete the rest, rename winner (e.g. `scene_05_v2.png` → `scene_05.png`)
4. **Iterate** — use `--input-image` to fix text, add characters, or tweak:
   ```bash
   uv run .claude/skills/photo-novella/scripts/generate_image.py \
     --prompt "EDITING INSTRUCTIONS" \
     --filename "PROJECT_DIR/scenes/scene_XX_edited.png" \
     --input-image "PROJECT_DIR/scenes/scene_XX.png"
   ```

### Batch Generation (Multiple Scenes)

Launch parallel background agents (one per scene) for bulk generation:

```
Agent tool: run_in_background: true
Each agent generates its scene variant(s) independently
```

User reviews all results after agents complete.

## Prompt Tips

1. **Repeat full character descriptions in every prompt** — the model has no memory across generations. Always paste the prompt keywords from CONTEXT.md.
2. **Use `--input-image` with character sheets** for better consistency when a character appears.
3. **Describe what to keep AND change** when editing existing images.
4. **The model may add speech bubbles** with wrong names or unexpected dialogue. Always review.
5. **Be very specific** about poses, expressions, clothing, and spatial arrangement.
6. Resolution: `--resolution 1K` (default), `2K`, or `4K`.

## Directory Structure

```
project_dir/
  CONTEXT.md          # Characters, sets, narrative arc
  base_assets/        # Character sheets and background images
  scenes/             # Generated scene images
```

## Image Generation Reference

The bundled script at `.claude/skills/photo-novella/scripts/generate_image.py` wraps Google's Gemini 3 Pro Image API.

### API Key

The script checks for an API key in this order:
1. `--api-key` argument
2. `GEMINI_API_KEY` environment variable

### Resolution Options

- **1K** (default) — ~1024px
- **2K** — ~2048px
- **4K** — ~4096px

When editing an existing image, the script auto-detects resolution from the input image dimensions if `--resolution` is not explicitly set.

### Filename Convention

Use the pattern: `{timestamp}-{descriptive-name}.png` where timestamp is `yyyy-mm-dd-hh-mm-ss`.

### Editing Existing Images

Use `--input-image` to modify an existing image:
```bash
uv run .claude/skills/photo-novella/scripts/generate_image.py \
  --prompt "editing instructions" \
  --filename "output.png" \
  --input-image "path/to/input.png"
```

Always run from the user's current working directory so images are saved where the user is working.
