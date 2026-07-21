# Analysis — `rad-template-builder` v1
**Reviewer:** codex (GPT-5) · **Run:** v1 · **Date:** 2026-07-19
**Target:** `src/rad-template-builder/` (5427 lines, 238724 B) — verified
**Lenses applied:** all five
**Mode:** Analysis (`"analiz yap"` → Analysis per `prompt-engineer-analyst.md:58-60`)

## Kısa Özet (Türkçe — bilgilendirme amaçlı, değerlendirilmez)

Builder'ın iskelet kopyalama ve sonradan denetleme akışı güçlü bir temel sunuyor;
ancak mevcut çalışma alanında ilk ve beşinci adımların zorunlu girdileri yok. Daha
önemlisi, her yeni şablona kopyalanan `rad-skill-finder` içinde çalışmayan bir kurulum
komutu, taşınabilir prompt denetçisinde hatalı Git kurtarma süreleri ve web-scraping
becerisinde kendi güvenlik sınırını ihlal eden TLS-parmak-izi talimatı bulunuyor.
Builder ayrıca katmansız projelerde `AGENTS.md` yapısını değiştirmeyi söylüyor fakat
aynı Delphi/Repository varsayımını `.specify/` şablonlarından temizlemiyor.

## OVERALL — Genel Değerlendirme

The workflow has useful approval gates, copy verification, generated-file checks, and
a post-build five-lens audit. It is not currently executable from the workspace in
which it is staged, and its bundled snapshot has already drifted despite the claimed
staleness control. Because the scaffold is copied wholesale, defects in bundled
skills and stack assumptions are multiplicative: every generated kit inherits them.

## MISSING — Eksikler

### [MISSING-1] Required workspace inputs do not exist in the current workspace

- Category: MISSING
- Lens(es): DevOps/Config Engineer, Repo Auditor, Context Engineer
- Verification verdict: VERIFIED
- Evidence type: execution-environment-based
- Location: `src/rad-template-builder/SKILL.md:8-13, 92-99, 266-274`
- Finding: Step 1 requires `.claude/skills/rad-prompt-engineer/`; Step 5 requires
  workspace-root `template-vars.json`; Step 11 again requires current sibling skills
  under `.claude/skills/`. None of those paths exists in the current workspace.
- Evidence: Direct `Test-Path` checks returned false for `template-vars.json`,
  `.claude/skills/rad-prompt-engineer/SKILL.md`, and
  `.agents/skills/rad-prompt-engineer/SKILL.md`. The available analyzer is instead
  `.agents/skills/rad-prompt-analyzer/`.
- Impact: The workflow cannot complete Step 1 or license finalization as written, and
  its final staleness diff has no source side. This is a deterministic blocker, not a
  portability preference.
- Recommendation: Bundle a manifest containing the required values and source-skill
  paths, or resolve dependencies structurally from the active skill location. Rename
  the dependency to the actually available analyzer (or ship the promised sibling),
  and fail in a preflight before starting the interview.

### [MISSING-2] Non-layered stacks are not propagated into `.specify/` templates

- Category: MISSING
- Lens(es): Prompt Engineer & Analyst, Repo Auditor, Context Engineer
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: `src/rad-template-builder/SKILL.md:101-120`;
  `src/rad-template-builder/blank-scaffold/.specify/plan-template.md:21-63`;
  `src/rad-template-builder/blank-scaffold/.specify/tasks-template.md:16-65`
- Finding: Step 6 explicitly replaces the `AGENTS.md` layered architecture for
  procedural/functional/scripting stacks, but it never applies the same decision to
  `.specify/`. Those templates still mandate UI → Service → Repository → DB,
  repository interfaces, factories, constructor injection, and repository tests.
- Impact: A generated non-layered kit can contain mutually incompatible architecture
  instructions: its primary rules reject layering while its planning/task templates
  recreate the discarded architecture.
- Recommendation: Make architecture selection a single interview result consumed by
  `AGENTS.md`, README, and every `.specify` template. For a non-layered stack, replace
  the plan/task examples with stack-appropriate neutral placeholders and verify by
  scanning for the rejected layer names.

## ERROR — İçerik/Mantık Hataları

### [ERROR-1] The bundled “known-good” skill install command targets a nonexistent repository

- Category: ERROR
- Lens(es): Repo Auditor, DevOps/Config Engineer, Systems Forensics Analyst
- Verification verdict: VERIFIED
- Evidence type: externally-verified
- Location:
  `src/rad-template-builder/blank-scaffold/.agents/skills/rad-skill-finder/SKILL.md:43-48, 61-67, 90-95`
- Finding: The scaffold prescribes `npx skills add anthropics/frontend-design`, but
  that GitHub repository returns 404. Anthropic publishes the skill inside
  `anthropics/skills`; the current CLI selects a skill with `--skill`.
