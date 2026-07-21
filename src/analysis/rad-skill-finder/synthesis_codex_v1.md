# Synthesis Analysis — `rad-skill-finder`

**Reviewer:** codex · **Run:** synthesis v1 · **Date:** 2026-07-19  
**Target:** `src/rad-skill-finder.md` (222 lines, 11,536 bytes)  
**Prior analyses reconciled:** `src/analysis/claude_v1.md`,
`src/analysis/claude_v2.md`  
**Mode:** Analysis — no rewrite or target-file modification  
**Evidence scope:** current workspace files, Context7's current
`/vercel-labs/skills` documentation, and read-only web retrieval performed
this session

## OVERALL — Genel Değerlendirme

The skill has a strong core: it states when discovery is mandatory, searches
cheap/local sources before expensive external sources, separates recommendation
from installation, requires explicit installation approval, and requires an
integrity read before trusting copied content. Those controls materially reduce
duplicate capability work and unsafe installation.

Material revision is nevertheless needed. The file embeds operational commands,
source availability, ecosystem totals, and agent counts as durable prose. Several
of those facts are already wrong, and the file has no freshness policy even though
its own Honesty section requires current, source-derived statistics. Two internal
routing gaps can also make the search stop too early or leave it without a defined
next step.

No Critical finding survives synthesis. Claude v2's Critical escalation depended
on an outside-workspace four-copy propagation topology that could not be reproduced
within the authorized/current workspace. The underlying broken command is fully
verified and remains an Error.

**Finding counts:** 0 Critical · 0 Bug · 4 Error · 2 Missing · 1 Warning ·
2 Advisory · 6 prior claims discarded or narrowed.

## ERROR — İçerik/Mantık Hataları

### [ERROR-1] The known-good `frontend-design` install command targets a nonexistent repository

- **Category:** ERROR
- **Lens(es):** Prompt Engineer & Analyst, Repo Auditor
- **Verification verdict:** VERIFIED
- **Evidence type:** executed/observed-this-session
- **Location:** `src/rad-skill-finder.md:48-50, 176-179`
- **Finding:** The known-good pick instructs
  `npx skills add anthropics/frontend-design`, but the CLI interprets the
  two-segment shorthand as `owner/repo`; `anthropics/frontend-design` returns
  HTTP 404. The official skill is under
  `anthropics/skills/skills/frontend-design`. The file's own Installation
  section already documents the valid `owner/repo --skill <name>` form.
