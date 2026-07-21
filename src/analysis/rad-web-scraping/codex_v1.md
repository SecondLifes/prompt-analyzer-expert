# Analysis — `rad-web-scraping` v1
**Reviewer:** codex (GPT-5) · **Run:** v1 · **Date:** 2026-07-19
**Target:** `src/rad-web-scraping/` (184 lines, 10948 B) — verified
**Lenses applied:** all five
**Mode:** Analysis (`"analiz yap"` → Analysis per `prompt-engineer-analyst.md:58-60`)

## Kısa Özet (Türkçe — bilgilendirme amaçlı, değerlendirilmez)

Beceri küçük, okunabilir ve güncel: Crawl4AI ile ScrapeGraphAI sürüm, lisans,
kurulum ve kalite sinyalleri 19 Temmuz 2026 itibarıyla doğrulandı. İki davranışsal
sorun var. TLS parmak iziyle engellenen istemcinin tarayıcı gibi görünmesini öneren
talimat, becerinin bot-tespiti kaçırmayı yasaklayan kuralıyla doğrudan çelişiyor.
Ayrıca ScrapeGraphAI'nin MCP yolu, açık kaynak Python paketinin yerel bir özelliği
gibi sunuluyor; oysa önerilen MCP sunucusu ScrapeGraph API anahtarı ve yönetilen
hizmet kullanıyor. Statik HTML'yi tarayıcısız biçimde temiz metin/Markdown'a çeviren
hafif bir yol da seçim ağacında eksik.

## OVERALL — Genel Değerlendirme

The three-file skill is concise, progressive, and mostly evidence-aligned. Its
discovery order, bounded retry guidance, rate limiting, pagination, and output-format
advice are useful defaults. The dated library facts are current. The priority fixes
are a safety-boundary contradiction and an undisclosed managed-service boundary in
the MCP recommendation.

## MISSING — Eksikler

### [MISSING-1] There is no lightweight static-HTML-to-text/Markdown path

- Category: MISSING
- Lens(es): Prompt Engineer & Analyst, Context Engineer
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: `src/rad-web-scraping/SKILL.md:17-19`;
  `src/rad-web-scraping/references/tool-selection.md:10-29`
- Finding: The root rule says plain HTTP before a browser. The decision tree handles
  static HTML with `httpx` plus DOM parsers only when structured fields are enough,
  then makes browser-capable Crawl4AI the default whenever the output must be clean
  text/Markdown. It offers no plain-HTTP transformation path for static articles and
  documents.
- Impact: A static page can acquire a browser/runtime dependency solely because the
  consumer wants Markdown, weakening the skill's own “fastest, least fragile” rule.
- Recommendation: Separate acquisition from transformation. Add a branch such as
  `httpx` + a maintained readability/content-extraction library + Markdown conversion
  for static HTML, and reserve Crawl4AI's browser path for JavaScript/session or
  crawl-scale requirements. Verify any named library before adding it.

## ERROR — İçerik/Mantık Hataları

### [ERROR-1] TLS-fingerprint mimicry contradicts the non-negotiable safety boundary

- Category: ERROR
- Lens(es): Context Engineer, Prompt Engineer & Analyst, Repo Auditor
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: `src/rad-web-scraping/SKILL.md:20-21`;
  `src/rad-web-scraping/references/discovery-and-extraction-patterns.md:38-51`
- Finding: The Golden Rule prohibits defeating bot detection and detection evasion.
  The operational reference recommends `curl_cffi` when a target fingerprints and
  blocks the HTTP client, expressly because it mimics a real browser TLS fingerprint
  “to get past” that block.
- Evidence: The specific instruction describes the exact detection-and-circumvention
  sequence forbidden by the higher-level rule. Legitimate access to the content does
  not itself authorize bypassing a site's technical bot-control decision.
- Impact: An agent following the more concrete reference can generate behavior the
  skill says is out of scope, creating both policy inconsistency and user risk.
- Recommendation: Remove this escalation from the default workflow. When a target
  rejects the client based on fingerprinting, stop and require a documented API,
  explicit permission, or an approved provider; do not change the fingerprint to
  conceal the client class.

### [ERROR-2] “Native MCP exposure” hides a hosted, API-keyed service boundary

