# Five-Lens Self-Audit — Prompt Analyzer Expert

> Applied per `rad-template-builder`'s Step 11, using the combined
> Missing/Critical/Error/Warning/Advisory taxonomy from
> `.agents/skills/rad-prompt-analyzer/SKILL.md` Step 3. Every finding below was
> checked against the actual current files in this session — see the
> evidence cited per item.

## Summary

No Critical or Error findings. One genuine Warning (inherited
architectural mismatch in `.specify/`) and two Advisory notes. Sync
architecture, required-section propagation, LICENSE substitution, skill
inventory, and reference-file token budgets were all directly verified,
not assumed.

## Warning

### `.specify/*.md` still assumes a layered OOP architecture that doesn't apply here

- **Evidence:** `grep -rc "FILL IN" .specify/*.md` → `constitution.md`: 10,
  `plan-template.md`: 10, `spec-template.md`: 3, `tasks-template.md`: 9 —
  32 total, all describing Entity/Repository/Service/Factory/View file
  patterns (e.g. `[FILL IN: pattern].Repository.Intf.[ext]`,
  `[FILL IN: pattern].Factory.[ext]`) inherited unchanged from
  `blank-scaffold`'s Delphi-project origin.
- **Why it's a defect, not just an unfilled placeholder:** every other
  `[FILL IN]` in this kit was either filled or the surrounding section was
  replaced with a domain-appropriate alternative (see `AGENTS.md`'s
  "Structure (No Layered Architecture)", matching the precedent
  `batch-script-expert` set). `.specify/` was left as-is — filling these
  placeholders with real values would be actively wrong, since this kit
  produces analysis reports and prompt/rule content, not
  Entity/Repository/Service application code.
- **Impact:** Low in practice — `.claude/CLAUDE.md`'s own "Spec-Driven
  Workflow" section already marks this whole mechanism Optional
  ("skip this for small fixes... meant for features large enough to need
  an explicit spec/plan handoff"). But a user who *does* try to use it for
  a real feature (e.g. "add a sixth lens") would be actively misled into
  inventing fictional Entity/Repository files that have no place in this
  domain.
- **Resolution (applied):** option (b) — a note was added to
  `.claude/CLAUDE.md`'s Spec-Driven Workflow section stating these four
  templates are inherited scaffold defaults not adapted for this domain,
  to be treated as a loose checklist shape rather than literal
  file-naming instructions. Option (a) (a full domain-appropriate rewrite
  of the four templates) was considered and explicitly declined — this is
  now a closed finding, not a pending candidate.

## Advisory

### `rad-python`'s bundled description still says "in this workspace"

- **Evidence:** `.agents/skills/rad-python/SKILL.md`'s frontmatter
  description ends "...including ad-hoc scripts written to accomplish a
  task in this workspace."
- **Impact:** Minor wording residue — reads slightly oddly in a kit
  explicitly designed to be copied out of the originating workspace, but
  doesn't change behavior (the skill still triggers and works correctly).
- **Scope note:** This wording is shared verbatim with `batch-script-expert`'s
  bundled `rad-python` copy — it's an upstream inconsistency in how
  `rad-python` gets bundled generally (it "never had workspace-specific
  content" per `rad-template-builder`'s own Step 5 note, but this one
  phrase is a minor exception), not something specific to this kit. Fixing
  it here alone wouldn't resolve the same wording in other kits or in the
  workspace source; flagging it as an observed inconsistency rather than
  silently patching just this one copy.

### `.agents/skills/rad-prompt-analyzer/references/design/prompt-patterns.md` is Design-mode-only

- **Original finding:** at the time this was first checked, the exclusion
  from `SKILL.md` Step 1's lens-loading step relied entirely on an
  explicit sentence naming the file ("not one of the five and is not
  loaded here") — correctly worded, but a text-only guarantee: nothing
  structural prevented drift if that sentence were ever edited or a new
  file added without updating it.
- **Resolution (applied):** `SKILL.md` Step 1 was redesigned to load
  every file directly under `references/` (name/count-independent,
  self-updating), and `prompt-patterns.md` was moved into
  `references/design/` — a subfolder, which Step 1 explicitly never
  treats as lenses. The exclusion is now structural (its location), not
  just a sentence that could silently go stale. `references/prompts/`
  (holding `analysis-base-prompt.md`) got the same treatment for the same
  reason.
- **Note:** Originally recorded as checked-and-clean under the old
  design; the structural fix is a genuine improvement over that, not a
  correction of an error — Context Engineer's progressive-disclosure
  dimension favors a boundary that can't drift over one that's merely
  correctly worded today.

## Verified clean (no re-statement needed — see evidence)

- **Sync architecture:** `.agents/rules/*.md` ↔ `.claude/rules/*.md` ↔
  `.cursor/rules/*.md` and `.agents/commands/review.md` ↔
  `.claude/commands/review.md` all `diff`-verified byte-identical after
  running `tools/generate-ai-configs.ps1`.
- **Required-section propagation:** Identity, Skill Check, Working
  Directory, and Proactive Quality Suggestions all present (not just
  pointed at) in all four primary files (`AGENTS.md`, `.claude/CLAUDE.md`,
  `.gemini/rules/project-rules.md`, `.github/copilot-instructions.md`) —
  grep-verified, not assumed.
- **No orphaned files:** `find . -iname "*rad-prompt-engineer*"` returned
  nothing — the original blank-scaffold-bundled copy was fully removed
  when unified into `rad-prompt-analyzer/`, no stale references left behind.
- **LICENSE:** correctly substituted (`Copyright (c) 2026 Emrah BAŞPINAR -
  Recep Eymen BAŞPINAR`) — matches `template-vars.json`'s current values.
- **Skill inventory matches documentation:** `.agents/skills/` contains
  exactly `rad-prompt-analyzer`, `rad-python`, `rad-skill-finder`,
  `rad-web-scraping` — matches `docs/proje-haritasi.md`'s claim, and the
  generator script's own coverage check reported "OK (every rule/command/
  skill is mentioned)."
- **Reference file token budget:** `SKILL.md` (149 lines) and all seven
  `references/*.md` files (79-251 lines each) are within the 250-350-line
  single-file ceiling this workspace enforces before requiring a split —
  no bloat finding.
- **Skill description overlap:** the four bundled skills' frontmatter
  descriptions are mutually distinguishable (prompt analysis vs. Python
  engineering vs. skill discovery vs. web scraping) — no ambiguous
  trigger overlap.

## Recommended fix order

1. ~~Decide on the `.specify/` Warning~~ — resolved (one-sentence
   disclaimer added to `.claude/CLAUDE.md`, see above).
2. `rad-python`'s wording residue — out of this kit's scope alone; worth
   raising as a workspace-wide cleanup item if the user wants it addressed
   everywhere at once, not just here. Still open.
