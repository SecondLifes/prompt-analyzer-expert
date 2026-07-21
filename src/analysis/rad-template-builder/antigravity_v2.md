# Deep Analysis: rad-template-builder (v2)

**Target:** `src/rad-template-builder/` (Deep Traversal)
**Files Read:** `SKILL.md`, `blank-scaffold/.agents/skills/rad-skill-finder/SKILL.md`, `blank-scaffold/.agents/skills/rad-prompt-engineer/references/five-lenses.md`, `blank-scaffold/docs/proje-haritasi.md`, `blank-scaffold/.github/copilot-instructions.md`, `blank-scaffold/.claude/settings.json`, `blank-scaffold/LICENSE`, `blank-scaffold/.agents/skills/rad-web-scraping/SKILL.md`, `blank-scaffold/.agents/skills/rad-web-scraping/references/discovery-and-extraction-patterns.md` (Total 9 files).
**Verifications Performed:** `Test-Path` for local workspace files, `Invoke-WebRequest` for external GitHub URLs.

## Overall Assessment

Unlike the shallow v1 scan, a deep traverse of the `blank-scaffold/` payload and physical validation of external claims reveals significant architectural drift, broken commands, and internal contradictions. The template builder propagates a scaffold that contains broken external links and references files that do not exist in the host workspace.

## Critical Findings

### 1. Hardcoded Dependency on Non-Existent Workspace File
- **Symptom/Location:** `SKILL.md` (Step 5) requires reading `template-vars.json` from the workspace root to inject into `blank-scaffold/LICENSE`.
- **Evidence:** `Test-Path "e:\system\dev\AI\spec-kits\prompt-analyzer-expert\template-vars.json"` returned `False`. The file does not exist.
- **Impact:** The template generation process will crash or silently fail to populate the `LICENSE` file properly.
- **Fix:** Either provide a fallback default in the script/skill, prompt the user for the variables directly during the interview if the file is missing, or add `template-vars.json` to the workspace root.

### 2. Broken External npx Command
- **Symptom/Location:** `blank-scaffold/.agents/skills/rad-skill-finder/SKILL.md` (lines 45-48) explicitly instructs users to run `npx skills add anthropics/frontend-design`.
- **Evidence:** `Invoke-WebRequest -Uri "https://github.com/anthropics/frontend-design"` returned `404`. The correct repository structure for Vercel's skill registry requires `--skill frontend-design` under `anthropics/skills`.
- **Impact:** AI agents following this specific "Known Good Pick" will fail at execution time, repeatedly hitting a 404 error.
- **Fix:** Change the instruction to: `npx skills add anthropics/skills --skill frontend-design`.

## Important Findings

### 3. Misnamed Skill Dependencies (rad-prompt-engineer vs rad-prompt-analyzer)
- **Symptom/Location:** `SKILL.md` (Step 1, Step 5, Step 11) and `proje-haritasi.md` explicitly reference `.claude/skills/rad-prompt-engineer/` and `.agents/skills/rad-prompt-engineer/`.
- **Evidence:** `Test-Path` confirms neither path exists. The actual skill in this workspace is `rad-prompt-analyzer`.
- **Impact:** The `template-builder` cannot adopt the required identity (Step 1) nor copy the correct skill (Step 5) because it's looking for the wrong directory name.
- **Fix:** Rename all instances of `rad-prompt-engineer` to `rad-prompt-analyzer` across `SKILL.md` and `proje-haritasi.md`.

### 4. Contradiction: DRY vs Required Duplication
- **Symptom/Location:** `blank-scaffold/docs/proje-haritasi.md` claims `.github/copilot-instructions.md` simply references `AGENTS.md` and "tekrar etmez" (does not repeat). However, `SKILL.md` (Step 6) explicitly states that DRY does *not* work for Copilot/Claude files and requires physical duplication of "Skill Check", "Working Directory", etc. `copilot-instructions.md` does indeed duplicate these.
- **Evidence:** Direct comparison between `proje-haritasi.md` and `SKILL.md`/`copilot-instructions.md`.
- **Impact:** Context confusion. The map doc provides incorrect architectural guidance, contradicting the hard-won lesson documented in `SKILL.md`.
- **Fix:** Update `proje-haritasi.md` to clarify that `copilot-instructions.md` *does* duplicate critical mandatory rules, per the architectural requirement, rather than claiming it doesn't.

### 5. Contradiction: Evasion vs Fingerprint Mimicking
- **Symptom/Location:** `blank-scaffold/.agents/skills/rad-web-scraping/references/discovery-and-extraction-patterns.md` recommends `curl_cffi` to mimic browser TLS fingerprints to bypass bot blocking. `SKILL.md` explicitly forbids bot-detection evasion.
- **Evidence:** The text states: "Mimics real browser TLS fingerprints. Use only to get past client fingerprinting..." which is fundamentally a bot-evasion technique, directly conflicting with the overarching ethical rule.
- **Impact:** A prompt analyst/agent will face conflicting instructions on whether using `curl_cffi` for impersonation is a violation of the golden rule.
- **Fix:** Either explicitly carve out an exception in the golden rule for "basic TLS impersonation (e.g., `curl_cffi`)", or remove the recommendation to bypass fingerprinting entirely.

## Optional/Advisory Findings

### 6. Git GC Defaults (Forensics Lens)
- **Symptom/Location:** `blank-scaffold/.agents/skills/rad-prompt-engineer/references/five-lenses.md` claims unreachable objects prune at 90 days (reflog) and 30 days (dangling).
- **Evidence:** Git defaults are `gc.reflogExpire = 90.days.ago`, `gc.reflogExpireUnreachable = 30.days.ago`, and `gc.pruneExpire = 2.weeks.ago`. 
- **Impact:** The claim is generally accurate for reflog expirations, but dangling commits without reflog references are technically pruned at 14 days by default. 
- **Fix:** Refine the text to mention the 14-day `gc.pruneExpire` default for fully dangling commits for maximum forensic accuracy.

## Summary of Fix Actions (For User Review)
1. Add `template-vars.json` to workspace or provide fallback.
2. Fix the Vercel `npx skills` command in `rad-skill-finder`.
3. Replace all `rad-prompt-engineer` mentions with `rad-prompt-analyzer`.
4. Update `proje-haritasi.md` to reflect the required duplication of rules.
5. Resolve the `curl_cffi` ethical conflict.
