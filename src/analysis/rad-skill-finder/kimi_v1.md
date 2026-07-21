# Five-Lens Analysis: `rad-skill-finder.md`

**Analyst:** Kimi Work  
**Target:** `src/rad-skill-finder.md` (Skill definition file)  
**Date:** 2026-07-19  
**Version:** v1  
**Lenses adopted:** Prompt Engineer & Analyst, Repo Auditor, DevOps/Config Engineer, Systems Forensics Analyst, Context Engineer

---

## OVERALL

`rad-skill-finder.md` is a well-structured skill that enforces a valuable meta-pattern: *check for an existing skill before writing non-trivial capability from scratch*. The progressive-disclosure shape is mostly correct (a concise `SKILL.md` with deep content under `references/*.md`), though **this file currently lacks any `references/` subdirectory**, making it a single monolithic file rather than the split pattern it advocates for others. The search order (local → `npx skills` → directory sites → awesome-lists → open web) is logically sound and correctly ordered by cost. The quality-bar heuristic (1K+ installs = trusted, <100 = cautious) and the installation safety rules (no `-y`, no `-g`, verify after install) are concrete and actionable.

**Key risks:**
1. The skill is self-described as learned from a past failure, yet it contains no formal test or verification protocol — it tells the user to "actually run it" without specifying *how* or *against what baseline*.
2. Several time-sensitive claims (install counts, site availability) have no freshness-check mechanism, making the skill silently stale over time.
3. Missing PRIORITIES section means conflicting instructions (e.g., "stop at step 2" vs. "proceed to step 5 for completeness") have no explicit resolution hierarchy.
4. The path pattern `spec-kits\*\.agents\skills\*` mixes regex-style escaping with glob semantics, which will behave differently across shells.

**Verdict:** The skill is effective for its primary purpose but has maintainability and robustness gaps that will grow as the `npx skills` ecosystem and the web directory landscape evolve. It needs a priorities section, a non-trivial definition, and clearer path conventions to be considered fully production-ready.

---

## CRITICAL

No critical findings. The skill does not introduce unsafe behavior, data-loss risk, or materially misleading instructions that would produce incorrect output.

---

## BUG

### [BUG-01] Path pattern uses regex-style escaping in a glob context

