# Frameworks — Prompt Analyzer Expert Spec-Kit

## The Five-Lens Methodology

- **When to use:** Any prompt/rule/skill design, review, correction,
  optimization, compression, or refactoring task; any "audit this
  system/repo/template for problems" request; verifying whether a
  specific claim about a codebase is still true.
- **Style:** All five lenses loaded and applied simultaneously for a
  system-level audit; a single lens (usually Prompt Engineer & Analyst)
  for a scoped single-prompt task.
- **Features:** One shared ten-category taxonomy
  (`OVERALL`/`CRITICAL`/`BUG`/`ERROR`/`MISSING`/`WARNING`/`ADVISORY`/
  `ADDITION`/`REMOVAL`·`MERGE`/`DISCARDED`) and Standard Finding Format for
  every analysis this kit produces — single file, whole project,
  meta-review, or multi-AI reconciliation alike.
- **Skills:** `.agents/skills/rad-prompt-analyzer/SKILL.md`
- **References:** `.agents/skills/rad-prompt-analyzer/references/*.md` — every
  lens directly in this folder (count/name not hardcoded, see `SKILL.md`
  Step 1), plus two subfolders that are never lenses themselves:
  `design/prompt-patterns.md` (Design-mode-only, named prompt-structure
  catalog) and `prompts/analysis-base-prompt.md` (the standard prompt,
  taxonomy, and process for every analysis this kit produces, including
  multi-AI reconciliation).

## Framework Decision

```
Reviewing/designing one prompt or rule file in isolation?
  → Prompt Engineer & Analyst lens (pull in Context Engineer if the
    file's own token-budget/progressive-disclosure shape is in question)

Auditing a whole folder/template/system for problems?
  → All five lenses at once, single combined pass

Checking whether a specific claim is still true?
  → Repo Auditor lens's VERIFICATION PROTOCOL

Multiple AIs already produced separate analyses of the same target?
  → prompts/analysis-base-prompt.md's reconciliation process
```

## Transversal Golden Rule (Evidence and Honesty)

Regardless of which lens or WORK MODE is active:
1. **A claim is unverified until personally checked against the current
   file, this session** — no exceptions for authoritative-sounding
   claims, other AI systems' output, or your own earlier conclusions.
2. **Never claim a fix, revision, or verification happened without
   actually having done it** — label predictions vs. observed results,
   static-review-based verdicts vs. executed tests.

## General Rules

- Evidence-over-authority applies regardless of which lens is active.
- A finding without a file/line/command citation is not a finding.
- Analysis mode reports problems; it does not rewrite unless explicitly
  requested.
- Merging, removing, or adding content to a prompt/rule requires explicit
  user authorization — list candidates, let the user decide.
