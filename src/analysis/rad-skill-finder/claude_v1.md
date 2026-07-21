# Analysis — `rad-skill-finder` SKILL.md

**Reviewer:** claude (Opus 4.8) · **Run:** v1 · **Date:** 2026-07-19
**Target:** `src/SKILL.md` (222 lines, byte-identical to
`<workspace>/.claude/skills/rad-skill-finder/SKILL.md` — verified via `diff`)
**Lenses applied:** all five (Prompt Engineer & Analyst, Repo Auditor,
DevOps/Config Engineer, Systems Forensics Analyst, Context Engineer)
**Mode:** Analysis (no rewrite — "analiz et" maps to Analysis per
`prompt-engineer-analyst.md` WORK MODES)

---

## Overall assessment

The skill is structurally sound: clear trigger conditions, an explicit
cheapest-first search order, a hard no-install-without-approval rule, an
integrity check, and an honesty section. Its instruction hierarchy and
scope boundaries are better defined than most skills of this size.

The defects are concentrated in one place: **the skill hardcodes
external-world facts (install counts, tool counts, repo slugs, install
commands) that have measurably drifted since they were written**, and it
does so while its own Honesty section forbids exactly that practice.
One of those hardcoded facts is now an outright broken command.

A second, independent problem is structural: three variants of this skill
exist in the workspace with no declared source of truth, so every fix
below has to be applied three times by hand.

Verified this session: 4 external claims checked against live sources
(2 refuted, 1 confirmed, 1 confirmed); 8 further numeric claims left
unchecked and marked STALE. Local filesystem claims verified directly.

---

## Missing

### M1 — No definition of what counts as "covers this topic"
*Lenses: Prompt Engineer & Analyst, Context Engineer*

`SKILL.md:60-65` (step 1) says: *"does anything … already cover this
topic? If so, recommend it and **stop**"*. `SKILL.md:79-81` (step 2) has
the same stop-on-match shape. Nowhere does the skill define the match
threshold.

**Behavioral impact:** a partial match has no defined handling. A local
skill that covers 40% of the requested capability satisfies the literal
reading of "covers this topic", terminates the search at step 1, and the
remaining 60% gets written from scratch anyway — which is the exact
failure the skill exists to prevent (`SKILL.md:12-16`). A stub or
placeholder local skill has the same terminating effect.

**Recommended correction:** state a threshold and a partial-match branch,
e.g. *"stop only if the local skill covers the capability end-to-end;
if it covers it partially, report the gap explicitly and continue to
step 2 for the remainder."*

### M2 — No re-check trigger on the negative caches
*Lenses: Context Engineer (dimension 9, staleness/invalidation)*

`SKILL.md:138-151` records two negative caches — "Known blocked/
unreachable sources" (`mcpmarket.com`, `skills.rest` return 429/403) and
"Known false positives". Neither carries a last-verified date or a
re-check interval.

**Behavioral impact:** a source that has since fixed its bot protection
stays permanently excluded, with no mechanism that would ever discover
that. Negative caches are the class of content most likely to be wrong
later and least likely to be noticed.

**Recommended correction:** add a last-verified stamp per entry plus a
"re-check if older than N months" rule, per the memory-architecture
guidance in `context-engineer.md:118-126`.

---

## Error

### E1 — The `frontend-design` install command is wrong and will fail
*Lenses: Repo Auditor (REFUTED), Prompt Engineer & Analyst (internal conflict)*

`SKILL.md:47-50`:

> *"`anthropics/frontend-design`, official Anthropic skill … Install:
> `npx skills add anthropics/frontend-design`."*

**Evidence:**
- `GET https://api.github.com/repos/anthropics/skills/contents/skills` →
  returns `frontend-design` among 17 entries. The skill **does** exist,
  and it **is** official Anthropic — that half of the claim is CONFIRMED.
- There is no repo at `anthropics/frontend-design`. Only
  `anthropics/skills` resolves (`api.github.com/repos/anthropics/skills`
  → `"full_name": "anthropics/skills"`).
- The CLI's own README (`raw.githubusercontent.com/vercel-labs/skills/main/README.md`)
  documents `npx skills add <owner/repo>` with `--skill <name>` as a
  separate flag, and gives `npx skills add vercel-labs/agent-skills
  --skill frontend-design` as its worked example. No bare
  `owner/skill-name` form is documented.

**Verdict:** REFUTED. The command as written targets a nonexistent
repository.

**Internal conflict:** this contradicts the skill's own documented syntax
54 lines further down at `SKILL.md:177` (`npx skills add <owner/repo>
--skill <skill-name>`), which is correct.

