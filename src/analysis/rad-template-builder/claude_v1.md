# Analysis — `rad-template-builder` v1

**Reviewer:** claude (Sonnet 5) · **Run:** v1 · **Date:** 2026-07-19
**Target:** `src/rad-template-builder/` — `SKILL.md` (319 lines) + AI-instruction-bearing files inside `blank-scaffold/`, scoped by explicit user agreement (see Note on scope below). Full folder has 47 files; this run reads/verifies 27 of them and explicitly excludes 20 as pure boilerplate (LICENSE, CODE_OF_CONDUCT.md, CONTRIBUTING\*.md, README\*.md, SECURITY\*.md, .gitignore, .cursorignore, .vscode/settings.json, .claude/settings.json) — verified
**Lenses applied:** all five
**Mode:** Analysis (no rewrite — "analiz yap" → Analysis per `prompt-engineer-analyst.md:58-60`)

## Kısa Özet (Türkçe — bilgilendirme amaçlı, değerlendirilmez)

`rad-template-builder`, yeni bir spec-kit şablonu inşa etmek için kullanılan büyük, iyi düşünülmüş bir skill (`SKILL.md`, 12 adımlı süreç) ve içinde taşıdığı `blank-scaffold/` (boş şablon) klasörü. Kapsam dışı bırakılan boilerplate dosyalar hariç, `[FILL IN]` yer tutucuları beklenen ve doğru — bir şablon için eksik değil, kasıtlı. Gerçek bulgu: `AGENTS.md` içinde geçmiş bir hatayı örneklendirmek için anılan `common-utilities.md` dosyası bu scaffold'ın hiçbir yerinde yok — ve bu, aynı `SKILL.md`'nin kendi koyduğu "sadece doğrulanmış/var olan şeyleri iddia et" kuralını ihlal ediyor (ironik bir öz-tutarsızlık). Buna karşılık, scaffold'ın geçmişte gerçek bir üretim hatasına yol açtığı belirtilen bir kural (`src/` kuralının dört ana dosyanın hepsinde fiziksel olarak bulunması) bu sürümde doğrulanmış şekilde düzeltilmiş durumda — dört dosyanın hepsinde gerçekten mevcut.

## OVERALL

`rad-template-builder`'s `SKILL.md` is a substantial, carefully-sequenced 12-step process with real institutional memory baked in (concrete past bugs named and their fixes explained). The `blank-scaffold/` it bundles is, appropriately, full of `[FILL IN]` placeholders — this is correct and expected for a template, not a completeness defect, and is not flagged as MISSING anywhere in this report. The sync architecture within the scaffold itself checks out: `.agents/rules/sync-workflow.md` ↔ `.claude/rules/sync-workflow.md` ↔ `.cursor/rules/sync-workflow.md` and `.agents/commands/review.md` ↔ `.claude/commands/review.md` are byte-identical (verified via `diff -q`), and the two `.claude/commands/<skill>.md` wrapper stubs checked follow exactly the same generated pattern this session directly observed being produced by this repo's own `tools/generate-ai-configs.ps1` run earlier. One real, well-evidenced finding below; one confirmed-fixed historical bug worth recording as a positive result; one minor phrasing inconsistency.

### [ERROR-1] `AGENTS.md` cites a file (`common-utilities.md`) that doesn't exist anywhere in this scaffold — violating the scaffold's own stated rule against exactly this

