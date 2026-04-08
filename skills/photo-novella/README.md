# Photo Novella Skill

A Claude Code skill that coaches users through creating AI-generated photo novellas and comic books from scratch — from character design and world-building through final scene assembly.

## What It Does

This skill guides a structured creative workflow:

1. **Story Setup** — Define characters (with visual descriptions and prompt keywords), sets/backgrounds, and a narrative arc
2. **Character Sheets** — Generate multi-pose reference images for consistent character portrayal
3. **Scene Generation** — Generate scene variants, iterate with editing, and assemble the final novella

## Image Generation Dependency

This skill calls the `nano-banana-pro` skill for image generation (Google Gemini 3 Pro Image API). Users who install this skill standalone will need to also install `nano-banana-pro` from [SkillsMP](https://skillsmp.com/skills/intellectronica-agent-skills-plugins-nano-banana-pro-skills-skill-md):

```bash
claude install-skill https://github.com/intellectronica/agent-skills-plugins/blob/main/nano-banana-pro/skills/skill.md
```

The skill can still help with story planning (characters, sets, narrative arcs) without image generation — but won't be able to produce the actual images.

## Directory Structure

Each novella project creates:

```
project_dir/
  CONTEXT.md          # Characters, sets, narrative arc (source of truth)
  base_assets/        # Character sheets and background images
  scenes/             # Generated scene images
```

## Prompt Tips

- Repeat full character descriptions in every prompt — the model has no memory across generations
- Use `--input-image` with character sheets for better consistency
- Describe what to keep AND change when editing existing images
- The model may add speech bubbles with wrong text — always review