- **Category:** BUG
- **Lens(es):** Prompt Engineer & Analyst, DevOps/Config Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md`, line 61
- **Finding:** The local-workspace search pattern is written as `spec-kits\*\.agents\skills\*` and `.claude\skills\*`. The `\*` and `\.` are regex escape sequences, not standard glob syntax. In typical glob matching (used by `ls`, `find`, `rg`, or most AI-agent file tools), backslashes escape the asterisk into a literal `*`, which defeats the wildcard. In a regex context, `\.` matches a literal dot, but in a glob the dot is already literal. The intent is almost certainly `spec-kits/*/.agents/skills/*` or `spec-kits\*/.agents/skills/*` (Windows-backslash + glob), not regex escaping.
- **Evidence:**
  - Line 61: `spec-kits\*\.agents\skills\*` and `.claude\skills\*`
  - The pattern is presented as a file-system search path, not a regex.
- **Impact:** An agent using standard glob matching will fail to find skills under `spec-kits/` or `.claude/skills/`, silently falling through to the more expensive `npx skills` and web steps. The skill's primary purpose (preventing redundant work) is undermined at the very first step.
- **Recommendation:** Replace with unambiguous glob syntax. If targeting a Windows shell, write `spec-kits\*\.agents\skills\*` (single backslash, no dot-escape) or prefer forward-slash POSIX paths (`spec-kits/*/.agents/skills/*`) and note that the tool/agent should normalize separators. If the intent is truly regex, state that explicitly and name the tool/command that accepts regex.

---

## ERROR

### [ERROR-01] Install instruction claims project-local default but describes a convention that may not exist in the target template

- **Category:** ERROR
- **Lens(es):** Prompt Engineer & Analyst, DevOps/Config Engineer
- **Verification verdict:** PARTIALLY_VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md`, lines 194–200
- **Finding:** The skill states: "A single-file `SKILL.md` exceeding 250–350 lines is never accepted — even if the source came from the web/marketplace that way, split it into this pattern when adding it." It then says to follow "this workspace's progressive-disclosure convention." However, the skill is often called from a *different* template (e.g., `rad-template-builder` adding a skill to a newly generated project). That new project may not yet have the progressive-disclosure convention, or may use a different line-count threshold. The instruction treats the calling workspace's convention as universal, which is not guaranteed.
- **Evidence:**
  - Line 194: "following this workspace's progressive-disclosure convention: a short `SKILL.md` … with deep content under `references/*.md`"
  - Line 196: "A single-file `SKILL.md` exceeding 250–350 lines is never accepted"
- **Impact:** A skill installed into a foreign template may be split into a directory structure that the target template's generator does not expect, causing the installed skill to be invisible to the agent or broken by the next generator run.
- **Recommendation:** Change "this workspace's progressive-disclosure convention" to "the target template's convention, if known; otherwise default to the `SKILL.md` + `references/*.md` split." Also note that the 250–350 line threshold is a heuristic, not a hard rule, and should be adapted to the target's own style guide.

---

## MISSING

### [MISSING-01] "Non-trivial" is never defined

- **Category:** MISSING
- **Lens(es):** Prompt Engineer & Analyst, Context Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md`, lines 10–11, 30–32
- **Finding:** The skill's central trigger is "non-trivial capability." The document repeatedly warns against skipping the check for trivial actions, but never provides a concrete definition of "non-trivial." Without one, the agent must guess, which leads to inconsistent adoption (searching for a trivial `read` operation or skipping a complex `git rebase` workflow).
- **Evidence:**
  - Line 10: "Check here before writing any non-trivial capability from scratch"
  - Line 30: "Not every trivial action needs a full search"
- **Impact:** Inconsistent skill usage; the safety net the skill is meant to provide becomes unreliable.
- **Recommendation:** Add a bulleted list of concrete examples (e.g., "git automation, web scraping, CI/CD pipeline, database migration, cloud API integration" = non-trivial; "reading a file, running a known command, simple arithmetic" = trivial) or a decision rule (e.g., "if the task requires more than one tool call or a multi-step sequence, treat it as non-trivial").

### [MISSING-02] No PRIORITIES section for conflicting instructions

- **Category:** MISSING
- **Lens(es):** Prompt Engineer & Analyst
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md` (entire file)
- **Finding:** The skill contains multiple rules that can conflict: (a) "stop at step 2 if you find a 1K+ install skill" vs. (b) "if step 2 came up weak, proceed to step 3" vs. (c) "if nothing found anywhere, write it yourself." There is no explicit priority order for when these rules collide (e.g., a user who approves a step-3 candidate but a 1K+ skill also exists in step 2). Every skill in this workspace's kit includes a PRIORITIES section; this one is the only exception.
- **Evidence:** No PRIORITIES section found in the file; compare with `.agents/skills/rad-prompt-analyzer/SKILL.md` which has one.
- **Impact:** The agent may install a low-quality step-3 candidate even when a verified step-2 candidate exists, or may abandon the search prematurely.
- **Recommendation:** Add a PRIORITIES section (e.g., 1. Local verified match; 2. npx 1K+ official; 3. npx any verified; 4. Directory-site candidate; 5. Open-web candidate; 6. Write from scratch) and state that higher-priority findings override lower-priority ones unless the user explicitly overrides.

### [MISSING-03] No test or verification protocol for "write it yourself" fallback

- **Category:** MISSING
- **Lens(es):** Prompt Engineer & Analyst
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md`, lines 129–136
- **Finding:** The skill instructs: "verify it by actually running it before calling it done, and if verification required debugging something non-obvious, capture the corrected pattern into the calling project's own rules/reference docs." There is no test framework, no baseline, no success criteria, and no rollback plan. This is an unfulfillable instruction for an agent that cannot guarantee a live execution environment.
- **Evidence:**
  - Line 129: "verify it by actually running it"
  - Line 131: "capture the corrected pattern into the calling project's own rules/reference docs"
- **Impact:** The agent either skips verification (violating the skill) or attempts unsafe execution in an unsuitable environment. The instruction becomes either dead text or a risk.
- **Recommendation:** Replace with a structured test protocol: define a minimal test case, a success criterion, and an escape hatch ("if the environment does not support live execution, document the untested assumption and flag it for the user"). Also reference the project's existing test framework if one exists.

### [MISSING-04] No offline or degraded-mode handling

- **Category:** MISSING
- **Lens(es):** Context Engineer, DevOps/Config Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md` (entire file)
- **Finding:** All five search steps assume network access and external tool availability. If the agent is offline, `npx` is unavailable, or the web sites are down, the skill provides no fallback: it does not say "use only local skills" or "defer the task until connectivity is restored."
- **Impact:** Offline sessions produce unnecessary error noise, or the agent may stall indefinitely attempting unreachable web steps.
- **Recommendation:** Add a short "Degraded mode" paragraph: if `npx` or web is unreachable, limit search to local workspace only and inform the user that the result may be incomplete.

### [MISSING-05] No retry, backoff, or rate-limit strategy for external sources

- **Category:** MISSING
- **Lens(es):** DevOps/Config Engineer, Context Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md`, lines 138–141, 91–99
- **Finding:** The skill notes that `mcpmarket.com` and `skills.rest` return 429/403, but the only response is "don't rely on them, move to an alternative." There is no retry logic, no exponential backoff, no rate-limit detection, and no instruction to slow down before hitting a third-party site again. This is a recipe for getting the agent's IP temporarily blocked.
- **Evidence:**
  - Line 138: "Known blocked/unreachable sources: `mcpmarket.com` and `skills.rest` consistently return 429/403"
  - No retry or backoff mentioned anywhere.
- **Impact:** Aggressive sequential or parallel requests to directory sites can trigger rate limits, causing failures that look like "no skills found" rather than "network throttled."
- **Recommendation:** Add a minimum delay between external requests (e.g., 1–2 seconds) and a per-site retry limit (e.g., 2 retries with exponential backoff). State that 429/403 should be treated as "site temporarily unavailable" rather than "site has no data."

### [MISSING-06] No uninstall / rollback instructions for a bad skill installation

- **Category:** MISSING
- **Lens(es):** Prompt Engineer & Analyst, DevOps/Config Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md` (entire file)
- **Finding:** The skill covers installation in detail but never mentions how to remove a skill if the integrity check fails after install, if the skill conflicts with existing rules, or if the user changes their mind. The `npx skills remove` command exists (confirmed by Vercel docs) but is not referenced.
- **Impact:** A user who approves a bad install has no guided path to undo it; they must know `npx skills remove` independently.
- **Recommendation:** Add a one-line fallback: "If the installed skill causes conflicts or fails the integrity check, remove it with `npx skills remove <skill-name>` before proceeding."

---

## WARNING

### [WARNING-01] Time-sensitive install-count claim may be stale

- **Category:** WARNING
- **Lens(es):** Repo Auditor
- **Verification verdict:** VERIFIED
- **Evidence type:** executed/observed-this-session (web search)
- **Location:** `src/rad-skill-finder.md`, line 69
- **Finding:** The skill states "410,000+ total installs" for the `npx skills` ecosystem. A live web search of `skills.sh` and related sources (2026-06/07) shows the most popular individual skill (`find-skills` by vercel-labs) alone has 1.8M+ installs, and the leaderboard indexes 589,448+ total skills. The 410K figure likely dates to an earlier snapshot of the ecosystem and is now materially understated.
- **Evidence:**
  - `skills.sh` leaderboard (via web search, 2026-06-29): `find-skills` at 1.8M+ installs; total indexed skills at 589,448+.
  - `rad-skill-finder.md` line 69: "410,000+ total installs"
- **Impact:** Users may underestimate the maturity and breadth of the ecosystem, leading to unnecessary skepticism toward `npx skills` candidates.
- **Recommendation:** Update the number to a current figure or replace the hard number with a link to `skills.sh/leaderboard` and a qualifier ("as of the latest leaderboard"). Schedule a periodic review of this figure.

### [WARNING-02] Third-party directory sites are unsupported and may drift or vanish

- **Category:** WARNING
- **Lens(es):** DevOps/Config Engineer, Repo Auditor
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md`, lines 91–99
- **Finding:** Step 3 relies on four unofficial sites (`claudeskills.info`, `claudemarketplaces.com`, `awesomeclaude.ai`, `openskills.cc`). None of these are operated by Vercel/Anthropic/Microsoft. Their availability, data quality, and update cadence are unguaranteed. The skill already acknowledges two blocked sources but does not flag the remaining four as similarly fragile.
- **Evidence:**
  - Lines 91–99: four parallel third-party directory requests.
  - Lines 138–141: only `mcpmarket.com` and `skills.rest` listed as blocked.
- **Impact:** If one or more of the four sites goes offline or changes its API, the skill will produce silent gaps or errors without a clear signal to the user.
- **Recommendation:** Add a blanket caveat before step 3: "These sites are community-maintained and may change or become unavailable; treat their results as supplementary, not authoritative." Also add a fallback: if all four fail, escalate to the awesome-lists step immediately rather than trying again.

### [WARNING-03] Path pattern may behave differently across Windows/POSIX/glob engines

- **Category:** WARNING
- **Lens(es):** DevOps/Config Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md`, line 61
- **Finding:** As noted in BUG-01, the mixed backslash/escaped-glob pattern will be interpreted differently by `cmd.exe`, PowerShell, bash, ripgrep, and the various AI-agent file tools. A glob that works in Cursor may fail in Claude Code or Kimi Work depending on the underlying glob engine.
- **Impact:** Cross-platform inconsistency; the skill's local-search step is non-portable.
- **Recommendation:** Test the pattern against the target agent's actual file tool, or provide two variants (Windows and POSIX) with a platform-detection rule.

---

## ADVISORY

### [ADVISORY-01] Output format could be more structured for downstream consumption

- **Category:** ADVISORY
- **Lens(es):** Prompt Engineer & Analyst
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md`, lines 153–167
- **Finding:** The Output section lists free-form bullets (Source, Description, Quality signal). This is human-readable but not machine-parseable. If a calling skill (e.g., `rad-template-builder`) wants to programmatically select the best candidate, it must parse prose.
- **Impact:** Minor; mainly affects automation and downstream skill integration.
- **Recommendation:** Provide an optional structured schema (e.g., a markdown table or a JSON-like fenced block) alongside the prose, so that automated callers can extract fields reliably.

### [ADVISORY-02] Integrity check is weaker than available alternatives

- **Category:** ADVISORY
- **Lens(es):** Prompt Engineer & Analyst, Context Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md`, lines 202–210
- **Finding:** The integrity check is manual ("read the content, check for hidden instructions, compare line count"). It explicitly says it is "not as strict as `autoskills.sh`'s SHA-256 verification." For a skill that installs executable instructions into the agent's context window, this is a deliberate but notable security trade-off.
- **Impact:** A malicious or compromised skill could slip past the manual check if the reviewer is inattentive or the payload is obfuscated.
- **Recommendation:** If the target environment supports it, suggest fetching a known-good checksum from a separate trusted channel (e.g., the source repo's release assets) and comparing it, or at least using `git verify-commit` if the source is a signed tag.

### [ADVISORY-03] Single monolithic file violates its own progressive-disclosure advice

- **Category:** ADVISORY
- **Lens(es):** Prompt Engineer & Analyst, DevOps/Config Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md` (entire file)
- **Finding:** The skill advocates splitting skills into `SKILL.md` + `references/*.md` when they exceed 250–350 lines. This file is 222 lines — below the threshold, but it contains large, reference-grade sections (Known good picks, Known false positives, Search order, Installation, Integrity check) that would benefit from being referenced rather than inline. A calling agent that only needs the "When to use" trigger does not need the full installation manual in context.
- **Impact:** Every invocation of this skill loads the full 222-line text, consuming context budget that could be used for the actual task.
- **Recommendation:** Split the long reference sections into `references/search-sources.md` and `references/install-guide.md`, keeping only the trigger conditions and the search-order summary in `SKILL.md`.

---

## ADDITION

### [ADDITION-01] Retry/backoff policy for external web requests

- **Proposed content:** A 3-line rule: "Wait 1–2 seconds between external requests; on 429/403, wait 5 seconds and retry up to 2 times; if still failing, mark the source as temporarily unreachable and proceed."
- **Sources that raised it:** DevOps/Config Engineer lens, Context Engineer lens.
- **Gap it fills:** Prevents rate-limit-induced failures and silent data gaps.
- **Gap is real?** Yes — confirmed by the existing "Known blocked" section, which shows the problem is already observed but not systematically handled.
- **Recommendation:** ACCEPT (small addition, high safety value).

### [ADDITION-02] Explicit dependency pre-check before installation

- **Proposed content:** Before running `npx skills add`, verify `node` and `npx` are available. If not, skip step 2 and jump to step 3 with a visible note, rather than letting the command fail silently.
- **Sources that raised it:** DevOps/Config Engineer lens.
- **Gap it fills:** Avoids false negatives in the search pipeline when the environment lacks Node.js.
- **Gap is real?** Yes — the file already mentions this case (line 82: "If `npx` fails outright … skip straight to step 3"), but it does not say *how* to detect that failure proactively.
- **Recommendation:** ACCEPT (add a one-line pre-check rule).

### [ADDITION-03] Skill-comparison rubric for multiple candidates

- **Proposed content:** A short rubric (install count, last update, official vs. community, license, dependencies) to use when step 2 or 3 returns more than one candidate.
- **Sources that raised it:** Prompt Engineer & Analyst lens.
- **Gap it fills:** The skill says "compare what comes back and recommend the highest quality signal" but provides no concrete comparison framework.
- **Gap is real?** Yes — the "Quality signal" paragraph is vague ("concrete number where possible; otherwise the official/community distinction").
- **Recommendation:** ACCEPT (add a 5–6 line comparison rubric).

### [ADDITION-04] Rollback / uninstall reference

- **Proposed content:** Add `npx skills remove <skill-name>` to the Installation section as a safety valve.
- **Sources that raised it:** Prompt Engineer & Analyst lens, DevOps/Config Engineer lens.
- **Gap it fills:** No guided undo path for a bad installation.
- **Gap is real?** Yes — confirmed by MISSING-06.
- **Recommendation:** ACCEPT (one line).

---

## REMOVAL / MERGE

### [REMOVAL-01] "Learned the hard way" anecdote (lines 13–15)

- **Target content:** "This was learned the hard way: the first live test of this workflow asked for a GitHub repo clone/update script, and the capability got written from general knowledge without this skill ever being consulted — exactly the case it exists to prevent."
- **Rationale for removing/merging:** Motivational anecdotes have no behavioral instruction value. They consume tokens without controlling the agent's actions. The preceding sentence ("Confidence isn't the bar; 'does a maintained skill already exist for this' is") already conveys the same rule without the story.
- **Expected impact:** No behavioral change; slight token savings and improved scannability.
- **Dependencies and risks:** None. The anecdote is not referenced elsewhere.
- **Recommendation:** REMOVE.

### [REMOVAL-02] Search order steps 3 and 4 could be merged

- **Target content:** Step 3 (four directory sites) and step 4 (two GitHub awesome-lists).
- **Rationale for removing/merging:** All six sources are community-curated skill directories. The distinction between "directory sites" and "awesome-lists" is organizational, not functional. Merging them into one "Community directories & awesome-lists" step reduces the cognitive load of a five-step pipeline to four steps without losing any source.
- **Expected impact:** Simpler mental model; same coverage.
- **Dependencies and risks:** None. The search logic is unchanged; only the numbering is affected.
- **Recommendation:** MERGE (relabel steps 3–4 as a single combined step).

---

## DISCARDED

### [DISCARDED-01] Claim that `npx skills find <topic>` does not exist

- **Original claim:** (Internal hypothesis during analysis) The `npx skills find` command might be a non-existent CLI subcommand.
- **Which source raised it:** Prompt Engineer & Analyst lens (initial static review).
- **Discard rationale:** Directly contradicted by Vercel's official `vercel-labs/skills` README, which lists `npx skills find [query]` as a supported command for interactive or keyword search.
- **Counter-evidence:** `vercel-labs/skills` README (2026-06-29): "`npx skills find [query]` — Search for skills interactively or by keyword."
- **Final verdict:** REFUTED.

### [DISCARDED-02] Claim that `npx skills add <owner/repo> --skill <skill-name>` syntax is invalid

- **Original claim:** (Internal hypothesis during analysis) The `--skill` flag might not be accepted by the `npx skills add` command.
- **Which source raised it:** Prompt Engineer & Analyst lens (initial static review).
- **Discard rationale:** Directly contradicted by Vercel's official documentation and multiple third-party tutorials, all showing `npx skills add <owner/repo> --skill <name>` as the correct syntax for installing a specific skill from a multi-skill repo.
- **Counter-evidence:** `vercel-labs/skills` README and CSDN tutorial (2026-04-23): `npx skills add vercel-labs/agent-skills --skill frontend-design -a kimi-cli -y`.
- **Final verdict:** REFUTED.

---

## Summary Counts

| Category | Count |
|---|---|
| OVERALL | 1 |
| CRITICAL | 0 |
| BUG | 1 |
| ERROR | 1 |
| MISSING | 6 |
| WARNING | 3 |
| ADVISORY | 3 |
| ADDITION | 4 (all ACCEPT) |
| REMOVAL / MERGE | 2 (1 REMOVE, 1 MERGE) |
| DISCARDED | 2 (both REFUTED) |

---

*End of analysis. No file was modified; all findings are proposals pending user approval per the Revision Discipline rule.*