- Category: ERROR
- Lens(es): Repo Auditor (claim location/existence check), Prompt Engineer & Analyst (internal consistency — the target's own stated rule)
- Verification verdict: PARTIALLY_VERIFIED
- Evidence type: executed/observed-this-session — full directory enumeration of `blank-scaffold/` (47 files, read at the start of this analysis) plus direct read of `AGENTS.md` in full
- Location: `AGENTS.md:54-64` (the "If nothing matched..." paragraph under Skill Check), specifically the clause at line 64: "...before the verified pattern was captured once into `common-utilities.md`."
- Finding: This sentence cites `common-utilities.md` as a concrete example of "a verified pattern captured into this project's own rules/reference docs." No file named `common-utilities.md` exists anywhere under `blank-scaffold/` — the only file under `.agents/rules/` is `sync-workflow.md`. A reader of this exact scaffold (which is what every new template starts from) has nowhere to find the file being pointed at. This is a milder instance of the exact mistake `rad-template-builder/SKILL.md:106-111` explicitly warns against under its own "Rule (a lesson from Repo Auditor)": *"only claim things that are verified/actually exist. The Delphi kit once claimed 'SQL Server/SQLite supported' with zero backing skill/rule/example — don't repeat that mistake."* The target audits itself against this exact failure mode elsewhere in the same file and still contains one instance of it.
- Evidence: Full file listing of `blank-scaffold/` (47 paths enumerated via `find`) contains no `common-utilities.md`; `.agents/rules/` contains only `sync-workflow.md` (confirmed via direct read).
- Impact: Low-to-moderate. It doesn't break any mechanism — Skill Check itself still works without this file. The risk is a future template-builder session (or a human) searching for `common-utilities.md` as "the place captured patterns go" and finding nothing, or worse, assuming it needs to be created rather than recognizing it as a leftover reference from wherever this anecdote originated (a previously-built kit, most likely — the sentence reads as institutional memory, not a scaffold-shipped artifact).
- Recommendation: Either (a) qualify the sentence to make clear this is a lesson from a *different, already-built* kit rather than something present in this scaffold (e.g. "...as was done once in an earlier kit's own rules doc"), or (b) if the intent is that new templates should establish exactly this file as a convention, say so explicitly ("capture it into a new `common-utilities.md` under `.agents/rules/` if one doesn't exist yet") rather than phrasing it as a completed, locatable fact.

### Confirmed-fixed — the `src/`-in-`AGENTS.md`-only historical bug is verifiably not present in this scaffold

- Category: n/a (positive verification result, not a defect — recorded per Repo Auditor discipline: "a confirmed claim that describes something working as documented is a valid result with no fix attached")
- Lens(es): Repo Auditor
- Verification verdict: VERIFIED
- Evidence type: executed/observed-this-session
- Location: `AGENTS.md:66-78` describes a real past bug ("`src/` was written into `AGENTS.md` only... `.claude/CLAUDE.md` never mentioned `src/` at all") and the resulting hard rule: Identity, Skill Check, Working Directory, and Proactive Quality Suggestions must be **physically present**, not just pointed at, in all four primary files.
- Finding: Verified directly — `AGENTS.md`, `.claude/CLAUDE.md`, `.gemini/rules/project-rules.md`, and `.github/copilot-instructions.md` were each read in full this session. All four contain their own physical `## Working Directory` section naming `src/` explicitly (not a pointer to another file), and all four contain their own `Identity`, `Skill Check`, and `Proactive Quality Suggestions` sections. The rule this bug produced is correctly implemented in the current scaffold.

### [ADVISORY-1] `AGENTS.md`'s rad-prompt-engineer callout uses plural phrasing for a skill that ships exactly one reference file

- Category: ADVISORY
- Lens(es): Prompt Engineer & Analyst (clarity), Context Engineer (progressive-disclosure description accuracy)
- Location: `AGENTS.md:12-22` vs. `blank-scaffold/.agents/skills/rad-prompt-engineer/SKILL.md:15` and its `references/five-lenses.md`
- Finding: `AGENTS.md` describes invoking `rad-prompt-engineer` as loading "every file under `.agents/skills/rad-prompt-engineer/references/*.md`" — phrasing suited to a multi-file lens set. The scaffold's actual bundled copy is the deliberately condensed, single-file portable variant (`references/five-lenses.md` only, 309 lines) — its own `SKILL.md` correctly says "Read `references/five-lenses.md` in full" (singular, named). The `AGENTS.md` phrasing isn't technically false (a glob over a one-file set is still "every file in it"), but it reads as if describing the workspace's fuller five-file variant rather than this scaffold's condensed one, which could confuse a reader trying to locate multiple files that were deliberately consolidated into one.
- Impact: None functional — no tool has to resolve this glob or would behave differently.
- Recommendation: Optional. Rewording to "read `references/five-lenses.md`, this skill's condensed single-file version of all five lenses" would match `SKILL.md`'s own precision, but this is a minor consistency polish, not a correction.

## Note on scope

Per explicit agreement before this run: `blank-scaffold/`'s legal/community boilerplate (`LICENSE`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`/`.tr-TR`, `README.md`/`.tr-TR`, `SECURITY.md`/`.tr-TR`, `.gitignore`, `.cursorignore`, `.vscode/settings.json`, `.claude/settings.json`) was excluded from this audit as carrying no prompt/rule/skill instruction content — noted here rather than silently, per this kit's own evidence-over-authority discipline. `.agents/skills/rad-python/references/*.md` (performance.md, testing.md, design-patterns.md — 1,465 lines combined) and `.agents/skills/rad-skill-finder/references/` were similarly not deep-read: `rad-template-builder/SKILL.md:69-70` states these are "copied as-is since neither ever had workspace-specific content," and `.agents/skills/rad-web-scraping/*` in this scaffold was verified byte-identical (via `diff -q`) to `src/rad-web-scraping/`, already fully analyzed this session (see `src/analysis/rad-web-scraping/claude_v1.md`) — re-reading it here would have violated Golden Rule 1 (no file gets read twice) for no additional evidence value.