- Category: ERROR
- Lens(es): DevOps/Config Engineer, Context Engineer, Repo Auditor
- Verification verdict: VERIFIED
- Evidence type: externally-verified
- Location: `src/rad-web-scraping/SKILL.md:25-28`;
  `src/rad-web-scraping/references/tool-selection.md:31-43, 52-60`
- Finding: The decision tree presents MCP as a reason to choose the open-source
  `Scrapegraph-ai` library and contrasts recommended options with ScrapingBee's paid
  external dependency. The linked ScrapeGraph MCP server is a separate component
  that requires `SGAI_API_KEY` and calls the ScrapeGraph managed API; it is not a
  local MCP wrapper around the installed `scrapegraphai` package.
- Evidence: The current official MCP repository's Smithery, remote, and local-server
  configurations all require a ScrapeGraph API key; its client defaults to the
  ScrapeGraph v2 API. Source:
  [ScrapeGraph MCP server](https://github.com/ScrapeGraphAI/scrapegraph-mcp).
- Impact: A user can select the tool expecting the MIT self-hosted library, then
  discover an account, secret, network, cost, and data-boundary dependency only at
  implementation time. The selection rationale is therefore materially incomplete.
- Recommendation: Split the choice into two explicit products: self-hosted
  `scrapegraphai` and managed ScrapeGraph API/MCP. State API-key, hosting, cost, and
  data-egress implications before recommending MCP; do not call it native exposure
  of the local library.

## WARNING — Uyarılar

### [WARNING-1] Authentication statuses are classified too categorically as non-retryable

- Category: WARNING
- Lens(es): Prompt Engineer & Analyst, DevOps/Config Engineer
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location:
  `src/rad-web-scraping/references/discovery-and-extraction-patterns.md:60-67`
- Finding: The reference says 401 and 403 “shouldn't retry.” Repeating an unchanged
  request is generally wrong, but a bounded remediation flow can legitimately refresh
  an expired credential/session, honor a server-indicated delay, or stop for
  authorization review before one retry.
- Impact: Literal application can turn a recoverable authentication/session expiry
  into a dropped scrape, while loosening it without a bound could create abuse. The
  missing distinction is between blind retry and state-changing remediation.
- Recommendation: Say “do not retry unchanged.” Permit at most one retry after an
  explicit credential/session refresh or server-directed remediation; never respond
  by bypassing the control.

## VERIFIED CURRENT CLAIMS — Güncel Olduğu Doğrulanan İddialar

- Crawl4AI is Apache-2.0, has 73.3k stars, and v0.9.2 is the latest release dated
  2026-07-15; the documented setup uses `pip install -U crawl4ai` followed by
  `crawl4ai-setup`. Source: [Crawl4AI](https://github.com/unclecode/crawl4ai).
- The open-source ScrapeGraphAI library is MIT, has 28.5k stars, and v2.1.5 is the
  latest release dated 2026-07-08; its README documents
  `pip install scrapegraphai` and `playwright install`. Source:
  [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai).

These checks support the target's dated claims; they do not resolve ERROR-2 because
the MCP component has a different deployment and service boundary.

## REMOVAL / MERGE — Silme/Birleştirme Adayları

### [REMOVAL-1] Remove the `curl_cffi` fingerprint-evasion escalation

- Target content:
  `src/rad-web-scraping/references/discovery-and-extraction-patterns.md:44-48`.
- Rationale: Its purpose conflicts with the skill's non-negotiable safety rule; a
  wording change cannot preserve “get past client fingerprinting” without preserving
  the prohibited behavior.
- Expected impact: The remaining flow becomes coherent: plain HTTP → authorized
  documented alternative/permission review → browser only when JavaScript is needed.
- Dependencies and risks: Some legitimate sites may require an approved browser-like
  client; handle those through explicit authorization rather than a default bypass
  recipe.
- Recommendation: REMOVE.

## Recommended action order

1. Remove the fingerprint-mimic escalation (ERROR-1 / REMOVAL-1).
2. Separate self-hosted ScrapeGraphAI from managed MCP and disclose the service
   boundary (ERROR-2).
3. Add a static HTML-to-Markdown branch (MISSING-1).
4. Refine retry wording around authentication remediation (WARNING-1).

## Honesty / method notes

- All three target files were read in full and independently analyzed.
- Volatile library claims were checked through Context7 and the current official
  repositories/releases on 2026-07-19. No scraping package was installed or executed;
  the report does not claim runtime quality or benchmark superiority.
- No target file was modified. This report is the only artifact created for this
  target.
