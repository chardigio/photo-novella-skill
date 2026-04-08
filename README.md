# Photo Novella Skill

A Claude Code plugin that coaches you through creating AI-generated photo novellas and comic books from scratch — from character design and world-building through final scene assembly.

## Install

### As a Claude Code plugin (recommended)

```bash
claude plugin install photo-novella --source github:chardigio/photo-novella-skill
```

### Manual install

Copy the skill to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/photo-novella
curl -sL https://raw.githubusercontent.com/chardigio/photo-novella-skill/main/skills/photo-novella/SKILL.md \
  -o ~/.claude/skills/photo-novella/SKILL.md
```

## What It Does

This skill guides a structured creative workflow for building visual stories:

- **Character design** — Define characters with visual descriptions and generate multi-pose reference sheets for consistency
- **World-building** — Generate establishing shots for each location in your story
- **Narrative planning** — Outline your scene-by-scene story arc
- **Scene generation** — Generate variants, pick favorites, and iterate with editing tools
- **Batch generation** — Launch parallel agents for bulk scene production

## Image Generation Dependency

This skill calls an image generation script (`nano-banana-pro`) that wraps Google's Gemini 3 Pro Image API. If you don't already have the `nano-banana-pro` skill installed, you'll need to set one up:

1. **Install the nano-banana-pro skill** — available on [SkillsMP](https://skillsmp.com/skills/intellectronica-agent-skills-plugins-nano-banana-pro-skills-skill-md):
   ```bash
   claude install-skill https://github.com/intellectronica/agent-skills-plugins/blob/main/nano-banana-pro/skills/skill.md
   ```
2. **Get a Google Gemini API key** — the skill uses the Gemini 3 Pro Image model for text-to-image and image-to-image generation.

Without an image generation skill, the photo-novella skill can still help you plan characters, sets, and narrative arcs — but won't be able to generate the actual images.

## Example Uses

- "Create a 6-page photo novella about a detective in 1940s LA"
- "Make a comic book with two characters exploring a space station"
- "Generate character sheets for my graphic novel"
- "Help me plan and illustrate a visual story"

## License

MIT
