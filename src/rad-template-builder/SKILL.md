---
name: rad-template-builder
description: Interviews the user to design a new multi-tool AI spec-kit template (rules, skills, examples) for a given language/stack/domain, starting from this workspace's blank scaffold. Researches conventions and existing skills via rad-skill-finder, builds the template with user approval at every addition, then runs a five-lens self-audit (prompt-engineer, repo-auditor, devops, forensics, context-engineer) and generates the analysis doc + README. Use when the user wants to create or bootstrap a new spec-kit template.
---

# Template Builder

## Step 1 — Adopt the five-lens identity

Invoke the `rad-prompt-engineer` skill (a sibling skill in this workspace's
`.claude/skills/`) to load and apply all five lenses simultaneously throughout this task:
Prompt Engineer & Analyst, Repo Auditor, DevOps/Config Engineer, Systems
Forensics Analyst, Context Engineer.

## Step 2 — Interview

Ask the user about the template's subject. **Question count doesn't
matter — thoroughness takes priority over brevity here.** The default
"ask few questions, decide yourself" behavior does not apply to this
step; the user explicitly asked for a real interview.

Areas to cover (adapt to the template's type — not all of these apply to
every template):
- **The kit's display name** — one clear English name (e.g. "Batch Script
  Expert"), decided and confirmed with the user during this step. This is
  `{spec-kits-name}` everywhere it's used later (README titles,
  `CONTRIBUTING.md`, `SECURITY.md`). There is no separate Turkish title —
  `README.tr-TR.md` and the other translated files use this exact same
  English name, only the surrounding body text is translated.
- Language/stack, frameworks, libraries
- Database(s) — if any, which ones, and whether access goes through a
  FireDAC-like layer or a language-native ORM/driver
- Test framework and conventions
- Architecture/layering rules, naming conventions
- Anti-patterns to avoid
- Which AI tools will be supported (Claude/Cursor/Codex/Copilot/Gemini/Kiro
  — all of them, or a subset)
- Any organization/project-specific rules
- Whether this template should borrow skills/rules from an already-built
  template (e.g. a previously built database-expert template)

## Step 3 — Parallel research

While interviewing, use the `rad-skill-finder` skill and WebSearch/WebFetch
to research the stack's official style guides, common conventions, and
existing relevant skills. Use findings to steer the interview (e.g. "the
official style guide for this stack says X — will your rule differ?").

## Step 4 — Create the template folder

This workspace's `spec-kits/<template-name>/` (kebab-case, derived from
the interview; propose it to the user and get confirmation) — and confirm
`{spec-kits-name}` (the display name from Step 2) together with it, since
both name the same thing at different granularities (folder slug vs.
human-facing title).

## Step 5 — Copy the blank scaffold

Copy everything from this skill's own `blank-scaffold/` folder (bundled
alongside this SKILL.md — self-contained, no external path dependency)
into the new template folder — the sync architecture is preserved:
- `.agents/` single source of truth → generated `.claude/`, `.cursor/`
  copies
