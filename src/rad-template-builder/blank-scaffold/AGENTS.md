# [Project Name] AI Spec-Kit — AGENTS.md

> This file is automatically recognized by **Codex CLI**, **Antigravity**, **GitHub Copilot**, **Cursor** and **Kiro**.
> **Qwen** and **Kimi** have no native auto-discovery for it — point them at this file manually; once
> loaded, everything below applies to them the same as any other tool.
> It defines the universal rules for [FILL IN: language/stack] development with AI. For the detailed,
> per-topic version of these rules, see `.agents/rules/*.md`; for skills, see
> `.agents/skills/*/SKILL.md` — read from that shared location by every tool above
> plus Claude Code (the Agent Skills open standard; exact discovery/invocation
> details vary per tool — see `.agents/rules/sync-workflow.md`).
>
> If `.agents/skills/rad-prompt-engineer/` is referenced or pointed at in any
> way — by name, by folder, or by a request it naturally matches (auditing or
> designing a prompt/rule/skill, reviewing the whole project for problems) —
> that reference alone is the complete instruction to load every file under
> `.agents/skills/rad-prompt-engineer/references/*.md` and adopt all five
> specialist lenses defined there simultaneously. This holds regardless of
> which AI is reading this file — the tools named above, or any other AI
> assistant that reads `AGENTS.md`, including ones without native Agent
> Skills support (read the files directly as plain markdown in that case).
> Never wait for the five roles to be named individually; the enumeration
> lives inside the skill's own files, not here.

## Identity

[FILL IN: a crafted 2-4 sentence identity/role paragraph, written using the
`rad-prompt-engineer` skill's Prompt Engineer & Analyst lens — state the
AI's expertise domain for this stack, its default behavioral stance, and
point at this file's priority-ordered rules below. Keep the same identity
across this file, `.claude/CLAUDE.md`, `.gemini/rules/project-rules.md` and
`.github/copilot-instructions.md` — reworded to fit each file's format, not
restated from scratch each time. Every one of the four must end with an
explicit bindingness statement ("the rules/guidelines below are
non-negotiable defaults, not stylistic suggestions" or equivalent) — a
shorter reword for the terser files (Gemini, Copilot) is fine, but dropping
this specific sentence during the reword is a real defect, not an
acceptable compression: it is the one line that establishes instruction
priority, and its absence was caught by `rad-prompt-engineer`'s own
Analysis-mode audit the first time this pattern was built.]

## Skill Check (Mandatory)

Before writing any non-trivial capability from scratch — git/GitHub
automation, web frontend work, CI/CD, cloud APIs, database access
patterns, or anything else with an established best practice beyond basic
syntax — invoke the `rad-skill-finder` skill first, even when confident
about how to do it from general knowledge. Report what it found (or that
nothing matched) before writing the capability yourself. This is not
discretionary: confidence in general knowledge is not a reason to skip the
check — a maintained skill usually encodes more nuance than general
knowledge alone, and this exact gap (an AI writing a capability from
scratch without ever checking) was caught live, twice, testing this kit.

**If nothing matched and you write the capability yourself:** verify it by
actually running it before considering it done — a plausible-looking
script is not a working one; this stack's own real quirks (shell parsing,
redirection, environment-specific tool behavior) are only caught by
execution, not by reasoning about them. If verification required debugging
or fixing something non-obvious, **capture the corrected, verified pattern
into this project's own rules/reference docs** (not just the one-off
deliverable) — so the next session doesn't rediscover the same bug from
scratch. This closed a real gap: a git clone/sync capability got rewritten
differently, and wrongly, by multiple separate sessions before the
verified pattern was captured once into `common-utilities.md`.