**Correction:** `npx skills add anthropics/skills --skill frontend-design`.

*(Cross-check, CONFIRMED: the other install example at `SKILL.md:179`,
`npx skills add vercel-labs/skills --skill find-skills`, is correct —
`api.github.com/repos/vercel-labs/skills/contents/skills` returns exactly
one entry, `find-skills`.)*

### E2 — "supports 17 agent tools" understates by ~4x
*Lens: Repo Auditor (REFUTED)*

`SKILL.md:70-71` claims the ecosystem *"supports 17 agent tools (Claude
Code, Cursor, Codex, Copilot, Windsurf, Gemini, Cline...)"*.

**Evidence:** the current `vercel-labs/skills` README states *"Supports
OpenCode, Claude Code, Codex, Cursor, and 69 more"* — i.e. 73.

**Verdict:** REFUTED as of 2026-07-19 (was presumably accurate when
written). Low behavioral impact on its own — it does not change what the
skill does — but see the W1 pattern.

---

## Warning

### W1 — Hardcoded volatile statistics, contradicting the skill's own Honesty rule
*Lenses: Repo Auditor (cross-claim pattern: root-source collapse), Prompt Engineer & Analyst (conflict)*

`SKILL.md:221-222` states: *"Report install/star-count statistics
directly from their source — never estimate or round."* The skill body
then hardcodes eight such statistics:

| Line | Claim | Status this session |
|---|---|---|
| 70 | "410,000+ total installs" | **STALE** — skills.sh currently reports **941,689** all-time installs (~2.3x growth) |
| 71 | "supports 17 agent tools" | **REFUTED** — see E2 (73) |
| 70 | "MIT licensed" | **CONFIRMED** — `package.json` of `vercel-labs/skills` has `"license": "MIT"` (note: `vercel-labs/agent-skills`, the *content* repo, reports `"license": null` — the claim holds for the CLI, not necessarily the skill collection) |
| 91 | `claudeskills.info` "12,980+ skills" | STALE — not re-checked this session |
| 92 | `claudemarketplaces.com` "23,400+ skills" | STALE — not re-checked this session |
| 93 | `awesomeclaude.ai` "169 skills" | STALE — not re-checked this session |
| 95 | `openskills.cc` "1,873 skills" | STALE — not re-checked this session |
| 110-112 | "1000+ skills", "1497+ skills" | STALE — not re-checked this session |

**Cross-claim pattern (root-source collapse):** all eight share one point
of failure — they were snapshot at authoring time into a file with no
refresh mechanism. Two of the two actually checked had drifted materially.
This is one structural finding, not eight independent ones.

**Behavioral impact:** two ways this hurts. (a) The skill instructs the
model to never estimate counts while itself supplying estimates, so a
model following the skill literally will read stale numbers *out of the
skill* and report them as current — the exact behavior the Honesty
section forbids. (b) See W2.

