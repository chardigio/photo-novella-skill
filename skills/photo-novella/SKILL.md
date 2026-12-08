---
name: photo-novella
disable-model-invocation: true
description: Coaches the user through an AI-generated photo novella or comic book from scratch, from characters, sets, and a narrative arc to generated and iterated scenes. Use when the user wants to create a comic, graphic novel, photo novella, visual story, or sequence of illustrated scenes. Triggers on "novella", "comic", "graphic novel", "visual story", "photo story", "scene generation", or requests to create illustrated narratives.
---

# Photo Novella

All images come from the bundled script, which wraps Google's Gemini 3 Pro Image API. It reads the key from `--api-key` or `GEMINI_API_KEY`. Run it from the user's current directory so images land where they work.

```bash
uv run .claude/skills/photo-novella/scripts/generate_image.py \
  --prompt "..." --filename "PROJECT_DIR/scenes/scene_05_v1.png" \
  [--input-image path/to/input.png] [--resolution 1K|2K|4K]
```

Resolution: `1K` (default, about 1024px), `2K`, `4K`. With `--input-image` and no `--resolution`, the script uses the input's size.

Project layout:

```
project_dir/
  CONTEXT.md          # characters, sets, narrative arc: the source of truth
  base_assets/        # character sheets and backgrounds
  scenes/             # generated scenes
```

## 1. Story setup (before any scene)

Ask for each item that the user has not given.

1. **Characters**: name and role, a visual description detailed enough for consistency (hair, build, skin, clothes, marks), and a short "prompt keywords" phrase for every scene prompt. Generate a character sheet for each: prompt `Character sheet, multiple poses and expressions: DESCRIPTION`, file `base_assets/CHARACTER_v1.png`. Make 3 or more variants, let the user pick, and rename the winner without the suffix.
2. **Sets**: a description per location. Prompt `SET DESCRIPTION, no characters, establishing shot`, file `base_assets/LOCATION_v1.png`.
3. **Narrative arc**: a scene-by-scene outline, rough is fine.
4. **CONTEXT.md**: save all of it:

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
```

## 2. Scenes

1. Generate 3 or more variants, `scenes/scene_XX_v1.png`, `_v2`, `_v3`.
2. Read each image so the user can compare.
3. The user picks one. Delete the rest and rename the winner (`scene_05_v2.png` to `scene_05.png`).
4. Iterate with `--input-image scenes/scene_XX.png` to fix text, add characters, or tweak; write to `scene_XX_edited.png`.

For many scenes, launch one background agent per scene; the user reviews when all finish.

## Prompt rules

- The model has no memory between calls: paste each character's prompt keywords from CONTEXT.md into every prompt.
- Pass the character sheet as `--input-image` when a character appears, for better consistency.
- When you edit, say what to keep and what to change.
- The model can add speech bubbles with wrong names or dialogue. Review every image.
- Be specific about poses, expressions, clothes, and positions.
