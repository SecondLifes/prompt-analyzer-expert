# Structure and Conventions — Prompt Analyzer Expert

## No Layered Architecture

This kit produces analysis reports and revised prompt/rule content, not
application code — no Domain/Application/Infrastructure/Presentation
split applies. The actual data flow:

```
src/                  ← input staging: drop a prompt/rule/skill to analyze here
└── analysis/         ← output: {ai_name}_v{n}.md per analysis run
    └── synthesis_{ai_name}_v{n}.md  ← consolidated multi-AI report, when applicable
```

## File/Module Naming

### Analysis Output

```
src/analysis/{ai_name}_v{n}.md
```

- `{ai_name}` — the reviewing AI's own identity, lowercase.
- `{n}` — version number starting at `v1`; increment on re-run, never
  overwrite a prior result.

### Rules and Skills

- `kebab-case.md` throughout — `.agents/rules/*.md`,
  `.agents/skills/*/SKILL.md`, `.agents/skills/*/references/*.md`.

## Component Naming

Not applicable — this kit has no component-based UI.

## File Sections (for a skill's `SKILL.md`)

Following this workspace's own progressive-disclosure convention:

```
---
name: <skill-name>
description: <one paragraph — what it does, when to use it>
---

# <Title>

<being-invoked-is-the-instruction paragraph, if applicable>

## When to Use
## Step-by-step protocol or Golden Rules
## references/ pointer table (if content is split across files)
```

A single-file `SKILL.md` exceeding 250-350 lines should be split into
`references/*.md`, same as `.agents/skills/rad-prompt-analyzer/` itself is.
