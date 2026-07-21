---
description: "[FILL IN: one-line summary of this project's conventions, e.g. 'Language/stack rules — conventions, patterns, style']"
globs: ["[FILL IN: file glob patterns this applies to, e.g. **/*.ts]"]
alwaysApply: false
---

# Project Rules — Antigravity / Gemini

See `AGENTS.md` in the project root for the complete reference.

## Identity

[FILL IN: same identity paragraph as `AGENTS.md`'s Identity section,
reworded to fit here.]

## Skill Check (Mandatory)

Before writing any non-trivial capability from scratch (git/GitHub
automation, web frontend, CI/CD, database access, etc.), invoke
`rad-skill-finder` first — even if confident about how to do it already.
Report what it found before writing the capability yourself. If nothing
matched: verify what you write by actually running it, and capture any
corrected/debugged pattern into this project's rules/reference docs.

## Working Directory

`src/` is the default location for AI-generated deliverables — not
`examples/` (reference material) or the project root.

## Proactive Quality Suggestions (Mandatory Closing Step)

Last step before ending any non-trivial response: state either (a) one
quality/UX improvement noticed but not asked for, one-line rationale, or
(b) that you checked and found nothing worth suggesting. One of the two
must appear — don't silently end without it. Don't apply the improvement
silently; user decides.

## Convention Summary

- [FILL IN: identifier casing/naming rules]
- [FILL IN: mandatory prefixes/suffixes, if any]
- [FILL IN: file/module naming pattern]
- [FILL IN: any structural conventions, e.g. component naming]

## Core Principles

1. **[FILL IN]** — [FILL IN]
2. **[FILL IN]** — [FILL IN]

## Clean Code

- [FILL IN: method/function length guideline]
- [FILL IN: naming guideline]
- [FILL IN: error handling guideline]

## Prohibitions

- ❌ [FILL IN]
- ❌ [FILL IN]

## Layered Architecture

```
[FILL IN: layer diagram, e.g. Presentation → Application → Domain ← Infrastructure]
```

## Frameworks

Consult specific skills for each framework/library:

- **[FILL IN: framework name]:** `.agents/skills/[FILL IN]/SKILL.md` — [FILL IN: one-line description]
