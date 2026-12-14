# skills

Personal agent rules and skills repository.

## Installation

Install skills from this repository using the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
# Interactive install into the current project
npx skills add jhs34/skills

# Install globally (available across all projects)
npx skills add jhs34/skills -g

# List available skills without installing
npx skills add jhs34/skills --list

# Install a specific skill
npx skills add jhs34/skills --skill <skill-name>

# Target a specific agent (e.g. antigravity, claude-code, codex, cursor)
npx skills add jhs34/skills -a antigravity

# Install all skills without prompts
npx skills add jhs34/skills --all
```

Update or remove installed skills:

```bash
npx skills update
npx skills remove
```

## Structure

```text
.
├── AGENTS.md                 # Default toolbox & agent guidance
├── .agents/skills.json       # Registers skills/ for Antigravity discovery
└── skills/
    └── <skill-name>/
        └── SKILL.md          # Required: YAML frontmatter (name, description) + instructions
```

## Adding a Skill

Create `skills/<skill-name>/SKILL.md` (uppercase `SKILL.md`):

```markdown
---
name: my-skill-name
description: What this skill does and when to use it.
---

# My Skill Name

Instructions here.
```