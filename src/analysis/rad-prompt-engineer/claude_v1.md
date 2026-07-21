# Analysis — `rad-prompt-engineer` v1

**Reviewer:** claude (Sonnet 5) · **Run:** v1 · **Date:** 2026-07-19
**Target:** `src/rad-prompt-engineer/` (`SKILL.md` + 6 files under `references/`; 1,301 lines, 73,775 B total) — verified
**Lenses applied:** all five
**Mode:** Analysis (no rewrite — "analiz yap" → Analysis per `prompt-engineer-analyst.md:58-60`)

## Kısa Özet (Türkçe — bilgilendirme amaçlı, değerlendirilmez)

`rad-prompt-engineer`, bu kitin kendi `rad-prompt-analyzer` skill'ine çok yakın bir kardeş skill (5 mercek dosyasından 4'ü birebir aynı) — muhtemelen üst AI workspace'inin genel amaçlı beş-mercek aracı, bu kit ise ondan türetilip `src/` giriş/çıkış akışı eklenerek özelleştirilmiş. Tek gerçek bulgu: `SKILL.md`'nin kendi "birleşik bulgu sınıflandırması" tablosunda iki satır ("Critical" ve "Warning"), aslında beş mercekten sadece üçünde bulunan bir seviye etiketini "her mercek kendi X seviyesini kullanır" diyerek beşine de mal ediyor — repo-auditor.md ve systems-forensics-analyst.md dosyalarında ne "Critical" ne "Important" diye bir seviye var. Küçük ama somut bir içerik hatası. Ayrıca bir yapısal kırılganlık notu var: mercek dosya sayısı sabit "beş" olarak koda gömülü, kardeş skill'deki gibi sayı-bağımsız değil.

## OVERALL

A capable, well-organized five-lens combined skill, structurally sound overall. Four of its five lens reference files are byte-identical to this kit's own — this is either a shared upstream source or a very careful fork, not accidental drift (see Evidence below). The one file that does differ (`prompt-engineer-analyst.md`) differs by exactly one line (a relative-path reference), consistent with this skill keeping `prompt-patterns.md` alongside the lens files rather than in a subfolder. Two real findings: one content-accuracy issue in the unified-classification table, one design-robustness observation about hardcoded lens enumeration. Neither is safety-relevant; both are concrete and actionable.

### [ERROR-1] Unified classification table overclaims which lenses natively use "Critical" / "Important"

- Category: ERROR
- Lens(es): Repo Auditor (claim verification against the five lens files' own RESPONSE FORMAT sections), Prompt Engineer & Analyst (content accuracy)
- Verification verdict: VERIFIED
- Evidence type: executed/observed-this-session — directly re-read each of the five lens files' own RESPONSE FORMAT / severity vocabulary this session (both as part of this skill's own identity-loading, and via this staged copy)
- Location: `SKILL.md:92` and `SKILL.md:94`
- Finding: The "Step 3 — Unified finding classification" table states, for the **Critical** row: `Maps from: Each lens's own "Critical" tier`, and for the **Warning** row: `Maps from: Each lens's own "Important" tier; Forensics's "needs a user decision"`. Neither is true for all five lenses:
  - `repo-auditor.md` has no "Critical" or "Important" tier at all — its native vocabulary is `CONFIRMED / REFUTED / PARTIALLY CONFIRMED / STALE / UNVERIFIABLE` (verified: `repo-auditor.md:100-111`).
  - `systems-forensics-analyst.md` has no "Critical" or "Important" tier either — its native vocabulary is recoverability classes (`recoverable via version control`, `recoverable via trash/backup`, `recoverability undetermined`, `needs a user decision`, `already resolved/consistent`; verified: `systems-forensics-analyst.md:115-119`).
  - Only 3 of 5 lenses (`prompt-engineer-analyst.md`, `devops-config-engineer.md`, `context-engineer.md`) actually use the literal labels "Critical" and "Important" in their own RESPONSE FORMAT sections.
  - By contrast, the table's **Error** row ("Repo Auditor's REFUTED; DevOps engineer's Important/Critical bugs") and **Advisory** row ("Each lens's own 'Optional' tier; DevOps engineer's 'Minor'") are both precisely scoped and accurate — they don't make the same all-five claim.
