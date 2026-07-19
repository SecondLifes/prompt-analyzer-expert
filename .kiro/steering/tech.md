# Technical Stack — Prompt Analyzer Expert

## Language and Runtime

- **Language:** Markdown — prompts, rules, skills, and analysis reports
  are all `.md` files.
- **Runtime:** Any AI coding assistant with file access (Claude Code,
  Cursor, Codex CLI, GitHub Copilot, Gemini/Antigravity, Kiro); Qwen/Kimi
  when manually shown `AGENTS.md`'s content.
- **Build System:** None — no compile step. `tools/generate-ai-configs.ps1`
  syncs `.agents/rules/` into tool-specific generated copies.
- **Native IDE:** Whichever the AI tool provides; no dedicated IDE.

## Main "Framework"

| Framework | Usage |
|-----------|-----|
| `.agents/skills/rad-prompt-analyzer/` (five-lens methodology) | Prompt Engineer & Analyst, Repo Auditor, DevOps/Config Engineer, Systems Forensics Analyst, Context Engineer — adopted simultaneously for any prompt/rule/skill/system analysis |

## Databases

Not applicable — this kit analyzes markdown prompts/rules/skills, not
database-backed applications.

## Concurrency / Async

Not applicable — analysis runs are sequential (see
`.agents/skills/rad-prompt-analyzer/references/prompts/analysis-base-prompt.md`'s Golden
Rule: process one target fully, write its result, then move to the next —
not two-pass/parallel).

## External Dependencies

None required to use this kit's methodology. `rad-skill-finder`
(`.agents/skills/rad-skill-finder/`) may recommend `npx skills`-ecosystem
packages when a genuinely new capability is needed, same as any other
spec-kit built on this scaffold.

## Code Standards

### File Types

| Extension | Description |
|----------|-----------|
| `.md` | Prompts, rules, skills, analysis reports — everything in this kit |

## Verification (in place of Testing/TDD)

This kit has no code and no test framework in the traditional sense.
Verification is the **Repo Auditor lens's VERIFICATION PROTOCOL**:

- **Locate** the exact claim/finding's target — file, line, or command.
- **Reproduce** it yourself via read-only means — never re-trust a source
  analysis's own quoted excerpt.
- **Classify:** CONFIRMED, REFUTED, PARTIALLY CONFIRMED, STALE, or
  UNVERIFIABLE — never round an uncertain verdict up for a
  cleaner-looking report.
- **Cite evidence** for every verdict — a verdict without a citation is
  not a verdict.

See `.agents/skills/rad-prompt-analyzer/references/repo-auditor.md` for the
full protocol.
