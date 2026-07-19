# Product — Prompt Analyzer Expert Spec-Kit

## Purpose

This spec-kit provides the rules, conventions and methodology for auditing
and designing **prompts, rules, and skills** with the help of AI
assistants. It teaches the assistant to apply five specialist lenses
(Prompt Engineer & Analyst, Repo Auditor, DevOps/Config Engineer, Systems
Forensics Analyst, Context Engineer) simultaneously, so it ensures every
review:

- **Cites evidence** — a finding without a file/line/command citation is
  not a finding (Repo Auditor lens).
- **Classifies findings consistently** — Missing/Critical/Error/Warning/
  Advisory for a combined system audit; Critical/Important/Optional for a
  single-prompt task.
- **Doesn't rewrite when asked to analyze** — Analysis mode reports
  problems; a rewrite only happens when explicitly requested.
- **Never claims a fix is verified without re-applying it.**

## Target Audience

- Anyone building or maintaining prompts, rule files (`AGENTS.md`,
  `.agents/rules/*.md`), or skills (`SKILL.md`) for an AI coding assistant
- Teams running the same prompt/system through multiple AI tools and
  wanting the results reconciled into one report
- Anyone auditing an existing spec-kit template or AI-behavior system for
  drift, missing pieces, or internal contradictions

## References

- `AGENTS.md` in the project root contains the complete reference
- `.agents/skills/rad-prompt-analyzer/SKILL.md` and its `references/*.md` hold
  the full five-lens methodology
- `examples/` demonstrates the methodology applied to a worked example
