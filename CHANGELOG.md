# Changelog

All notable changes to the Prompt Analyzer Expert AI Spec-Kit are
documented here. Format:
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) ·
Versioning: [SemVer](https://semver.org/) via annotated git tags.

> This file was introduced retroactively. The `1.0.0` entry below
> reconstructs the kit's build from its own git history
> (2026-07-20 → 2026-08-10) rather than being written release-by-release;
> entries from here on are written as changes land.

## Mandatory: record every file that was added, removed or renamed

**Any commit that adds, deletes or renames a file under `.agents/rules/`,
`.agents/commands/`, `.agents/skills/`, `tools/`, or any root-level document
must name that file here, in the same commit.** Not "updated the rules" —
the actual path, and one clause saying what it is for.

Three things in this kit read the file inventory and go wrong silently when
it drifts: `docs/proje-haritasi.md` states what exists and how many, and the
count gate in `tools/verify-kit.ps1` compares those claims against disk;
`tools/generate-ai-configs.ps1` produces one copy or link per source file, so
a file nobody recorded is a file nobody notices going stale; and anyone
auditing this kit later reconstructs what happened from this file plus
`git log`.

A change that only edits the *contents* of an existing file needs no
inventory line — describe the behavior that changed instead. The rule is
about files appearing, disappearing or moving, because those are the changes
that break something else in the kit.

## [Unreleased]

- **Removed `tools/register.bat`.** Kits are no longer registered: a folder under the hub's `kits_root` with
  `AGENTS.md` and `settings.json` is a kit. `local-machine-registry.md` updated to match.

- Added Antigravity CLI support: every `.agents/rules/*.md` now declares a `trigger` (replacing `alwaysApply`; `globs` is a comma-separated string).

<!-- 2026-11-20, Claude Code and Codex only -->

### Removed

- Tracked working copies and analysis reports under `src/`; the folder is a local drop box and is now ignored except `src/README.md`.
Owner decision (2026-11-20): only Claude Code and Codex are supported; Cursor,
GitHub Copilot, Gemini/Antigravity, Kiro and the manually-shown Qwen/Kimi path
are dropped.

- `.cursor/rules/analysis-output.mdc`, `.cursor/rules/kit-settings.mdc`,
  `.cursor/rules/local-machine-registry.mdc`, `.cursor/rules/sync-workflow.mdc`
  — generated Cursor rule copies.
- `.cursorignore` — Cursor indexing exclusions; protected nothing for Codex or
  Claude Code.
- `GEMINI.md`, `.gemini/rules/project-rules.md` — Gemini/Antigravity entry
  point and summary.
- `.github/copilot-instructions.md` — Copilot pre-prompt.
- `.kiro/steering/frameworks.md`, `.kiro/steering/product.md`,
  `.kiro/steering/structure.md`, `.kiro/steering/tech.md` — Kiro steering docs.

### Changed

- `tools/generate-ai-configs.ps1` no longer generates `.cursor/rules`; its only
  targets are `.claude/rules`, `.claude/commands` and the `.claude/skills`
  links. `tools/verify-kit.ps1` lost its Cursor rule-extension check.
- `AGENTS.md`, `.claude/CLAUDE.md`, `.agents/rules/sync-workflow.md`,
  `README.md`/`README.tr-TR.md`, `CONTRIBUTING.md`/`CONTRIBUTING.tr-TR.md`,
  `.specify/constitution.md`, `docs/ai-ignore-strategy.md`,
  `docs/proje-haritasi.md` and `rad-prompt-studio`'s analysis prompt now
  describe exactly two tools. The "four AI-primary files" rule is now "both
  AI-primary files" (`AGENTS.md`, `.claude/CLAUDE.md`). Where Codex reads was
  checked against the official docs (learn.chatgpt.com, openai/codex
  rust-v0.165.0): `AGENTS.md` from the Git root down to the working directory,
  skills from `.agents/skills/`; there is no repo-level ignore file
  (`deny_read` exists only in user/admin configuration).
- `src/` (analysis input snapshots, including the `blank-scaffold` copy under
  `src/rad-template-builder/`) was deliberately left untouched: it is staged
  input, not this kit's own tool layout.

### Added

- `.agents/skills/rad-code-fix/` — bundled copy of the workspace's own
  `rad-code-fix` skill: `SKILL.md`, `agents/openai.yaml`,
  `references/finding-taxonomy.md`, `references/probe-patterns.md`,
  `references/toolchain-map.md`. Language- and toolchain-agnostic whole-file
  code auditing — it measures a baseline before changing anything, reports
  findings with evidence, applies approved repairs leaf-first from a dependency
  DAG, implements requested enhancements against acceptance criteria, and
  applies a findings report written elsewhere by re-verifying every entry
  against the code as it stands now rather than trusting it. Now part of the workspace's default skill
  bundle.

### Fixed

- Removed README embeds of banner images that were never generated; the prompts stay in `Prompts/`.
- `tools/verify-kit.ps1`: the placeholder check no longer reads `CHANGELOG.md` and `docs/*-analysis.md`.
- Unfilled repo links in `CONTRIBUTING` and `SECURITY`, and a map reference to the removed `Prompts/system/`.
- **Claude Code could not discover any of this kit's skills.** It looks only
  under `.claude/skills/`; `.agents/skills/` is not one of its discovery
  locations, so every skill here was unreachable by trigger matching and only
  worked if the user typed the generated `/<skill-name>` wrapper by hand.
  `tools/generate-ai-configs.ps1` now creates one junction (Windows, no
  elevation needed) / symlink per skill under `.claude/skills/`, pointing back
  at `.agents/skills/`. The links are gitignored and regenerated after a clone,
  so the "symlink degrades on clone" hazard that keeps rules as copies does not
  apply. Verified against `code.claude.com/docs/en/skills`.
- **Cursor ignored every rule in this kit.** `.cursor/rules/` held `.md` files;
  Cursor recognizes only `.mdc` there and silently skips anything else. The
  frontmatter was already correct — only the extension was wrong. The generator
  now writes `.mdc` and sweeps the old `.md` copies instead of leaving both.
  Verified against `cursor.com/docs/rules`.
- **Gemini CLI read nothing.** The AI-tool table pointed it at
  `.gemini/rules/project-rules.md`, but Gemini CLI builds context from the
  `GEMINI.md` hierarchy. Added a root `GEMINI.md` that imports that file rather
  than duplicating it. Verified against `geminicli.com/docs/cli/gemini-md`.
- **`.claude/settings.json` used invented keys.** `allowCommands`/`denyPaths`
  are not Claude Code settings, so the advertised `.env`/`.key` protection and
  the pre-approved generator command never existed. Rewritten to the real
  `permissions.allow`/`permissions.deny` schema.
- Corrected the false claim, repeated across this kit's rules, `AGENTS.md`,
  `docs/ai-ignore-strategy.md`, the READMEs and the generator itself, that
  `.agents/skills/` "is read as a fallback location natively by every supported
  tool." It is not, and that assumption is what left the skills unreachable.
- Fixed the mutually broken links between `prompt-engineer-analyst.md` and
  `design/prompt-patterns.md` in the bundled `rad-prompt-studio`.

### Added

- `.agents/rules/analysis-output.md` — the input-resolution and output-naming
  rule the three bundled `rad-prompt-studio` master prompts reference but which
  was not present in this kit, leaving them unable to resolve a report path.
- `tools/verify-kit.ps1` and `.github/workflows/verify.yml` — a mechanical
  consistency gate (generator drift, Cursor extension, skill-link presence,
  `SKILL.md` frontmatter, `[FILL IN` residue, README image links, `LICENSE`),
  runnable locally as `pwsh tools/verify-kit.ps1` and in CI from one script.


### Added

- `.specify/constitution.md` filled with this kit's real non-negotiables —
  it had shipped as untouched scaffold boilerplate. The inherited
  code-shaped sections (SOLID, layered architecture, resource management)
  were replaced rather than filled: this kit produces Markdown, not code,
  so they never applied
- Folder/reference consistency gate in `tools/generate-ai-configs.ps1`
- `.serena/` excluded from AI context and IDE indexing

### Fixed

- Map doc described the bundled `rad-skill-finder` as a "portable variant";
  bundled copies are byte-identical mirrors of their workspace master,
  verified by diff

## [1.0.0] - 2026-08-10

First tagged release. The kit was already complete and in use well before
this tag — it covers the state reached across the build history below.

### Added

- **`rad-prompt-studio` as the core skill** — the five-lens identity
  (Prompt Engineer & Analyst, Repo Auditor, DevOps/Config Engineer,
  Systems Forensics Analyst, Context Engineer) adopted simultaneously,
  with three master prompts for analysis, evaluation and editing
- **Analysis output convention** (`.agents/rules/analysis-output.md`) —
  where input comes from, where reports land, `{ai_name}_v{n}.md` naming
  that increments rather than overwriting, and the retention rule
- **Mandatory Coverage Manifest** in every analysis report — a report too
  shallow to have read its files cannot produce an honest manifest, making
  incompleteness self-documenting
- **Golden Rule 7** — the fix-publication workflow: issue → per-finding
  commit → CHANGELOG → tag
- **Four AI-tool identity files** each physically carrying Identity, Skill
  Check, Working Directory and Proactive Quality Suggestions, plus
  `.kiro/steering/` docs
- **Mandatory system-request routing** to `rad-prompt-studio`, added after
  an AI matched its own generic "analyze-project" skill to a
  system-analysis request
- **System Analysis pick-list discipline** — the identity pair
  (`AGENTS.md` + `.claude/CLAUDE.md`) is always one list item analyzed
  together, and bundled workspace mirrors are excluded by default
- **`settings.json`** + the `.rad` hub rule (`local-machine-registry.md`)
- **Kit-unique "Spectrum Chamber" art direction** in
  `Prompts/image-prompts.md`

### Changed

- Core skill replaced: `rad-prompt-analyzer` → `rad-prompt-studio`
- Bundled `rad-python` renamed to `python`, following the workspace's
  correction that the `rad-` prefix marks self-authored skills only
- `.rad` hub collapsed to a single machine-wide root with one
  `settings.json`

### Fixed

- Files lost during the original submodule conversion restored from a
  2026-07-19 backup plus session reconstruction
- `SECURITY.md` contact field lists every author email, not just one
