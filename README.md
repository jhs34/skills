# skills

Personal agent rules and skills repository.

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