- **Evidence:** The current [Vercel Skills CLI documentation](https://github.com/vercel-labs/skills)
  documents `owner/repo`, a direct repository path, or `--skill`; the
  [official Anthropic skill](https://github.com/anthropics/skills/tree/main/skills/frontend-design)
  exists, while [`anthropics/frontend-design`](https://github.com/anthropics/frontend-design)
  returns 404.
- **Impact:** The skill's fast path fails at the installation step for one of
  its two known-good domains. It also contradicts the verified syntax later in
  the same file.
- **Recommendation:** Replace the command with
  `npx skills add anthropics/skills --skill frontend-design` (or the currently
  documented `anthropics/skills@frontend-design` shorthand) and keep the
  command in one canonical Installation section rather than duplicating it in
  Known good picks.

### [ERROR-2] Several embedded ecosystem facts are currently false or unsupported

- **Category:** ERROR
- **Lens(es):** Repo Auditor, Context Engineer, Prompt Engineer & Analyst
- **Verification verdict:** PARTIALLY_VERIFIED
- **Evidence type:** executed/observed-this-session
- **Location:** `src/rad-skill-finder.md:69-70, 91-96, 110-112, 220-222`
- **Finding:** The statistics block mixes still-correct values with stale or
  uncorroborated ones. Current checks produced:

  | Target claim | Current observation | Verdict |
  |---|---|---|
  | `410,000+` total installs | skills.sh shows `932,575` all-time installs | REFUTED / stale |
  | `17 agent tools` | official CLI README says four named agents “and 69 more” (73 total); Context7 summarizes this as 70+ | REFUTED / stale |
  | `12,980+` at claudeskills.info | site still shows `12,980+` | CONFIRMED |
  | `23,400+` at claudemarketplaces.com | site still shows `23,400+` | CONFIRMED |
  | `169` at awesomeclaude.ai | site still shows `169` | CONFIRMED |
  | `1,873` at openskills.cc | site shows `1,849` | REFUTED / stale |
  | `1000+` for ComposioHQ | repository README still says `1000+` | CONFIRMED |
  | `1497+` for VoltAgent | current primary source says only `1000+`; exact `1497+` was not reproducible | UNCORROBORATED; the anti-AI-slop characterization is CONFIRMED |

- **Evidence:** Current primary pages: [skills.sh](https://www.skills.sh/),
  [Vercel Skills](https://github.com/vercel-labs/skills),
  [Claude Skills Info](https://claudeskills.info/),
  [Claude Marketplaces](https://claudemarketplaces.com/),
  [Awesome Claude](https://awesomeclaude.ai/awesome-claude-skills),
  [Open Skills](https://openskills.cc/skills),
  [ComposioHQ list](https://github.com/ComposioHQ/awesome-claude-skills), and
  [VoltAgent list](https://github.com/VoltAgent/awesome-agent-skills).
- **Impact:** A model can repeat stale figures as current, directly violating
  the file's own rule to report exact statistics from their source. The wrong
  tool count also materially understates CLI compatibility.
- **Recommendation:** Do not store live totals in the skill. Retrieve them when
  producing a recommendation; retain only stable qualitative labels. Keep the
  `1K+` / under-100 quality heuristic because the current upstream
  `find-skills` skill still states it, but identify it as upstream guidance
  rather than an eternal local constant.

### [ERROR-3] The “blocked/unreachable” cache is false in the current retrieval environment

- **Category:** ERROR
- **Lens(es):** Context Engineer, Repo Auditor
- **Verification verdict:** VERIFIED
- **Evidence type:** executed/observed-this-session
- **Location:** `src/rad-skill-finder.md:138-141`
- **Finding:** The file says `mcpmarket.com` and `skills.rest` consistently
  return 429/403 and must not be relied on. Both sites returned usable HTML in
  this session.
- **Evidence:** [MCP Market](https://mcpmarket.com/) returned its current
  marketplace page; [skills.rest](https://skills.rest/) returned its Agent
  Skills Library page. This directly disproves the unconditional word
  “consistently,” even if another tool or network may still be blocked.
- **Impact:** The skill permanently excludes sources that are currently
  reachable. Because availability is tool-, network-, and time-dependent, the
  cache can silently reduce discovery coverage.
- **Recommendation:** Replace the hard ban with an environment-scoped fallback:
  attempt once, record the observed status for the current run, and move on
  without retry loops when blocked. If a persistent note is kept, add tool name
  and last-verified date.

### [ERROR-4] Step 2's stop condition and Step 3's continue condition are not exhaustive

- **Category:** ERROR
- **Lens(es):** Prompt Engineer & Analyst
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md:76-90`
- **Finding:** Step 2 stops for a `1K+` or official-source strong match. Step 3
  proceeds only when Step 2 found nothing or its *only* candidate is under 100
  installs from an unknown source. At least two states have no instruction:
  a 100–999-install non-official candidate, and multiple sub-100 unknown
  candidates.
- **Evidence:** The continue rule is not the logical negation of the stop rule;
  the heading's broad “weak/empty” wording also disagrees with the narrower body.
- **Impact:** Equivalent searches can stop or continue inconsistently depending
  on model interpretation, especially in the common mid-popularity community
  case.
- **Recommendation:** Define one predicate once: stop only when at least one
  candidate meets the stated strong-match test; otherwise continue to Step 3.
  State how to rank multiple weak candidates.

## MISSING — Eksik Unsurlar

### [MISSING-1] “Covers this topic” has no completeness test or partial-match branch

- **Category:** MISSING
- **Lens(es):** Prompt Engineer & Analyst, Context Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md:60-65`
- **Finding:** The local-search step says to stop when anything “covers this
  topic,” but does not define sufficient coverage or what happens when a skill
  covers only part of the requested capability.
- **Evidence:** No later section supplies a coverage checklist, partial-match
  label, or remainder-search branch.
- **Impact:** A stub or partial local skill can terminate discovery while leaving
  the uncovered portion to be written from scratch—the failure the skill is
  intended to prevent.
- **Recommendation:** Require an end-to-end capability match before stopping.
  For partial matches, report the covered and uncovered requirements separately
  and continue the search only for the uncovered remainder.

### [MISSING-2] `npx` failure handling covers only a missing Node.js runtime

- **Category:** MISSING
- **Lens(es):** Prompt Engineer & Analyst, DevOps/Config Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md:82-85`
- **Finding:** The fallback explicitly handles “Node.js not installed,” but not
  registry/network failure, CLI resolution failure, permission denial, timeout,
  or malformed output.
- **Evidence:** No general rule distinguishes “the search returned no candidate”
  from “the search command did not complete successfully.”
- **Impact:** Infrastructure failure can be misreported as “nothing found,” or
  the workflow can stop without reaching the directory fallbacks.
- **Recommendation:** State that every execution failure is an unknown result,
  never a negative search result; report the failure reason and continue to
  Step 3 unless a safe, bounded retry is justified.

## WARNING — Uyarılar

### [WARNING-1] Volatile external knowledge has no freshness/invalidation policy

- **Category:** WARNING
- **Lens(es):** Context Engineer, Repo Auditor
- **Verification verdict:** VERIFIED
- **Evidence type:** executed/observed-this-session
- **Location:** `src/rad-skill-finder.md:69-70, 91-96, 110-112, 138-141, 220-222`
- **Finding:** Counts, supported-agent totals, and reachability failures are
  stored without an as-of date, refresh interval, or “verify before use” marker.
  ERROR-2 and ERROR-3 show that this risk has already materialized for several
  entries.
- **Evidence:** Some figures remain correct while others changed in both
  directions; two formerly blocked sources are reachable now. This pattern is
  consistent with independent external sources changing at different rates,
  not one synchronized “root-source collapse.”
- **Impact:** Future readers cannot distinguish stable guidance from a historical
  snapshot, so stale facts repeatedly re-enter model context as if current.
- **Recommendation:** Prefer live lookup for operational facts. Where caching is
  useful, record source, retrieval tool/environment, last-verified date, and a
  re-check trigger appropriate to the fact's volatility.

## ADVISORY — İyileştirme Tavsiyeleri

### [ADVISORY-1] Move late-stage source catalogs and installation mechanics behind progressive disclosure

- **Category:** ADVISORY
- **Lens(es):** Context Engineer, Prompt Engineer & Analyst
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md:87-151, 169-215`
- **Finding:** The 222-line entry file includes directory catalogs, negative
  caches, false positives, detailed installation mechanics, and integrity
  instructions even though many runs stop at the local or `npx` tier.
- **Evidence:** The file itself requires splitting imported single-file skills
  beyond 250–350 lines (`:197-200`) and endorses progressive disclosure.
- **Impact:** No present behavioral defect, but invoked runs pay context cost for
  late-stage material that is often unused, and volatile facts are harder to
  isolate and refresh.
- **Recommendation:** Keep triggers, routing, approval, and the quick decision
  tree in `SKILL.md`; move external-source details and installation/integrity
  mechanics into focused `references/` files loaded only when those stages are
  reached.

### [ADVISORY-2] Bound the deep-search tail and per-result verification

- **Category:** ADVISORY
- **Lens(es):** Context Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** static-review-based
- **Location:** `src/rad-skill-finder.md:87-125`
- **Finding:** Steps 3–5 define several source requests and per-result fetches but
  do not cap candidates, slug variants, retries, elapsed time, or total requests.
- **Evidence:** “A couple of plausible slug variants” and “verify results with
  WebFetch” have no candidate limit or termination rule.
- **Impact:** An obscure topic can consume disproportionate time and context
  without improving the eventual recommendation.
- **Recommendation:** Use one pass per tier, verify only the top N candidates
  (for example 3), and stop after the first tier yields a strong match or after
  all tiers complete one bounded pass.

## REMOVAL / MERGE — Silme/Birleştirme Adayları

### [REMOVAL-1] Remove hardcoded live totals from the durable skill text

- **Target content:** Exact totals at `src/rad-skill-finder.md:69-70,
  91-96, 110-112`.
- **Rationale:** They are retrieved facts, not durable workflow controls; three
  are already wrong and one exact count is not reproducible from its primary
  source.
- **Expected impact:** No loss of routing behavior. Recommendations become more
  accurate because counts are collected from sources at run time.
- **Dependencies and risks:** Preserve stable qualitative labels (official,
  broad, curated, community) and the currently upstream-backed quality heuristic.
- **Recommendation:** **REMOVE** exact totals; fetch and cite them only in the
  run output when they help compare candidates.

### [MERGE-1] Merge stop/continue logic into one strong-match predicate

- **Target content:** Step 2 stop rule (`:79-81`) and Step 3 trigger (`:87-90`).
- **Rationale:** The two independently worded conditions leave uncovered states.
- **Expected impact:** Deterministic routing for zero, one, or multiple weak
  candidates.
- **Dependencies and risks:** Preserve official-source precedence and the current
  upstream 1K+/under-100 quality guidance.
- **Recommendation:** **MERGE** into one predicate and reference its negation for
  Step 3.

## DISCARDED — Elenen Önceki Bulgular

### [DISCARDED-1] “The broken command replicates into every new template”

- **Original claim:** Claude v2 CRITICAL-1; four copies exist and a blank
  scaffold propagates the defect to every future template.
- **Source:** `src/analysis/claude_v2.md`.
- **Discard rationale:** The claimed topology is outside the current workspace
  and could not be reproduced within the authorized analysis scope. Current
  workspace inventory contains the project-local skill plus the staged target,
  whose differences are deliberate project/workspace scoping adaptations.
- **Counter-evidence:** This workspace is not a Git repository, and contains no
  referenced blank-scaffold propagation path. The underlying command defect is
  retained independently as ERROR-1.
- **Final verdict:** **UNVERIFIABLE** (Critical escalation only).

### [DISCARDED-2] “Three variants exist”

- **Original claim:** Claude v1 W4 counted three copies.
- **Source:** `src/analysis/claude_v1.md`.
- **Discard rationale:** Claude v2 already superseded the count with four in its
  broader environment; neither external count describes the current workspace
  inventory.
- **Counter-evidence:** Current in-scope file search finds one live project-local
  `.agents/skills/rad-skill-finder/SKILL.md` plus the staging input.
- **Final verdict:** **STALE_READ** / scope mismatch.

### [DISCARDED-3] “All eight hardcoded statistics are decaying through one root-source collapse”

- **Original claim:** Claude v1 W1.
- **Source:** `src/analysis/claude_v1.md`.
- **Discard rationale:** The statistics come from independent sources and do not
  change together; several remain exact today.
- **Counter-evidence:** Three directory counts and the Composio `1000+` claim are
  currently confirmed, while other values drifted independently.
- **Final verdict:** **REFUTED** as a single-root claim; narrowed structural risk
  retained in WARNING-1.

### [DISCARDED-4] “The recommended awesome-lists conflict with the 100k-star suspicion rule”

- **Original claim:** Claude v2 WARNING-2.
- **Source:** `src/analysis/claude_v2.md`.
- **Discard rationale:** The rule concerns anomalous 100k+ counts for an unknown
  repository. The named lists are known organizations and current observed counts
  are below the example threshold; the finding changed both predicates.
- **Counter-evidence:** Current primary GitHub pages identify ComposioHQ and
  VoltAgent and describe the lists as curated.
- **Final verdict:** **REFUTED**.

### [DISCARDED-5] “The blocked-source cache is currently correct”

- **Original claim:** Claude v2 WARNING-3 reported 429/403 for the two sites.
- **Source:** `src/analysis/claude_v2.md`.
- **Discard rationale:** Availability changed or differs by retrieval environment.
- **Counter-evidence:** Both sites returned usable content in this session; see
  ERROR-3.
- **Final verdict:** **STALE_READ**.

### [DISCARDED-6] Description overlap with an external `rad-template-builder`

- **Original claim:** Claude v1 A3.
- **Source:** `src/analysis/claude_v1.md`.
- **Discard rationale:** The compared external skill is not in the current
  workspace, so its current description and selection behavior were not available
  for direct verification.
- **Counter-evidence:** None sufficient in the authorized scope; a prior report's
  quotation is not source evidence.
- **Final verdict:** **UNVERIFIABLE**.

## Recommended action order

1. Correct ERROR-1's install command.
2. Remove or live-resolve the stale facts in ERROR-2 and replace ERROR-3's hard
   block with a current-run probe.
3. Resolve ERROR-4 and MISSING-1 together with one complete strong/partial/weak
   match decision rule.
4. Add MISSING-2's general command-failure branch.
5. Apply the progressive-disclosure and request-budget advisories when next
   restructuring the skill.

## Honesty / method notes

- The target and both prior reports were read in full once. Later local checks
  were targeted line searches, hashes, inventory, and a no-index diff.
- CLI syntax and supported-agent claims were checked against current Context7
  documentation for `/vercel-labs/skills` and the official repository.
- External counts and reachability are observations from this session, not
  permanent truths. They are cited precisely to avoid repeating the target's
  freshness defect.
- `git status` returned “not a git repository”; no history-dependent claim is
  presented as verified.
- No target, skill, config, or external file was modified. This report is the
  sole output artifact for the run.
