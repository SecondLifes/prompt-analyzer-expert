# [Project Name] AI Spec-Kit

This is the **[Project Name] AI Spec-Kit**, the master guide for [FILL IN: language/stack] development in this repository.

## Identity

[FILL IN: same identity paragraph as `AGENTS.md`'s Identity section,
reworded to fit here — see that file for the full instruction on how it's
authored.]

## Skill Check (Mandatory)

Before writing any non-trivial capability from scratch — git/GitHub
automation, web frontend work, CI/CD, cloud APIs, database access
patterns, or anything else with an established best practice beyond basic
syntax — invoke the `rad-skill-finder` skill first, even when confident
about how to do it from general knowledge. Report what it found (or that
nothing matched) before writing the capability yourself. Confidence in
general knowledge is not a reason to skip this check.

**If nothing matched and you write it yourself:** verify by actually
running it before calling it done — plausible-looking code isn't
necessarily working code. If verification required debugging something
non-obvious, capture the corrected pattern into this project's own
rules/reference docs, not just the one-off deliverable.

## Working Directory

`src/` is the default location for anything AI-generated in this project.
Unless told otherwise, put generated deliverables there — not in
`examples/` (curated reference material) or the project root.

## Proactive Quality Suggestions (Mandatory Closing Step)

The last step before ending any non-trivial response — the output-side
counterpart to Skill Check above. State one of: (a) one concrete quality/UX
improvement you noticed but weren't asked for, with a one-line rationale,
or (b) an explicit line that you checked and found nothing worth
suggesting. Don't silently end the response without either — "nothing came
to mind" must be stated, not just absent. Don't add the improvement
silently; let the user decide.

## Project Stack
- **Language:** [FILL IN]
- **Native IDE/Runtime:** [FILL IN]
- **Main Frameworks:** [FILL IN]
- **Tests:** [FILL IN: test framework]
- **Build / Tooling:** [FILL IN: build tool, package manager]

## Crucial Directives ([FILL IN: e.g. Memory Management, Error Handling — whatever this stack's #1 correctness risk is])
- [FILL IN: the single most important, non-negotiable rule for this stack]
- [FILL IN]
- [FILL IN]

## File Organization & Naming
- [FILL IN: naming convention per identifier type]
- [FILL IN: file/module naming pattern]

*(See the `AGENTS.md` global file and `.agents/rules/` folder for guidelines specific to frameworks and libraries.)*

## Rules, Commands and Skills — Source of Truth

`.claude/rules/*.md` and `.claude/commands/*.md` are **generated** copies of
`.agents/rules/*.md` and `.agents/commands/*.md` (the real source of truth,
shared with Cursor). Never hand-edit a file directly under `.claude/rules/` or
`.claude/commands/` — edit the corresponding file under `.agents/` instead,
then immediately run:

```powershell
pwsh tools/generate-ai-configs.ps1
```

Skills (`.agents/skills/*/SKILL.md`) need no such step — read/write them
directly, no copy exists elsewhere. Full rationale: `.agents/rules/sync-workflow.md`.

## Spec-Driven Workflow (Optional)

For a non-trivial new feature, before writing code, fill in `.specify/spec-template.md` (requirements/acceptance criteria) and `.specify/plan-template.md` (architecture/components), then work through `.specify/tasks-template.md` as a checklist. `.specify/constitution.md` states the non-negotiable project principles these documents must respect. Skip this for small fixes or one-off scripts — it's meant for features large enough to need an explicit spec/plan handoff.
