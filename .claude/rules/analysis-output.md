---
description: "Input/output convention for analysis runs — where material to analyze goes, where results land, how they're named."
globs: ["src/**", "src/analysis/**"]
alwaysApply: false
---

# Analysis Input/Output Convention

## Input — `src/`, or an explicit path

Two ways to give the AI something to analyze:

1. **Drop it into `src/`** before asking for a review — a single prompt/rule
   `.md` file, a whole skill folder (`SKILL.md` + `references/`), or
   multiple files/folders at once if they're being reviewed together.
   `src/` is a staging area, not permanent storage.
2. **Name a path directly in the request** — e.g. `"analyze c:\path\to\prompt.md"`
   or `"review c:\path\to\some-skill\"`. An explicit path always wins over
   `src/` and does not require the file to be copied anywhere first —
   analyze it in place.

### Resolving which input applies

When asked to analyze/review, in this order:

1. **Request includes an explicit file or folder path** → analyze that
   path directly, regardless of what `src/` currently contains. The
   target's name (filename without extension, or folder name) drives the
   output location — see Output below.
2. **No path given, and `src/` has content** (anything other than its own
   `README.md` and the `analysis/` folder) → auto-discover targets: every
   top-level `.md` file and every top-level folder directly under `src/`
   (excluding `src/analysis/` and `src/README.md`) is its own **analysis
   target**, named after itself:
   - `src/rad-skill-finder.md` → target `rad-skill-finder`
   - `src/rad-template-maker/` (the whole folder — `SKILL.md`,
     `references/`, everything inside it) → target `rad-template-maker`
   A `.md` file *inside* a target folder is never a separate target on
   its own; the folder is always the unit. Analyze each discovered target
   separately (see Golden Rule 2, sequential not two-pass, in
   `analysis-base-prompt.md`) and write each to its own output folder
   below.
3. **No path given, and `src/` is empty** → **ask** — don't guess, don't
   silently do nothing, and don't treat an empty `src/` as "nothing to
   analyze, so stop." Ask the user for a file or folder path (or to drop
   something into `src/`) before proceeding.

## Output — `src/analysis/{target_name}/`

Each analysis target gets its own subfolder under `src/analysis/`, named
after the target (the analyzed file's name without extension, or the
analyzed folder's name). The reviewing AI writes exactly one result file
per target per analysis run:

```
src/analysis/{target_name}/{ai_name}_v{n}.md
```

- `{target_name}` — e.g. `rad-skill-finder`, `rad-template-maker`.
- `{ai_name}` — the reviewing AI's own identity, lowercase (`claude`,
  `codex`, `kimi`, `qwen`, `grok`, `deepseek`, etc.).
- `{n}` — version number, starting at `v1`, scoped to that target's own
  folder. Re-running the same analysis later (after fixes, or for a
  second opinion) increments the number (`v2`, `v3`, ...) rather than
  overwriting the previous file — every past run stays on record.

One folder per target, one file per AI per run inside it — never one
file covering multiple targets. If several targets are staged together
in `src/` at once, each is still analyzed and written independently into
its own `src/analysis/{target_name}/` folder.

## Multiple AIs, one target

When more than one AI analyzes the same target and the results need
reconciling into one report, see
`.agents/skills/rad-prompt-analyzer/references/prompts/analysis-base-prompt.md` — it defines
the synthesis process. The consolidated result lands in the same target
folder: `src/analysis/{target_name}/synthesis_{ai_name}_v{n}.md`.
