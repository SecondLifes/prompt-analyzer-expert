# Changelog

All notable changes to the Prompt Analyzer Expert AI Spec-Kit are
documented here. Format:
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) ·
Versioning: [SemVer](https://semver.org/) via annotated git tags.

> This file was introduced retroactively. The `1.0.0` entry below
> reconstructs the kit's build from its own git history
> (2026-07-20 → 2026-08-10) rather than being written release-by-release;
> entries from here on are written as changes land.

## [Unreleased]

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
