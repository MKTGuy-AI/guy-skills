# Contributing to Guy Skills

## Adding a skill

1. Create a new folder: `your-skill-name/`
2. Add a `SKILL.md` at the root of the folder — this is the main skill file the agent loads
3. Optionally add a `references/` subfolder with supporting data, benchmarks, or templates
4. Update `README.md` with a one-line description in the appropriate category

## Skill structure

```
your-skill-name/
├── SKILL.md          # Required — the skill definition
└── references/       # Optional — supporting data files
    └── example.md
```

## SKILL.md format

Keep it focused. A good skill:
- Has a clear one-line description of what it does
- Encodes specific frameworks, benchmarks, or methodologies (not generic advice)
- References supporting files from `references/` when needed
- Is standalone — doesn't require other skills to function

## What belongs here

Generic operational skills that any B2B agent or team can use. Client-specific work, proprietary frameworks, and credentials stay out of this repo.

## Pull requests

Open a PR with your skill folder. Keep the commit message clear: `add: <skill-name> — <one-line description>`.