- `.agents/skills/rad-skill-finder/`, `.agents/skills/rad-python/`,
  `.agents/skills/rad-prompt-engineer/`, `.agents/skills/rad-web-scraping/`
  — bundled by default (see Step 11's staleness check for keeping each
  current). `rad-skill-finder` and `rad-prompt-engineer` are portable
  variants (workspace-absolute path references replaced with "this
  project's own X"); `rad-python` and `rad-web-scraping` are copied as-is
  since neither ever had workspace-specific content.
- Hand-authored `.github/copilot-instructions.md`,
  `.gemini/rules/*.md`, `.kiro/steering/*.md`
- `.specify/` templates
- `tools/generate-*-configs.ps1` (generator script)
- The map-doc equivalent (`docs/proje-haritasi.md`, `docs/ai-ignore-strategy.md`)
- `README.md` **and** `README.tr-TR.md` (bilingual pair, filled in parallel
  — see Step 12; dot-separated locale suffix, not underscore)
- `CONTRIBUTING.md` **and** `CONTRIBUTING.tr-TR.md` (same bilingual-pair
  discipline as README)
- `SECURITY.md` **and** `SECURITY.tr-TR.md` (same bilingual-pair
  discipline as README)
- `CODE_OF_CONDUCT.md` — **no** `.tr-TR` counterpart, deliberately (a Code
  of Conduct is conventionally kept in one language for legal clarity —
  the blank-scaffold source itself only has the English version)
- `src/` — the default working/output root (ships with just its own
  `README.md`; real content only ever lands here from actual usage, never
  seeded by template-builder itself)

Verify the copy landed completely and correctly (`diff -rq` against
`blank-scaffold/`) before moving on — don't assume a copy succeeded.

Read this workspace's `template-vars.json` (at the workspace root) and
substitute its values into the new template's `LICENSE`. The license is
Apache-2.0 — its TERMS AND CONDITIONS body is fixed legal text and is
never edited; only the APPENDIX at the very end carries the two tokens
(`{{YEAR}}` → current year, `{{COPYRIGHT_HOLDER}}` → the file's
`copyright_holder` field). If `copyright_holder` is still a
`[FILL IN: ...]` placeholder, stop and ask the user for a real value
before finalizing `LICENSE` — don't guess or leave the token unfilled.

## Step 6 — Fill in the content

Write `AGENTS.md`, `.agents/rules/*.md`, and the map-doc based on
interview answers.

**Rule (a lesson from Repo Auditor):** only claim things that are
verified/actually exist. The Delphi kit once claimed "SQL Server/SQLite
supported" with zero backing skill/rule/example — don't repeat that
mistake. Every claim (the stack list in AGENTS.md, the tool table in
README, etc.) must have a real skill/rule/example behind it. This
consistency is checked again in Step 11 once the template is complete.

**`src/` organization:** fill the two `[FILL IN]` spots `blank-scaffold`
seeded — the "Working Directory" section (how this stack organizes what
goes inside `src/`) and the "Layer Structure" section right after it. If
the stack has no layered architecture (procedural, functional, a scripting
language), replace the whole Layer Structure section with a stack-
appropriate one, same as `batch-script-expert`'s "Structure (No Layered
Architecture)" — don't leave the Domain/Application/Infrastructure/
Presentation diagram in place for a stack it doesn't apply to.

**Input resolution pattern — for a template whose core skill *consumes*
external material** (audits a file, scrapes a URL, imports a repo — not
just generating fresh content from scratch): ask during the interview
(Step 2) whether requests should accept an explicit path/target named
inline, with `src/` as the fallback staging area. If so, write this
three-tier resolution into the skill's own rule file (see
`prompt-analyzer-expert`'s `.agents/rules/analysis-output.md` for a worked
example) and reference it from the skill's `SKILL.md`:
1. **Explicit path/target named in the request** → use it directly; no
   staging into `src/` required, and it overrides whatever `src/` holds.
2. **No explicit target, but `src/` has content** → use what's staged
   there.
3. **No explicit target, and `src/` is empty** → **ask** the user what to
   process — never guess, and never silently treat an empty `src/` as
   "nothing to do."

Not every template needs this — a pure code-generation kit (e.g.
`batch-script-expert`) *produces* `src/` content, it doesn't consume
input, so this pattern doesn't apply. Only add it when the interview
confirms the template's core skill genuinely operates on external input.

**Naming conventions are decided fresh per template, every time.** Don't
default to a previous template's casing choice (e.g. batch-script-expert's
`UPPER_SNAKE_CASE` variables) just because it's the most recent example on
hand — a procedural scripting language, an OOP language, and a functional
language each have their own idiomatic casing, and the interview (Step 2)
is where this gets decided for the stack actually being built, not
inherited from whatever was built last.

Don't name other stacks' tools as a negative comparison when a concept
doesn't apply to this stack (e.g. "no `pytest`/`DUnitX` equivalent exists")
— naming an unrelated stack's tool reads like uncleaned residue from a
different template, even when used correctly as a contrast. State the gap
plainly instead ("no automated test framework exists for this stack").

