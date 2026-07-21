# Analysis — `rad-skill-finder` SKILL.md (v2)

**Reviewer:** claude (Opus 4.8) · **Run:** v2 · **Date:** 2026-07-19
**Target:** `src/rad-skill-finder.md` (222 lines, 11536 B) — verified
byte-identical to `<workspace>/.claude/skills/rad-skill-finder/SKILL.md`
via `diff -u` (no output)
**Prior run:** `src/analysis/old/claude_v1.md`
**Lenses applied:** all five
**Mode:** Analysis (no rewrite — "analiz et" → Analysis per
`prompt-engineer-analyst.md:58-60`)

---

## OVERALL

**The target has not changed since v1.** `diff` reports zero differences
against the workspace copy v1 analyzed, so every v1 defect is still
present verbatim. This run therefore does not restate v1 — it does what
v1 explicitly deferred: verify the eight claims v1 left marked STALE,
and re-check its own filesystem finding.

Two things changed as a result:

1. **v1's W4 undercounted the variants** — there are **four** copies, not
   three, and the missed one is the most consequential: the
   `rad-template-builder` blank scaffold, i.e. the copy that propagates
   into every future template. This escalates W4 from "three manual
   edits" to "a defect with a replication mechanism."
2. **v1's W1 was over-generalized** — v1 checked two volatile statistics,
   found both drifted, and projected that onto all eight ("root-source
   collapse"). Four of the six unchecked numbers have now been verified
   live: **three are still accurate**. The decay is real but confined to
   the `vercel-labs/skills` ecosystem stats, not to hardcoded numbers as
   a class. v1's recommendation ("strip the numbers") is therefore
   broader than the evidence now supports.

The top-priority fix is unchanged and re-confirmed broken today.

---

## CRITICAL

### [CRITICAL-1] The broken install command replicates into every new template

- **Category:** CRITICAL · **Underlying type:** BUG
- **Lens(es):** Systems Forensics Analyst, DevOps/Config Engineer, Repo Auditor
- **Verification verdict:** VERIFIED
- **Evidence type:** executed/observed-this-session
- **Location:** `src/rad-skill-finder.md:50`, and three sibling copies

**Finding:** v1 found the `frontend-design` install command wrong (E1)
and the skill duplicated across three locations (W4), and recommended
"apply to all three copies." The variant inventory was incomplete. A
`find` for `SKILL.md` under `*skill-finder*` returns four paths:

| Path | Bytes | Lines | mtime |
|---|---|---|---|
| `.claude/skills/rad-skill-finder/SKILL.md` | 11536 | 222 | 2026-07-19 09:27:42 |
| `.claude/skills/rad-template-builder/blank-scaffold/.agents/skills/rad-skill-finder/SKILL.md` | 11247 | 217 | 2026-07-19 09:27:51 |
| `spec-kits/batch-script-expert/.agents/skills/rad-skill-finder/SKILL.md` | 11247 | 217 | 2026-07-19 09:27:55 |
| `spec-kits/prompt-analyzer-expert/.agents/skills/rad-skill-finder/SKILL.md` | 11247 | 217 | 2026-07-19 14:30:29 |

The three 11247 B copies are byte-identical (`diff -q` → no output).
`grep -n "npx skills add anthropics"` returns the broken command in **all
four** (line 50 in the workspace copy, line 48 in the other three).

**Evidence (E1 re-verified live this session):**
`GET https://api.github.com/repos/anthropics/frontend-design` → **HTTP 404
Not Found**. The repository the command targets does not exist. Correct
form, per the skill's own line 177: `npx skills add anthropics/skills
--skill frontend-design`.

**Impact:** the blank scaffold is `rad-template-builder`'s starting point
(`CLAUDE.md`: "starting from a blank scaffold"). Every template built
from it inherits the broken command. The three mtimes clustered within 13
seconds (09:27:42 → 09:27:55) are consistent with one bulk copy
operation — *inferred* from timestamp clustering, not directly observed —
which is exactly the mechanism that will replicate the next uncorrected
version too.

**Recommendation:** fix the command in all four copies, scaffold first —
it is the propagation source, not just a fourth instance. This does not
resolve the underlying sync question (v1's W4 (a)/(b) decision), which
still needs a user call.

---

## ERROR

### [ERROR-1] `VoltAgent/awesome-agent-skills` count not corroborated by the source

- **Category:** ERROR
- **Lens(es):** Repo Auditor
- **Verification verdict:** PARTIALLY_VERIFIED
- **Evidence type:** executed/observed-this-session
- **Location:** `src/rad-skill-finder.md:111-113`

**Finding:** the skill states *"`VoltAgent/awesome-agent-skills` (1497+
skills, deliberately excludes 'AI-slop' content)"*.

**Evidence:** `GET https://api.github.com/repos/VoltAgent/awesome-agent-skills`
→ `full_name: VoltAgent/awesome-agent-skills`, description: *"A curated
collection of **1000+** agent skills from official dev teams and the
community…"*. The repo's own self-description says 1000+, not 1497+. The
"excludes AI-slop" characterization does not appear in the description
(it may be in the README body — **not checked**, so that half is
UNVERIFIABLE here, not refuted).

**Impact:** low behavioral. The entry is a step-4 fallback; the count does
not change routing. It matters as evidence for the W1 pattern.

**Recommendation:** replace the number with the repo's own current
self-description, or drop it (see ADVISORY-1).

---

## WARNING

### [WARNING-1] W1 revised — the decay is narrower than v1 reported

- **Category:** WARNING
- **Lens(es):** Repo Auditor (cross-claim pass), Context Engineer
- **Verification verdict:** VERIFIED
- **Evidence type:** executed/observed-this-session
- **Location:** `src/rad-skill-finder.md:70-71, 91-95, 110-112`

**Finding:** v1 grouped eight hardcoded statistics under one
"root-source collapse" pattern and inferred all were decaying. Live
re-check of the four it left unverified:

| Line | Claim | v1 status | v2 verdict (this session) |
|---|---|---|---|
| 91 | `claudeskills.info` "12,980+ skills" | STALE, unchecked | **CONFIRMED** — site header reads "12,980+ Skills collected"; the documented HTTP API (`/api/v1/search`, `/api/v1/meta`) also exists as claimed |
| 92 | `claudemarketplaces.com` "23,400+ skills" | STALE, unchecked | **UNVERIFIABLE** — not fetched this session |
| 93 | `awesomeclaude.ai` "169 skills" | STALE, unchecked | **CONFIRMED** — "Updated June 13, 2026 · 169 skills · 13 categories" |
| 95 | `openskills.cc` "1,873 skills" | STALE, unchecked | **PARTIALLY CONFIRMED** — site now shows "Showing 1878 skills" (+5) |
| 110-112 | awesome-list counts | STALE, unchecked | ComposioHQ: **UNVERIFIABLE** from API (no count in description); VoltAgent: see ERROR-1 |
| 70-71 | ecosystem installs / tool count | REFUTED in v1 | not re-checked this run |

**Impact:** the qualitative point survives — nothing in the file refreshes
itself, and the file forbids at line 221-222 exactly what it does. But
the *scope* v1 assigned it does not: directory-site totals are slow-moving
and three of four held. v1's fix ("strip the numbers") would discard
accurate, useful signal to solve a problem concentrated in two lines.

**Recommendation:** narrow the fix. Correct or drop the two genuinely
volatile ecosystem stats (lines 70-71) and the uncorroborated VoltAgent
count; leave the directory-site counts, with a single "as of <date>"
stamp covering the block. This is a smaller change than v1 proposed and
targets the lines that actually drifted.

### [WARNING-2] A recommended source trips the skill's own trust heuristic

- **Category:** WARNING
- **Lens(es):** Prompt Engineer & Analyst (internal conflict), Repo Auditor
- **Verification verdict:** VERIFIED
- **Evidence type:** executed/observed-this-session
- **Location:** `src/rad-skill-finder.md:110-111` vs `159-162`

**Finding:** lines 159-162 instruct: *"Don't trust star counts blindly —
inflated/anomalously high numbers (e.g. 100k+ stars for an unknown repo)
should be treated with suspicion."* Line 110 recommends
`ComposioHQ/awesome-claude-skills` unconditionally as a step-4 source.

**Evidence:** `GET https://api.github.com/repos/ComposioHQ/awesome-claude-skills`
→ **68,079 stars** for an awesome-list. `VoltAgent/awesome-agent-skills`
→ **28,417 stars**. These are within the same order of magnitude as the
figure the skill itself names as a suspicion trigger.

**Impact:** the skill hands the model a heuristic and a source that the
heuristic would flag, with no note reconciling them. A model applying
line 159 literally to line 110's source gets a conflict with no stated
resolution. This is not a claim that either repo is illegitimate — only
that the file does not address the tension it creates.

**Recommendation:** either note explicitly that the two awesome-lists are
pre-vetted and the star-suspicion rule does not apply to them, or state
what the rule *should* conclude when applied to a curated list.

### [WARNING-3] M2 stands as a design defect, but its cached content is currently correct

- **Category:** WARNING
- **Lens(es):** Context Engineer (dimension 9)
- **Verification verdict:** VERIFIED
- **Evidence type:** executed/observed-this-session
- **Location:** `src/rad-skill-finder.md:138-142`

**Finding:** v1's M2 flagged the negative cache (blocked sources) as
having no re-check trigger. Both entries re-tested this session:
`mcpmarket.com` → **HTTP 429**, `skills.rest` → **HTTP 403**. Both still
accurate.

**Impact:** the *content* is not wrong today, which lowers M2's urgency
below where v1 implied. The *design* gap is unchanged: nothing in the
file would ever have surfaced it if they had recovered. Two accurate
entries do not validate a mechanism that has no verification step — they
just mean this particular cache has not gone bad yet.

**Recommendation:** as v1 — a last-verified stamp plus a re-check
interval. Today's date is available to stamp both entries at zero
research cost.

---

## Findings from v1 re-confirmed without re-analysis

Still present in the unchanged file, evidence as recorded in
`old/claude_v1.md`; not independently re-derived this session and
labelled as such: **M1** (undefined "covers this topic" threshold),
**W3** (gap between step 2's stop rule and step 3's trigger), **W5**
("Known good picks" duplicating what it warns against), **A1-A4**.
Their fix order from v1 stands.

---

## DISCARDED

| Original claim | Source | Rationale | Verdict |
|---|---|---|---|
| "Three variants of this skill exist" (W4) | claude_v1 | `find` returns four paths; the blank-scaffold copy was missed | **REFUTED** — superseded by CRITICAL-1 |
| "All eight hardcoded statistics share one point of failure and are decaying" (W1) | claude_v1 | 3 of 4 newly checked are accurate; inference over-generalized from a 2-sample check | **STALE_READ** — narrowed, see WARNING-1 |

---

## Recommended fix order (revised)

1. **CRITICAL-1** — correct the install command in **all four** copies,
   `blank-scaffold` first. One-line edit each; broken today (404
   verified).
2. **WARNING-1** — correct/drop lines 70-71 and the VoltAgent count; add
   one "as of 2026-07-19" stamp over the directory-site block.
3. **WARNING-3** — stamp the two negative-cache entries (both re-verified
   accurate today, so this is a stamp, not a correction).
4. **W3, M1** (from v1) — the two real behavioral ambiguities.
5. **WARNING-2, W5, A1-A4** — batch when the file is next opened.

**Needs a user decision, not a mechanical fix:** the four-copy sync
strategy (v1's W4 (a)/(b), now with a fourth copy and a propagation
path — this raises the value of option (b) above where v1 placed it).

---

## Honesty / method notes

- **Verified live this session** (read-only GET, no state change):
  `api.github.com/repos/anthropics/frontend-design` (404),
  `.../ComposioHQ/awesome-claude-skills`, `.../VoltAgent/awesome-agent-skills`,
  `awesomeclaude.ai`, `openskills.cc/skills`, `claudeskills.info`,
  `mcpmarket.com` (429), `skills.rest` (403). Local claims via `diff`,
  `find`, `grep`, `stat`, `wc -l`.
- **Not verified this session:** `claudemarketplaces.com` count; the
  ComposioHQ and VoltAgent README bodies (only API descriptions read);
  the line 70-71 ecosystem stats (v1 refuted them; not re-run).
- The bulk-copy explanation for the three clustered mtimes is **inferred**
  from timestamp clustering alone, not confirmed by any log or git
  history.
- v1 findings M1/W3/W5/A1-A4 are carried forward on v1's evidence, not
  re-derived — flagged above rather than presented as fresh verification.
- No files were created, modified, moved, or deleted outside this report.
