# Analysis — `prompt-analyzer-expert` v1
**Reviewer:** antigravity (Gemini 3.5 Flash) · **Run:** v1 · **Date:** 2026-07-20T18:09:42Z
**Target:** `spec-kits/prompt-analyzer-expert` (Structure, AGENTS.md, README.md) — verified
**Lenses applied:** all five | Default protocol for workspace review
**Mode:** Analysis ("klasörü tara sistemi anla" -> Analysis per prompt-engineer-analyst.md)

## Kısa Özet (Türkçe — bilgilendirme amaçlı, değerlendirilmez)

`prompt-analyzer-expert` şablonu, istem (prompt), kural (rules) ve yetenek (skills) analizi ile sistem mimarisi denetimlerine odaklanan özel bir AI Spec-Kit'tir. Beş farklı uzmanlık lensini aynı anda kuşanarak delillere dayalı (evidence-based) analiz olanağı tanır.

### [OVERALL] Genel Değerlendirme

This template specializes in evaluating and auditing prompt engineering architectures. It embodies strict evidence requirements and input-resolution workflows for processing local or external prompt files.

### [CLEAN] Strict Evidence & Citation Standards

- Category: CLEAN
- Lens(es): Prompt Engineer & Analyst, Systems Forensics Analyst
- Verification verdict: VERIFIED
- Evidence type: executed-this-session
- Location: `spec-kits/prompt-analyzer-expert/AGENTS.md` (Identity & Rules)
- Finding: Requires line-by-line evidence and file citations for every finding, preventing unverified or speculative claims during prompt audits.

### [CLEAN] Input Staging & Resolution Protocol

- Category: CLEAN
- Lens(es): Context Engineer, Repo Auditor
- Verification verdict: VERIFIED
- Evidence type: executed-this-session
- Location: `spec-kits/prompt-analyzer-expert/AGENTS.md` (Working Directory & Analysis Resolution)
- Finding: Clearly handles 3-tier target resolution (explicit path -> `src/` staged files -> ask user), avoiding false assumptions when `src/` is empty.