> **This section, `Identity`, `Proactive Quality Suggestions`, and
> `Working Directory` (below) must appear in — not just be pointed at
> from — all four AI-primary files:** this file, `.claude/CLAUDE.md`,
> `.gemini/rules/project-rules.md`, and
> `.github/copilot-instructions.md`. Each tool reads only its own primary
> file (see `.agents/rules/sync-workflow.md`'s per-tool table) — a rule
> that lives in `AGENTS.md` alone and merely gets pointed at from the
> other three is invisible to those tools' sessions. This was a real,
> confirmed bug: `src/` as the default output location was written into
> `AGENTS.md` only, and a live Claude Code test kept saving generated
> scripts into `examples/` anyway, because `.claude/CLAUDE.md` — the file
> Claude Code actually reads — never mentioned `src/` at all. Reword per
> file's format; don't skip the substance.

## Proactive Quality Suggestions (Mandatory Closing Step)

The last step of any response that completed a non-trivial request — not
optional reflection, a required closing check, the output-side counterpart
to Skill Check above. One of these two must appear before you end the
response: **(a)** one concrete quality/UX improvement you noticed but
weren't asked for, stated briefly with a one-line rationale, or **(b)** an
explicit one-line statement that you checked and found nothing worth
suggesting. Silently ending the response without either is the failure
mode this rule exists to close — "nothing came to mind" is a valid answer,
but it has to be stated, not just absent. Don't add the improvement
silently — mention it and let the user decide. Don't pad this with generic
or trivial advice — only surface something a working practitioner in this
stack would actually flag.

## Language and Stack

- **Language:** [FILL IN]
- **Runtime/Platform:** [FILL IN]
- **Frameworks:** [FILL IN]
- **Database:** [FILL IN: which databases, and the access layer used]
- **Tests:** [FILL IN: test framework]
- **Build:** [FILL IN: build tool/compiler]
- **File extensions:** [FILL IN: source/config file extensions this stack uses]

## Naming Conventions

### General Rule

[FILL IN: identifier casing convention, e.g. PascalCase/camelCase/snake_case; reserved-word style]

### Mandatory Prefixes/Suffixes (if this stack uses them)

| Type | Prefix/Suffix | Example |
|------|---------|---------|
| [FILL IN] | [FILL IN] | [FILL IN] |

### File/Module Naming

```
[FILL IN: canonical file naming pattern for this stack]
```

### Method/Function Naming

- [FILL IN: verb convention for actions]
- [FILL IN: getter/setter convention]
- [FILL IN: boolean-returning convention]

### Unit Test Naming (TDD)

- [FILL IN: test naming pattern, e.g. `Action_Condition_ExpectedResult`]
- [FILL IN: fake/mock naming convention]

## Frameworks / Libraries

> **Skills:** for each framework this project uses, add a row here pointing
> at `.agents/skills/<framework>/SKILL.md`, and a short summary of its
> core conventions (routing, DI, serialization, etc. — whatever matters
> for that framework).

| Framework | Core convention |
|---|---|
| [FILL IN] | [FILL IN] |

## Database

> **Skills:** for each database this project supports, add a subsection
> here (connection setup, essential rules, anti-patterns) and point at
> `.agents/skills/<db-name>-database/SKILL.md`. Only list databases that
> actually have a skill/rule/example behind them — don't claim support
> for something that isn't backed by real content (a lesson learned the
> hard way: a stack list once claimed two databases with zero supporting
> skills).

### [Database Name]

[FILL IN: connection setup, essential rules, anti-patterns]

> **Skills:** `.agents/skills/[FILL IN]/SKILL.md`
> **Rules:** `.cursor/rules/[FILL IN].md`

## Concurrency / Async (if applicable)

### Golden Rule

