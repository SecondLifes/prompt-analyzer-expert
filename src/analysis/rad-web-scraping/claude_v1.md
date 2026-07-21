# Analysis — `rad-web-scraping` v1

**Reviewer:** claude (Sonnet 5) · **Run:** v1 · **Date:** 2026-07-19
**Target:** `src/rad-web-scraping/` (`SKILL.md` + `references/discovery-and-extraction-patterns.md` + `references/tool-selection.md`; 184 lines, 10,948 B total) — verified; byte-identical to `.agents/skills/rad-web-scraping/` via `diff -q` on all three files (no output) — this is the kit auditing its own already-installed skill, not a foreign target.
**Lenses applied:** all five
**Mode:** Analysis (no rewrite — "analiz yap" → Analysis per `prompt-engineer-analyst.md:58-60`)

## Kısa Özet (Türkçe — bilgilendirme amaçlı, değerlendirilmez)

`rad-web-scraping` küçük, iyi yapılandırılmış bir skill: `SKILL.md` kısa ve net altın kurallara sahip, ayrıntılar iki referans dosyasına bırakılmış (progressive disclosure prensibine uygun). Tek gerçek bulgu, `tool-selection.md` içindeki dış kütüphane istatistiklerinin (yıldız sayısı, sürüm) canlı kontrolde hafif kaymış olması — dosyanın kendi "Honesty" notu bu riski zaten kabul ediyor, bu yüzden ciddi bir hata değil, zamana bağlı bir uyarı. İki de küçük iyileştirme önerisi var.

## OVERALL

A tightly-scoped domain skill (web scraping/extraction), well under the size where structural risk shows up. Golden Rules in `SKILL.md` are directive and non-conflicting; the discovery-priority ladder and tool decision tree in the two reference files are internally consistent with each other and with the ethics/scope boundary. No structural, safety, or completeness defect found. The only substantive finding is external-fact drift in `tool-selection.md`, which the file already anticipates via its own Honesty footnote — this needs no revision, just re-verification cadence.

### [WARNING-1] External library stats in `tool-selection.md` have drifted from live values

- Category: WARNING
- Lens(es): Repo Auditor (live verification), Context Engineer (staleness/invalidation dimension)
- Verification verdict: PARTIALLY_VERIFIED
- Evidence type: executed/observed-this-session (WebSearch performed 2026-07-19)
- Location: `references/tool-selection.md:20-21` (crawl4AI) and `:35-37` (ScrapeGraphAI)
- Finding:
  - crawl4AI claimed "73k+ GitHub stars... v0.9.2 as of July 2026." Live check today: **72.4k stars**, latest release **v0.9.1** (published 2026-07-08). Star count is ~1% off (within normal drift); the claimed v0.9.2 could not be confirmed as the current latest release.
  - ScrapeGraphAI claimed "28.5k+ GitHub stars... latest release v2.1.5 as of July 2026." Live check today: **26.2k stars** (~8% below the claimed floor), latest tag **v2.2.0-beta.1** (released May 16) — a newer pre-release exists beyond the file's cited v2.1.5.
  - License claims (Apache 2.0 / MIT) are confirmed correct for both.
- Evidence: WebSearch results for "unclecode crawl4ai GitHub stars license latest release version" and "ScrapeGraphAI Scrapegraph-ai GitHub stars license latest release version," both run this session.
- Impact: Low today — the qualitative recommendation (crawl4AI for LLM-ready Markdown, ScrapeGraphAI for graph pipelines/MCP exposure) doesn't depend on the exact star count, and the file's own Honesty note already tells a reader to re-check before citing these as current. Impact grows the longer the file goes unrefreshed, since a reader skimming only the Golden Rules / decision tree (not the footnote) has no per-claim signal of *how* stale a given number is.
- Recommendation: On next refresh, re-run the same two lookups and update the numbers; no structural change needed. See ADVISORY-1 for a way to make this cheaper to catch next time.

### [ADVISORY-1] Staleness signal is file-wide, not per-claim

- Category: ADVISORY
- Lens(es): Context Engineer (Staleness/invalidation dimension)
- Location: `references/tool-selection.md:67-72` (the "Honesty" section)
- Finding: The file has one blanket note at the bottom ("verified... at the time this file was written") covering every stat for both libraries, rather than a per-line or per-block marker. There's no way to tell, from the stats block itself, which numbers are 2 days old versus 6 months old once the file has been edited incrementally over time.
- Impact: Minor today (file is presumably fresh); grows as the file accumulates partial edits — a future editor could update one library's numbers and not the other's, and the single footnote would then misrepresent both as equally current.
- Recommendation: Optional — add a short "(verified 2026-07-xx)" tag inline next to each stats line instead of, or in addition to, the trailing footnote. Not required; current approach is honest, just coarser-grained than it needs to be.

### [ADVISORY-2] Frontmatter `description` is a single long run-on sentence

- Category: ADVISORY
- Lens(es): Prompt Engineer & Analyst
- Location: `SKILL.md:3`
- Finding: The `description` field packs trigger conditions, the three-way tool choice, and the retry/pagination detail into one ~60-word sentence. It's still parseable and the trigger conditions are present, so this doesn't block correct skill selection — it's a readability/scan-speed observation only.
- Impact: None functional; a human or model skimming skill descriptions side-by-side scans this one slightly slower than a two-clause version would.
- Recommendation: Optional split, e.g. separate "what this does" from "when to use it" into two sentences. Low priority — token cost and behavior are unaffected either way.
