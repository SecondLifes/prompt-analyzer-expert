# GitHub Copilot — Instructions for [Project Name]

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

## Context

This is a **[FILL IN: language/stack]** project that follows [FILL IN: e.g. SOLID principles, clean code, official style guide]. See `AGENTS.md` in the project root for the complete convention reference.

## General Guidelines

1. **Always generate code in [FILL IN: language]** unless explicitly requested in another language.
2. **[FILL IN: casing rule]** for all identifiers.
3. **Respect [FILL IN: naming convention/prefixes]**.
4. **Prefer interfaces/abstractions** over concrete implementations for dependencies.
5. **Use constructor injection** for dependency injection.
6. **[FILL IN: any architecture rule, e.g. never put business logic in UI event handlers]**.

## Code Style

### Indentation and Formatting
- Indentation: **[FILL IN]**
- [FILL IN: brace/block style rules]
- Limit of **[FILL IN]** characters per line

### File/Module Sections
Order file sections according to:
```
[FILL IN: canonical file skeleton for this language]
```

### Variable Declaration
```
[FILL IN: example of preferred variable declaration style]
```

## Error Handling

- Use **specific exceptions/errors** (create error types per domain)
- **Guard clauses** at the beginning of the function instead of deep nesting
- **[FILL IN: resource cleanup rule]**
- Catch broad/generic exceptions only for actual error handling, never for control flow

## Documentation

- Generate **[FILL IN: doc-comment format]** for public functions/methods
- Comments in **[FILL IN: language, if a non-English comment convention applies]**
- Do not comment self-explanatory code

## Design Patterns

When creating new features, follow the layered architecture:
- **Domain:** Entities, Value Objects, Interfaces
- **Application:** Services, Use Cases, DTOs
- **Infrastructure:** Repositories, external APIs
- **Presentation:** [FILL IN: UI layer]

## What NOT to generate

- ❌ [FILL IN: this stack's #1 anti-pattern]
- ❌ Do not create global variables
- ❌ Don't use magic numbers — declare constants
- ❌ Don't do generic/broad exception catches without handling
- ❌ Don't mix UI logic with business logic
- ❌ Do not create functions/methods with more than [FILL IN] lines
- ❌ [FILL IN: resource-leak anti-pattern for this stack]

## Frameworks

See `AGENTS.md` for framework-specific sections (connection setup,
conventions, anti-patterns) — the rules are identical regardless of which
AI tool is generating the code, so they are not repeated here.

---

## 🛑 [FILL IN: this stack's single most important safety rule category]

See `AGENTS.md` for the full rule set. Restated because it is mandatory
on every generation: [FILL IN: the golden rule, stated in one sentence].

---

## 🚫 Context Scope for Copilot

### Recommended Context (always relevant)

- `AGENTS.md`, `README.md`, `.github/copilot-instructions.md`
- `.claude/rules/**/*.md`, `.agents/skills/**/SKILL.md`
- `src/**/*`, `examples/**/*`, `docs/**/*.md`

### Excludes (never useful as context)

- Build artifacts: [FILL IN: this stack's compiled/output file extensions]
- IDE temporaries: [FILL IN]
- Output dirs: [FILL IN]
- Secrets and noise: `*.key`, `*.pfx`, `.env`, `*.log`, `*.bak`

> Full strategy: `docs/ai-ignore-strategy.md`. Patterns enforced via `.gitignore`, `.cursorignore` and `.vscode/settings.json`.