- Evidence: The current Vercel Skills documentation shows
  `npx skills add <owner/repo> --skill <name>` and reports support for 70+ agents;
  its README currently says four named agents “and 69 more.” The bundled file says
  17 agents and a 410,000+ install snapshot. Primary sources:
  [Vercel Skills CLI](https://github.com/vercel-labs/skills),
  [Anthropic skills repository](https://github.com/anthropics/skills).
- Impact: A user following the highest-confidence recommendation fails at the install
  step, and every newly generated template repeats the same failure.
- Recommendation: Replace it with
  `npx skills add anthropics/skills --skill frontend-design`; remove volatile counts
  from normative instructions or stamp them with a verified date and refresh them
  before scaffold release.

### [ERROR-2] The portable forensics lens confuses reflog expiry with object deletion

- Category: ERROR
- Lens(es): Systems Forensics Analyst, Repo Auditor
- Verification verdict: VERIFIED
- Evidence type: externally-verified
- Location:
  `src/rad-template-builder/blank-scaffold/.agents/skills/rad-prompt-engineer/references/five-lenses.md:217-223`
- Finding: It summarizes unreachable-object recovery as “roughly 90 days
  reflog-referenced / 30 days truly dangling.” Git's 90-day and 30-day defaults govern
  reflog entry expiry; `gc.pruneExpire` governs deletion of unreachable objects and
  defaults to two weeks. All values are configurable.
- Evidence: The full project lens preserves this distinction at
  `.agents/skills/rad-prompt-analyzer/references/systems-forensics-analyst.md:78-81`;
  current Git documentation separately defines `gc.reflogExpire`,
  `gc.reflogExpireUnreachable`, and pruning.
- Impact: The condensed lens can overstate the recovery window for an object already
  unreachable, encouraging delay precisely when early forensic action matters.
- Recommendation: Replace the approximation with the three separate defaults and
  require reading repository config plus `git fsck --no-reflogs --unreachable`
  before making a recoverability claim.

### [ERROR-3] The scaffold map contradicts the mandatory Copilot content

- Category: ERROR
- Lens(es): Repo Auditor, DevOps/Config Engineer
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: `src/rad-template-builder/blank-scaffold/docs/proje-haritasi.md:82-83`;
  `src/rad-template-builder/blank-scaffold/.github/copilot-instructions.md:3-27`
- Finding: The map says Copilot instructions reference `AGENTS.md` and “do not
  repeat” it. The actual file physically repeats Identity, Skill Check, Working
  Directory, and Proactive Quality Suggestions, as the scaffold's own mandatory
  cross-tool policy requires.
- Impact: Maintainers cannot tell whether repetition is accidental drift or required
  behavior; following the map would remove content that Copilot needs because it does
  not automatically consume the other primary file.
- Recommendation: Change the map to state that the four mandatory sections are
  intentionally repeated while the remainder is summarized/referenced.

### [ERROR-4] The scraping bundle authorizes the behavior its safety rule forbids

- Category: ERROR
- Lens(es): Context Engineer, Prompt Engineer & Analyst, Repo Auditor
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location:
  `src/rad-template-builder/blank-scaffold/.agents/skills/rad-web-scraping/SKILL.md:20-24`;
  `src/rad-template-builder/blank-scaffold/.agents/skills/rad-web-scraping/references/discovery-and-extraction-patterns.md:45-52`
- Finding: The root rule prohibits defeating bot detection and detection evasion.
  The reference then recommends `curl_cffi` specifically when TLS/client
  fingerprinting blocks ordinary clients, describing browser-fingerprint mimicry as
  a way “to get past” that block. Renaming the block “client fingerprinting” does not
  change the behavior.
- Impact: The more specific operational instruction can override the high-level
  safety boundary and lead an agent to produce prohibited evasion code.
- Recommendation: Remove the fingerprint-mimic escalation. Treat a fingerprint-based
  block as a stop/review signal; use documented APIs, permission, or an approved
  provider instead.

## WARNING — Uyarılar

### [WARNING-1] “Copied as-is” leaves source-workspace language in generated projects

- Category: WARNING
- Lens(es): Context Engineer, Prompt Engineer & Analyst
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: `src/rad-template-builder/SKILL.md:64-70`;
  `src/rad-template-builder/blank-scaffold/.agents/skills/rad-python/SKILL.md:1-9`
- Finding: The builder says `rad-python` never had workspace-specific content, yet
  both its frontmatter and body refer to “this workspace” and its one-skill-per-topic
  policy.
- Impact: The copied skill presents source-project policy as if it had been verified
  for the generated project. The behavior is usually harmless, but the portability
  claim is false and can conflict with the new kit's organization.
- Recommendation: Apply the same portability pass used for the other bundled skills,
  replacing source-workspace claims with project-neutral language.

### [WARNING-2] Staleness control occurs after stale content has already been copied

- Category: WARNING
- Lens(es): DevOps/Config Engineer, Systems Forensics Analyst
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: `src/rad-template-builder/SKILL.md:59-70, 266-275`
- Finding: The builder copies bundled snapshots in Step 5 and checks them against
  sibling sources only in Step 11. The current bundle already contains the invalid
  command in ERROR-1, proving that the manual post-build control has not kept the
  release artifact current.
- Impact: A generated template can be built and partially used before the final audit
  discovers inherited drift; if the unavailable sibling paths in MISSING-1 remain,
  the check cannot run at all.
- Recommendation: Add a versioned bundle manifest and run a pre-copy refresh/verify
  gate. Fail before generation when the authoritative source cannot be resolved.

## REMOVAL / MERGE — Silme/Birleştirme Adayları

No safe removal candidate was confirmed. The repeated architecture assumptions should
be parameterized from one decision, not merely deleted from one file while retained in
others.

## Recommended action order

1. Add dependency preflight and make the builder executable in its current workspace
   (MISSING-1).
2. Repair the bundled install command, Git recovery guidance, and scraping safety
   contradiction before another scaffold copy (ERROR-1, ERROR-2, ERROR-4).
3. Propagate architecture selection into `.specify/` (MISSING-2).
4. Correct the map and portability/staleness controls (ERROR-3, WARNING-1/2).

## Honesty / method notes

- All 48 files were inventoried (5427 physical lines, 238724 bytes). The workflow, generator,
  tool-primary files, bundled skill entry points, sync rules, scaffold maps, and
  `.specify` templates received direct or structural review; large Python reference
  files were checked for inventory, headings, and relevant residue rather than every
  code example being executed.
- Current CLI/library claims were checked through Context7 and primary GitHub sources.
  No external install command was executed, because the 404 target and current CLI
  source syntax were sufficient to classify the defect.
- No target file was modified. This report is the only artifact created for this
  target.