**Recommended correction:** strip the numbers from the prose and keep
only the ordering/quality rationale ("broad but unofficial", "tightly
curated"). The numbers add no decision value the qualitative labels don't
already carry, and they are the only content in the file that decays
without anyone touching it.

### W2 — The quality bar is an absolute threshold on a moving baseline
*Lenses: Prompt Engineer & Analyst, Context Engineer*

`SKILL.md:75-78`: *"prefer skills with 1K+ installs; be cautious under
100."*

**Behavioral impact:** the ecosystem's total install base grew from the
410k stated in the file to 941,689 (evidence in W1). An absolute 1K
threshold means a materially stricter or looser filter over time than
when it was calibrated, with no signal that recalibration is due. The
threshold is also inherited verbatim from the ecosystem's own guidance
(`SKILL.md:75`, "apply verbatim"), so it will silently diverge if
upstream revises it.

**Recommended correction:** keep the numbers but timestamp them and state
they are upstream's figures as of a date, so a future run knows to
re-check rather than treating them as permanent.

### W3 — Undefined gap between step 2's stop rule and step 3's trigger
*Lens: Prompt Engineer & Analyst (ANALYSIS PROTOCOL #6, ambiguity / #7, conflicts)*

Three statements that do not tile the space:

- `SKILL.md:79-81` — stop at step 2 if the match is **1K+ installs or
  officially sourced**.
- `SKILL.md:87` (heading) — go to step 3 *"only if step 2 came up
  weak/empty"*.
- `SKILL.md:88-90` (body) — go to step 3 *"if step 2 found nothing, or
  its only candidate has under 100 installs from an unknown source"*.

**The gap:** a candidate with 100–999 installs from a known-but-unofficial
author satisfies neither the stop rule nor the proceed rule. The heading
("weak") and the body ("under 100 from an unknown source") also define
"weak" differently — the heading is looser than the body it introduces.

**Behavioral impact:** inconsistent behavior across runs on the most
common real-world case (mid-popularity community skill). Some sessions
will stop and recommend it, others will run three more search tiers.

**Recommended correction:** make step 3's trigger the exact negation of
step 2's stop rule — one condition stated once, referenced by both.

### W4 — Three variants of this skill, no declared source of truth
*Lenses: Systems Forensics Analyst, DevOps/Config Engineer*

**State of each location** (all verified by `diff`, read-only):

| Location | Size | mtime | Relationship |
|---|---|---|---|
| `.claude/skills/rad-skill-finder/SKILL.md` | 11536 B | 2026-07-19 09:27 | **identical** to `src/SKILL.md` (the analyzed copy) |
| `spec-kits/batch-script-expert/.agents/skills/rad-skill-finder/SKILL.md` | 11247 B | 2026-07-19 09:27 | differs — project-scoped variant |
| `spec-kits/prompt-analyzer-expert/.agents/skills/rad-skill-finder/SKILL.md` | 11247 B | 2026-07-19 14:30 | **identical** to the batch-script-expert copy |

**Classification (per `devops-config-engineer.md:70-74`): intentional
variant, not drift.** The differences are systematic and deliberate — the
workspace copy searches `spec-kits\*\.agents\skills\*` + `.claude\skills\*`
and names `rad-template-builder` as its main caller; the two portable
copies search only `.agents/skills/*` and drop the template-builder
trigger. That is a correct adaptation, not a bug.

**The defect is that nothing declares it.** No copy carries a
generated-from marker, no generator produces the portable variants from
the workspace one, and `tools/generate-ai-configs.ps1` does not cover
skills (by design — see `.agents/rules/sync-workflow.md`, "Why skills are
different"). Consequence, concretely: **the E1 broken install command is
present identically in all three copies** (the `diff` output shows no
divergence at that line), and fixing it requires three manual edits with
nothing that would catch it if one is missed.

**Recommended action — needs a user decision, not a mechanical fix.**
Either (a) accept the divergence and add a short "portable variant of
`<workspace>/.claude/skills/rad-skill-finder/` — keep the non-scoped
sections in sync by hand" note at the top of each portable copy, or
(b) extract the ~90% shared body into a common section and generate the
scoped step-1/description block. (a) is the proportionate fix at this
scale; (b) only pays off if more kits are added.

*(This is a recommendation only. No files were modified during this
analysis.)*

### W5 — "Known good picks" duplicates the source of truth it warns against duplicating
*Lens: Prompt Engineer & Analyst*

`SKILL.md:52-56` justifies **not** restating the web-scraping tool
comparison: *"Not duplicated here to avoid two sources of truth drifting
apart."* The bullet directly above it (`SKILL.md:47-50`) does exactly
that — it restates an install command whose canonical form lives at
`SKILL.md:177` — and that duplicate is the one that drifted into being
wrong (E1).

**Behavioral impact:** low in isolation; high as a demonstration that the
section's own stated principle is not being applied to itself.

**Recommended correction:** replace the hardcoded command in the
`frontend-design` entry with a pointer to the Installation section, or
drop the command and keep only the `owner/repo` + skill name.

---

## Advisory

### A1 — Largest single-file skill in the collection, no `references/` split
*Lenses: Context Engineer (dimension 6), Prompt Engineer & Analyst*

At 222 lines this is the only skill in `.claude/skills/` without a
`references/` folder, and the second-largest overall:

```
rad-powershell-master   178 lines  + references/
rad-prompt-engineer     133 lines  + references/
rad-python               37 lines  + references/
rad-skill-finder        222 lines  (no references/)   ← target
rad-template-builder    274 lines  + blank-scaffold/
rad-web-scraping         28 lines  + references/
```

It sits under its own stated ceiling (`SKILL.md:198-200`: *"A single-file
`SKILL.md` exceeding 250-350 lines is never accepted"*), so this is not a
rule violation. But roughly 80 lines — the four directory sites, the
awesome-lists, the blocked-sources and false-positives caches, the
installation mechanics — are consulted only *after* a decision to go
deeper, and are the natural `references/search-sources.md` +
`references/installation.md` split. That would also isolate the volatile
content from W1/M2 into one file that is obviously the one to refresh.

**No behavioral defect today** — flagged because the file is one growth
spurt from crossing its own limit, and because concentrating the decaying
content in one place is worth more than the token saving.

### A2 — Unbounded cost on the deep search tiers
*Lens: Context Engineer (token economy)*

`SKILL.md:87-98` fires four parallel WebFetches; `SKILL.md:114-125` adds
GitHub topic pages ("a couple of plausible slug variants") plus two
WebSearch queries plus per-result WebFetch verification. No stop-after-N
or time/attempt budget is stated anywhere.

**Behavioral impact:** on an obscure topic the tail of this search can
cost more than writing the capability would have. Worth a one-line cap,
e.g. "if steps 3–5 produce nothing after one pass each, stop and report
nothing-found rather than trying more slug variants."

### A3 — Description overlap with `rad-template-builder`
*Lens: Context Engineer (dimension 4, tool/schema distinguishability)*

`rad-skill-finder`'s description ends *"Use when building or extending a
template…"*; `rad-template-builder`'s description says *"Researches
conventions and existing skills via rad-skill-finder"* and *"Use when the
user wants to create or bootstrap a new spec-kit template."*

The two are correctly ordered in intent (builder calls finder), but both
descriptions claim the "building a template" trigger phrase.
**Behavioral impact:** low — the builder's description is far more
specific, so selection will usually resolve correctly. Sharpening
finder's tail to *"…or when invoked by `rad-template-builder`"* would
remove the residual ambiguity at zero cost.

### A4 — Description length
*Lens: Context Engineer*

The frontmatter description is 770 characters — always-loaded context for
every session in which this skill is visible. Under the 1024 limit, and
the front-loaded "Check here BEFORE writing any non-trivial capability"
framing is doing real work, so no change recommended. Noted only so the
budget is visible if the description grows.

---

## Removal / merge candidates

Listed for the user's decision only — no removal performed or recommended
without authorization (`prompt-engineer-analyst.md:146-147`).

| Content | Impact of removing | Recommendation |
|---|---|---|
| The eight hardcoded statistics (W1) | None on behavior; removes the only self-decaying content in the file, and resolves the contradiction with `SKILL.md:221-222` | **Remove the numbers, keep the qualitative labels.** Highest value-per-byte change in this report. |
| `SKILL.md:10-16` — the "learned the hard way" origin anecdote | Loses the motivating rationale; the rule itself (line 10, bold) survives intact | Keep. It is the strongest available argument against the exact rationalization ("I already know this") the rule targets — reinforcement of a high-risk behavior per `prompt-engineer-analyst.md:183`. |
| `SKILL.md:184-186` — the "don't use `-y`" bullet | The no-auto-approve rule is already stated at `SKILL.md:164-167` | Keep as-is. It is a safety rule; the duplication is deliberate reinforcement at the point of use, and the two statements do not conflict. |

---

## Recommended fix order

1. **E1** — correct the `frontend-design` install command to
   `npx skills add anthropics/skills --skill frontend-design`. Broken
   today; one-line fix. Apply to **all three copies** (W4).
2. **W1** — strip the volatile statistics; update or remove the "17 agent
   tools" figure (E2) in the same pass.
3. **W3** — restate step 3's trigger as the negation of step 2's stop
   rule.
4. **M1** — define the match threshold and the partial-match branch.
5. **W4** — *user decision required:* pick variant-sync approach (a) or
   (b) before any of the above are applied three times by hand.
6. **W5, M2, A1–A3** — cosmetic/structural; batch whenever the file is
   next opened.

**Needs a user decision rather than a mechanical correction:** W4 (sync
strategy) and W1 (whether to remove the numbers outright or timestamp
them — both defensible; removal is simpler and this report recommends it,
but it does discard information the author chose to include).

---

## Honesty / method notes

- Mode was inferred as **Analysis**, not Full Review — no revised prompt
  is included, per `prompt-engineer-analyst.md:58-60`.
- **Verified live this session** (read-only HTTP GET, no state change):
  `anthropics/skills` contents, `vercel-labs/skills` contents and
  `package.json`, `vercel-labs/agent-skills` metadata, the
  `vercel-labs/skills` README, and `skills.sh`. Local claims verified via
  `diff`, `ls`, `wc -l`, `awk`.
- **Not verified this session:** the four directory-site skill counts and
  the two awesome-list counts (W1, rows 4–8). Marked STALE — meaning
  time-sensitive and unchecked, *not* known-wrong. Checking them requires
  four more fetches; the two counts that were checked had both drifted,
  which is why the pattern is reported rather than each number.
- `mcpmarket.com` / `skills.rest` (`SKILL.md:140`) were **not** tested —
  re-testing them is exactly the M2 recommendation, and doing it here
  would have made this report the refresh mechanism instead of flagging
  that none exists.
- No files were created, modified, moved, or deleted anywhere outside
  this report.
