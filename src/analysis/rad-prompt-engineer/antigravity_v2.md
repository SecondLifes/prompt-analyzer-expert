# Deep Analysis: rad-prompt-engineer (v2)

**Target:** `src/rad-prompt-engineer/` (Deep Traversal)
**Files Read:** `SKILL.md`, `references/prompt-patterns.md`, `references/context-engineer.md`, `references/devops-config-engineer.md`, `references/prompt-engineer-analyst.md`, `references/repo-auditor.md`, `references/systems-forensics-analyst.md` (Total 7 files).
**Verifications Performed:** File path consistency checks and content-comparison mapping between SKILL.md and lens files.

## Overall Assessment

A deep structural audit reveals a very solid multi-lens framework, but highlights critical file-loading ambiguity and factual errors within its unified taxonomy table. The skill is highly capable but suffers from hardcoded, repetitive metadata that creates maintenance traps.

## Critical Findings

### 1. Wildcard Load Ambiguity
- **Symptom/Location:** `SKILL.md` (lines 9-18) instructs the agent to adopt the role prompts in `references/*.md`.
- **Evidence:** The `references/` folder contains exactly 6 files. Five are actual lenses. The sixth is `prompt-patterns.md`. However, Step 1 later explicitly commands the agent *not* to load `prompt-patterns.md` outside of Design mode.
- **Impact:** The `references/*.md` wildcard physically matches a file the prompt explicitly forbids loading, creating a deterministic contradiction for any strict-parsing agent.
- **Fix:** Move `prompt-patterns.md` into a subdirectory (e.g., `references/design/prompt-patterns.md`) so that a flat `references/*.md` read strictly yields only the five lens files.

## Important Findings

### 2. Erroneous Unified Taxonomy Table Claims
- **Symptom/Location:** The "Step 3 — Unified finding classification" table in `SKILL.md` claims that the "Critical" tier maps from "Each lens's own 'Critical' tier".
- **Evidence:** Manual inspection of `references/repo-auditor.md` and `references/systems-forensics-analyst.md` confirms that neither of these lenses possess a "Critical" tier. Their native vocabularies use terms like `REFUTED` or `recoverability undetermined`.
- **Impact:** An agent using this table to justify a "Critical" finding from the Repo Auditor lens will hallucinate a severity tier that the lens documentation does not actually support.
- **Fix:** Reword the mapping to explicitly name which lenses possess the "Critical" tier, and how the other lenses map to it (e.g., "Maps from Context, DevOps, and Analyst's Critical tier").

## Advisory Findings

### 3. Hardcoded Lens Discovery
- **Symptom/Location:** The exact names and count of the five lenses are hardcoded in five different places throughout `SKILL.md`.
- **Evidence:** The intro, the invocation rule, Step 1, and the taxonomy table all manually list the 5 lenses.
- **Impact:** If a 6th lens is added, it will require 5 separate manual edits to `SKILL.md` to be properly adopted.
- **Fix:** Use dynamic instruction language (e.g., "Load all files present in the `references/` directory as lenses") and treat any tables as informational examples rather than loading gates.