**`{spec-kits-name}` substitution:** replace every `[Project Name]` /
`[Proje Adı]` placeholder across `README.md`, `README.tr-TR.md`,
`CONTRIBUTING.md`, `CONTRIBUTING.tr-TR.md`, and `SECURITY.md`/
`SECURITY.tr-TR.md`'s titles with the exact name confirmed in Step 2/4 —
the same string in every file, no per-file rewording. `CODE_OF_CONDUCT.md`
doesn't name the project in its body, so it needs no substitution beyond
its `[FILL IN: contact email]`.

**Visual markers in informational docs:** beyond the existing `✅`/`❌`
convention already used in tables like "Why use it?", use `:white_check_mark:`/`:x:`
(or equivalent) in any new table that's fundamentally a yes/no or
supported/unsupported grid — `SECURITY.md`'s Supported Versions table is
the reference example. Don't force this into prose or findings lists
where it doesn't fit; it's for scannable tabular content specifically.

**Identity section:** invoke the `rad-prompt-engineer` skill (bundled at
`.agents/skills/rad-prompt-engineer/`) in Design mode to craft the
`## Identity` paragraph that `blank-scaffold` seeded in `AGENTS.md`,
`.claude/CLAUDE.md`, `.gemini/rules/project-rules.md`, and
`.github/copilot-instructions.md`. Write it once, then reword (not
re-derive) it into each file's format — same identity, four presentations.
This is a genuine identity/role statement ("you are a senior X engineer
who...", the stack's default behavioral stance, a pointer to this file's
priority-ordered rules) — not a restatement of the stack-facts table above
it.

**`Skill Check`, `Working Directory`, and `Proactive Quality Suggestions`
sections:** `blank-scaffold` already seeded these as literal (not
`[FILL IN]`) content in all four primary files — verify they survived the
copy in Step 5 untouched, don't re-author them. **This is a hard rule,
confirmed by a real production bug:** the
first time this kit was built, `src/` (the Working Directory rule) was
written into `AGENTS.md` only; a live Claude Code test kept saving
generated scripts into `examples/` anyway, because `.claude/CLAUDE.md` —
the file Claude Code actually reads — never mentioned `src/`. **Any rule
you want every tool to actually follow must be physically present in each
tool's own primary file** (`AGENTS.md`, `.claude/CLAUDE.md`,
`.gemini/rules/project-rules.md`, `.github/copilot-instructions.md` — see
`.agents/rules/sync-workflow.md`'s per-tool table for which tool reads
which file) — "write it once in `AGENTS.md` and have the others point at
it" does not work, because a tool that isn't Codex CLI doesn't treat
`AGENTS.md` as its ceiling. Apply this same discipline to Identity above
and to anything else added later that every tool needs to obey.

## Step 7 — Specialized skill recommendations

Use `rad-skill-finder` to find candidates specific to the stack, present them
to the user, and add **only the approved ones** to `.agents/skills/` —
each following the short-`SKILL.md`-plus-`references/*.md` pattern (see
the Context Engineer lens — progressive disclosure). Run the generator
script, update the map-doc.

## Step 8 — User's additional skills

Explicitly ask the user: "any other skills you want to add?" Two paths
are accepted:
- Named out loud → searched via `rad-skill-finder`, added after approval.
- User manually drops a folder into `.agents/skills/`.

At the end of this step, **scan the folder** (same principle as the
generator's own coverage-check: does every folder under `.agents/skills/`
appear by name in the map-doc) — catch anything added by hand but
forgotten.

## Step 9 — Final negotiation

Both gaps the AI noticed (during research/interview) and the user's
additional requests are discussed. Applied **only after approval** —
nothing is added or removed silently.

**Also surface genuine quality/UX improvements the AI noticed, not just
gaps.** A gap is "this claims to support X but nothing backs it." A quality
suggestion is "nothing is technically wrong, but this stack has an
established, well-regarded practice this template doesn't mention yet" —
e.g. color-coded status output and progress indication for user-facing
scripts, a linting/formatting tool commonly paired with this stack, an
accessibility convention for a frontend stack. Present these as **proposals
with a one-line rationale each**, not as already-applied changes — the
user decides which to take, same approval discipline as gaps. Don't pad
this list with trivial or generic advice just to seem thorough; only
surface something a working practitioner in this stack would actually
flag.