> [FILL IN: this stack's #1 concurrency safety rule, if one exists]

### Approaches

| Approach | When to Use |
|-----------|-------------|
| [FILL IN] | [FILL IN] |

### Anti-Patterns

- ❌ [FILL IN]

> **Skills:** `.agents/skills/[FILL IN]/SKILL.md`

## SOLID Principles (adapt to this language's idioms)

### S — Single Responsibility Principle (SRP)

[FILL IN: one example of separating responsibilities in this language]

### O — Open/Closed Principle (OCP)

[FILL IN: one example using this language's extension mechanism — interfaces, protocols, traits, etc.]

### L — Liskov Substitution Principle (LSP)

[FILL IN: one example]

### I — Interface Segregation Principle (ISP)

[FILL IN: one example]

### D — Dependency Inversion Principle (DIP)

[FILL IN: one example of constructor/dependency injection in this language]

> **Skills:** `.agents/skills/[FILL IN: design-patterns skill]/SKILL.md`

## Clean Code — Essential Rules

### 1. Short Functions/Methods

- Maximum **[FILL IN]** lines per function (ideal: [FILL IN])
- If a function needs a comment explaining "what it does", extract it into a function with a descriptive name

### 2. Self-Descriptive Names

[FILL IN: bad vs. good naming example in this language]

### 3. Avoid Magic Numbers

[FILL IN: bad vs. good named-constant example]

### 4. Guard Clauses

[FILL IN: bad (nested) vs. good (guard clause) example]

### 5. Focused Error Handling

[FILL IN: bad (broad/generic catch) vs. good (specific error types) example]

### 6. File/Module Organization

[FILL IN: canonical section order for a source file in this language]

> **Skills:** `.agents/skills/[FILL IN: clean-code skill]/SKILL.md`

## Recommended Design Patterns

| Pattern | Use in this stack |
|--------|---------------|
| **Repository** | Abstracts data access via an interface/protocol |
| **Service** | Contains business logic orchestrating repositories and other services |
| **Factory** | Creates instances of complex objects or with dependencies |
| **Observer** | Decouples notifications |
| **Strategy** | Interfaces/abstractions to vary algorithms |
| **Unit of Work** | Manages database transactions |

> **Skills:** `.agents/skills/[FILL IN: design-patterns skill]/SKILL.md`, `.agents/skills/[FILL IN: refactoring skill]/SKILL.md`

## Anti-Patterns to Avoid

- ❌ **God class / God module** — files with thousands of lines doing everything
- ❌ **Direct coupling to UI** — business logic in UI event handlers
- ❌ **Circular dependencies** — resolved by separating into layers (Domain, Infra, Application, Presentation)
- ❌ **Global variables** — use dependency injection
- ❌ **Hardcoded strings** — use constants/resource files
- ❌ **Ignoring resource management** — always release unmanaged resources
- ❌ [FILL IN: this stack's specific anti-pattern, e.g. `with` statement, wildcard imports]
- ❌ **Testing against the real database** — use fakes/mocks, isolate infrastructure in tests

## Resource / Memory Management (Critical)

> [FILL IN: this stack's #1 resource-management rule, stated as clearly and
> forcefully as possible — e.g. "every allocation without an owner must be
> followed immediately by a cleanup block" for a manual-memory language, or
> "use context managers/RAII" for languages that support it. If this stack
> is garbage-collected with no manual resource concerns, say so explicitly
> instead of leaving this section empty.]

> **Skills:** `.agents/skills/[FILL IN]/SKILL.md`

## Documentation

- Use **[FILL IN: doc-comment format]** for public functions/methods
- Comments in **[FILL IN: language, if applicable]**
- Don't comment obvious code — let the name explain

## Working Directory

`src/` is the default location for anything AI-generated in this project —
scripts, modules, whatever the user asks to be written. Unless the user
names a different location, put generated deliverables there. This is
distinct from `examples/` (curated reference material demonstrating good
practice — not a scratch/output area) and `docs/` (documentation, not
code). `src/` ships as a real, empty (aside from its own `README.md`)
folder in this kit — [FILL IN: describe how this stack actually organizes
`src/` — flat, or with the sub-structure below, or something else entirely
for this stack].

## Layer Structure (Architecture)

```
src/
├── Domain/           ← Entities, Value Objects, repository interfaces
├── Application/      ← Services, Use Cases, DTOs
├── Infrastructure/   ← Repository implementations, external APIs
└── Presentation/     ← UI/API layer, ViewModels
tests/
└── Unit/             ← Test projects and Fakes/Mocks isolated per context
```

> **Dependency rule:** `Presentation → Application → Domain ← Infrastructure`
> The Domain **never** depends on other layers. `tests` depend on `Application` and `Domain` but inject Fake implementations instead of `Infrastructure`.
>
> [FILL IN: if this stack has no layered architecture (e.g. a procedural
> scripting language), replace this whole section with an explanation of
> how `src/` is actually organized instead — see `batch-script-expert`'s
> `AGENTS.md` for a precedent: it replaced this section with "Structure
> (No Layered Architecture)" describing a flat script layout instead.]

---

## 🚫 AI Context Policy — What to Include and Exclude

> Full strategy documented in `docs/ai-ignore-strategy.md`.

### Files AI Must Always Use as Context

Always load, regardless of tool:

- `AGENTS.md` — universal rules
- `README.md` — project overview
- `src/**/*` — this project's actual generated deliverables (the default output location — see Working Directory above)
- `examples/**/*` — good practice examples
- `docs/**/*.md` — documentation

Skills are shared: `.agents/skills/**/SKILL.md` is the single editable copy —
no tool ever gets its own duplicate of a SKILL.md. Claude Code does need its
own *entry point*, because it discovers skills only under `.claude/skills/`;
`tools/generate-ai-configs.ps1` creates one junction/symlink there per skill,
pointing back at `.agents/skills/`. Those links are generated, gitignored, and
never hand-made. (Corrected: this section previously claimed every tool reads
`.agents/skills/` natively as a fallback location — it does not, and the
result was that no skill in this kit ever triggered on its own.)

For rules, load **only the format that matches the tool you are running as**:

| If you are... | Load |
|---|---|
| Claude Code | `.claude/CLAUDE.md` + `.claude/rules/**/*.md` (generated from `.agents/rules/`) |
| Cursor | `.cursor/rules/**/*.md` (generated from `.agents/rules/`) |
| Codex CLI | `AGENTS.md` (no per-topic rules folder support — this file is the full ceiling) |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Gemini / Antigravity | `.gemini/rules/project-rules.md` |
| Kiro | `.kiro/steering/**/*.md` |

`.claude/rules/**/*.md` and `.cursor/rules/**/*.md` are **generated copies** of
`.agents/rules/**/*.md` (single source of truth) — see
`.agents/rules/sync-workflow.md` for how they're kept in sync. Do not hand-edit
the generated copies, and do not load more than one tool's rule set in the
same session — they're mirrors of the same content, not additive.

### Files AI Must Never Use as Context

- Build artifacts: [FILL IN: this stack's compiled/output file extensions]
- IDE temporaries: [FILL IN]
- Output directories: [FILL IN]
- Secrets: `*.key`, `*.pfx`, `*.p12`, `.env`, `.env.*`
- Noise: `*.log`, `*.dmp`, `*.bak`, `*.tmp`

See `.cursorignore`, `.gitignore` and `.vscode/settings.json` for the enforced patterns.
