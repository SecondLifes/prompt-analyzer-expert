# Analysis — `rad-prompt-engineer` v1
**Reviewer:** codex (GPT-5) · **Run:** v1 · **Date:** 2026-07-19
**Target:** `src/rad-prompt-engineer/` (1301 lines, 73775 B) — verified
**Lenses applied:** all five
**Mode:** Analysis (`"analiz yap"` → Analysis per `prompt-engineer-analyst.md:58-60`)

## Kısa Özet (Türkçe — bilgilendirme amaçlı, değerlendirilmez)

Beceri genel olarak güçlü ve beş uzmanlık merceğini tutarlı biçimde birleştiriyor. En önemli sorun, `references/*.md` ifadesinin tasarım kataloğunu da kapsamasına rağmen metnin bunu “beş rol dosyası” olarak tanımlaması; sonraki istisna doğru niyeti açıklasa da ilk yükleme talimatını belirsiz bırakıyor. Lens envanterinin birkaç yerde sabitlenmesi de gelecekte yeni bir mercek eklendiğinde sessiz kapsam kaybı riski yaratıyor.

## OVERALL — Genel Değerlendirme

The target is internally coherent and evidence-oriented. Four of its five lens
files are byte-identical to the currently active analyzer lenses; the fifth
differs only in the valid local path to `prompt-patterns.md`. The design-mode
catalog is careful not to make named prompt patterns mandatory. A small structural
revision is warranted to make lens discovery unambiguous and self-updating.

## ERROR — İçerik/Mantık Hataları

### [ERROR-1] The root wildcard includes a file the skill says must not be loaded

- Category: ERROR
- Lens(es): Prompt Engineer & Analyst, Context Engineer, Repo Auditor
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: `src/rad-prompt-engineer/SKILL.md:9-18, 38-67`; `src/rad-prompt-engineer/references/prompt-patterns.md:1-8`
- Finding: The entry text says it adopts the five role prompts in
  `references/*.md`, but that glob currently matches six Markdown files,
  including the Design-only `prompt-patterns.md`. Step 1 later says that file is
  not a lens and must not be loaded outside Design mode.
- Evidence: The target inventory contains five lens files plus
  `references/prompt-patterns.md`; the latter declares “Load on demand” and “not
  part of the five-lens identity.” The two instructions therefore disagree on
  the same concrete path.
- Impact: An agent following the earlier wildcard literally can inject an
  unnecessary design catalog into every analysis, increasing context cost and
  weakening the progressive-disclosure boundary. An agent following the later
  exception behaves correctly, so the defect is deterministic ambiguity rather
  than guaranteed failure.
- Recommendation: Move the catalog to `references/design/prompt-patterns.md` and
  define root-level `references/*.md` files as lenses, or replace the wildcard
  with the explicit five-file list everywhere. The structural subfolder boundary
  is safer because it cannot drift when another non-lens reference is added.

## WARNING — Uyarılar

### [WARNING-1] Lens discovery is hardcoded in several independent statements

- Category: WARNING
- Lens(es): Context Engineer, DevOps/Config Engineer, Prompt Engineer & Analyst
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: `src/rad-prompt-engineer/SKILL.md:3, 9-18, 38-62`
- Finding: The exact count and names of the five lenses are repeated in the
  frontmatter, introduction, invocation rule, Step 1 prose, and table. The current
  inventory is correct, but there is no single discovery rule that automatically
  includes a newly added root lens.
- Evidence: Adding a sixth lens file would not update the “all five” gate or the
  fixed table; multiple manual edits would be required before the new file could
  be reliably loaded.
- Impact: The skill works today but can silently omit a future lens, precisely the
  kind of cross-lens coverage gap the combined identity is intended to prevent.
- Recommendation: State once that every file directly under `references/` is a
  lens, keep non-lens material in subfolders, and treat any table as an
  informational snapshot rather than the loading gate.

## REMOVAL / MERGE — Silme/Birleştirme Adayları

### [MERGE-1] Consolidate repeated lens-loading rules

- Target content: The repeated count/name declarations in
  `src/rad-prompt-engineer/SKILL.md:3, 9-18, 38-62`.
- Rationale: They express one behavioral rule but create several update points.
- Expected impact: No intended behavior change; lower drift risk and fewer tokens.
- Dependencies and risks: Preserve the explanation for why all lenses load
  together and retain the ownership table as a non-authoritative snapshot if it
  remains useful to readers.
- Recommendation: MERGE.

## Recommended action order

1. Establish the structural `references/` root-versus-subfolder boundary to fix
   ERROR-1.
2. Make lens discovery count-independent, which resolves WARNING-1 and enables
   MERGE-1.

## Honesty / method notes

- All seven target files were covered. Four lens files were verified byte-identical
  to the already-loaded active lenses; `prompt-engineer-analyst.md` differed only
  by the valid local `prompt-patterns.md` path. `SKILL.md` and
  `prompt-patterns.md` were read directly in full.
- No prompt was executed against a live model; behavioral impacts are static-review
  predictions.
- No target file was modified. This report is the only artifact created for this
  target.