- Impact: Low-to-moderate. This doesn't change what a combined audit actually finds, but a reader (human or the model itself, mid-audit) using this table to justify "why is this a Critical finding" for something the Repo Auditor or Forensics lens surfaced would be citing a tier that lens doesn't have — the real analog for a Repo Auditor finding's urgency is REFUTED (already correctly captured under Error), and for Forensics it's "needs a user decision" / "recoverability undetermined, treat as potentially urgent" (already correctly captured under Warning) — the "Critical"/"Important" wording is the only part that overreaches.
- Recommendation: Reword the two `Maps from` cells to name the actual source concept per lens rather than implying a shared literal tier name, e.g. Critical → `"prompt-engineer-analyst, devops-config-engineer, and context-engineer's own 'Critical' tier"`; Warning → `"prompt-engineer-analyst, devops-config-engineer, and context-engineer's own 'Important' tier; Forensics's 'needs a user decision' / undetermined-recoverability"`. Small, localized edit — the surrounding table structure and the other three rows need no change.

### [WARNING-1] Lens-loading step hardcodes the file count/table instead of reading whatever exists

- Category: WARNING
- Lens(es): Context Engineer (progressive-disclosure / drift-detection dimension), Prompt Engineer & Analyst (maintainability priority)
- Verification verdict: VERIFIED
- Evidence type: executed/observed-this-session
- Location: `SKILL.md:40-59` ("Step 1 — Load the five lenses")
- Finding: This skill's Step 1 says "Read all five files in full" and gives a fixed 5-row table naming them explicitly. A sibling skill in this same workspace family (`.agents/skills/rad-prompt-analyzer/SKILL.md:76-83`, this kit's own) solves the same problem differently: "Read every file directly under `references/` (not its subfolders) in full... deliberately count- and name-independent: a lens added later needs no edit to this file to be picked up." Today the two approaches produce identical behavior (both load the same 5 files), so this is not a current defect — but if a 6th lens file were ever added to `rad-prompt-engineer/references/`, this SKILL.md's Step 1 would silently keep loading only the five named in its table until someone remembers to hand-edit both the prose and the table.
- Impact: None today. Becomes a real gap only on a future edit (adding/removing a lens file) — exactly the kind of "likely to degrade over time, no current defect" case the WARNING category is for. Related, not separately flagged: because `prompt-patterns.md` sits in the *same* `references/` folder as the five lens files (not a subfolder, unlike the sibling skill's `references/design/prompt-patterns.md`), a straight switch to "read everything under `references/`" phrasing would also need an explicit exclusion for `prompt-patterns.md` — it isn't a drop-in fix without that.
- Recommendation: Optional. If this skill's `references/` folder is expected to stay static, no action needed. If lenses are ever likely to be added/removed here, consider either (a) adopting the count-independent phrasing plus moving `prompt-patterns.md` into its own subfolder to make the exclusion structural rather than a remembered list, mirroring the sibling skill, or (b) leaving it as-is and accepting the manual-sync cost — both are legitimate, this is a tradeoff call for the user, not a defect requiring a fix.

### Note — relationship to this kit's own `rad-prompt-analyzer` skill (context, not a finding)

`context-engineer.md`, `devops-config-engineer.md`, `repo-auditor.md`, and `systems-forensics-analyst.md` are byte-identical to `.agents/skills/rad-prompt-analyzer/references/*.md` (verified via `diff -q`, no output, all four). `prompt-patterns.md` is also byte-identical to `.agents/skills/rad-prompt-analyzer/references/design/prompt-patterns.md` despite living at a different relative path. `prompt-engineer-analyst.md` differs by exactly one line (`SKILL.md:154` in the sibling vs. this file's line 154 — the `../design/prompt-patterns.md` vs `prompt-patterns.md` reference, consistent with the different folder layout). This reads as two skills sharing a common origin, one general-purpose (this target, workspace-wide) and one specialized for this kit's `src/` → `src/analysis/` pipeline — not as accidental drift or something to merge/deduplicate; the two serve different scopes and both stay useful as-is.