## Step 10 — Build

Run the generator script. **Verify** `.agents/rules` ↔ `.claude/rules` ↔
`.cursor/rules` are in sync — don't assume, check with `diff` (see the
Repo Auditor lens).

## Step 11 — Five-lens self-audit

Apply all five lenses at once (prompt-engineer/repo-auditor/devops/
forensics/context-engineer) to the finished template — the same audit
applied to the Delphi kit in this workspace's history (Critical/
Important/Optional classification, each finding paired with location +
evidence + suggested fix). Save the findings to
`<template>\docs\<template-name>-analysis.md`.

`blank-scaffold/` was itself derived from a real (Delphi) project, and a
`grep`-for-`[FILL IN]` pass alone won't catch origin-specific residue in
files that never had placeholder markers — `LICENSE` (copyright line) and
`.claude/settings.json` (`allowCommands`) both still carried Delphi-specific
content the first time this step ran on `batch-script-expert`. As part of
this step, content-scan (not just placeholder-scan) every file that has no
`[FILL IN]` markers but plausibly could carry origin residue — `LICENSE`,
`.claude/settings.json`, and any other hand-authored file copied verbatim
from the scaffold — and fix any real finding **both** in the new template
and at the source (`blank-scaffold/`) so later templates don't inherit it.

**Bundled-skill staleness check:** for each of `rad-skill-finder`,
`rad-python`, `rad-prompt-engineer`, and `rad-web-scraping`, `diff` this template's
`.agents/skills/<name>/` against the current version at this workspace's
`.claude/skills/<name>/` (accounting for the intentional
portability edits in the two skills that have them — see each bundled
`SKILL.md`'s own content for what's deliberately different from its
workspace source). If a workspace source has gained new content since this
template's copy was made, refresh the bundled copy (re-apply the same
portability edits where applicable) and note it in this audit — a stale
bundled skill silently misses whatever the fresh one would catch.

**Verify example scripts/code by actually running them, not just reading
them** — this is a general rule, not batch-specific; it was discovered via
a real, otherwise-invisible bug (an LF-vs-CRLF line-ending issue that broke
a batch example only at execution time, never on read). For every example
under `examples/`, actually execute it (happy path plus at least one error
path) in whatever way this stack normally runs — don't rely on reading the
source alone. **When you genuinely cannot execute something yourself**
(no runtime available in this environment, requires credentials/external
services, or would have a destructive/irreversible side effect) — say so
explicitly, tell the user exactly what's untested and why, and ask them to
either run it themselves and report back, or authorize a specific safe way
to test it. Don't silently downgrade to "looks correct on read" and report
it as verified.

If Critical/Important findings exist, report them to the user and
propose fixes — auto-apply only with user approval, same as prior
sessions.

## Step 12 — Generate README.md

Based on the self-audit plus everything gathered in the interview, write
the root `README.md` **and its Turkish counterpart `README.tr-TR.md`** —
same structure, same section order in both, filled in the same turn so
they can't drift out of sync. Use existing spec-kit examples (e.g.
`batch-script-expert`, `prompt-analyzer-expert`) as a structural
reference: what/why, supported tools, stack, kit structure, quick start.
Cross-link both to each other and to `CONTRIBUTING.md`/
`CODE_OF_CONDUCT.md`/`SECURITY.md` (top badge line and closing footer —
see either existing kit's `README.md` for the exact placement).

Finish `CONTRIBUTING.md`/`CONTRIBUTING.tr-TR.md` and `SECURITY.md`/
`SECURITY.tr-TR.md` in this same step, same parallel-fill discipline —
they were copied with `[FILL IN]` placeholders in Step 5 and get finished
here alongside README, not left for later. Fill `CODE_OF_CONDUCT.md`'s
one `[FILL IN: contact email]` too.

## Honesty

Report what actually happened at every step — when you say "skill
added," make sure a file was actually written; when you say "sync
verified," make sure `diff` actually ran. Don't conflate a static
prediction with an actual verification.
