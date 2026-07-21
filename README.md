# 🚀 Prompt Analyzer Expert AI Spec-Kit

<div align="center">

**An opinionated ecosystem of rules, *skills* and *steerings* to bring five-lens, evidence-based prompt/rule/skill auditing to any AI coding assistant.**

[![🇹🇷 Türkçe ](https://img.shields.io/badge/Turkish-Türkiye-red)](README.tr-TR.md)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Ready-blue?logo=github)](https://github.com/features/copilot)
[![Cursor](https://img.shields.io/badge/Cursor-Rules-purple)](https://cursor.sh)
[![Claude](https://img.shields.io/badge/Claude-Code-brown?logo=anthropic)](https://claude.ai)
[![Gemini](https://img.shields.io/badge/Gemini-Skills-orange?logo=google)](https://gemini.google.com)
[![Kiro](https://img.shields.io/badge/Kiro-Steering-teal)](https://kiro.dev)
[![Qwen](https://img.shields.io/badge/Qwen-AGENTS.md-purple)](https://chat.qwen.ai)
[![Kimi](https://img.shields.io/badge/Kimi-AGENTS.md-lightgrey)](https://kimi.moonshot.cn)

*[🇹🇷 Türkçe](README.tr-TR.md) · [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Acknowledgments](ACKNOWLEDGMENTS.md)*

<!-- ![Overview](docs/images/overview.png) -->
<!-- Generate this image using the "Image 1 — Overview" prompt in Prompts/image-prompts.md, save it to docs/images/overview.png, then uncomment the line above. -->

</div>

## 📋 Index

- [Turkish-](README.tr-TR.md)Türkçe
- [What is this project?](#-what-is-this-project)
- [Why use?](#-why-use)
- [Supported AI-Tools](#-supported-ai-tools)
- [Main Guidelines](#-main-guidelines-taught-to-ai)
- [Kit Structure](#-kit-structure)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Example Prompts](#-example-prompts)
- [Worked Example](#-worked-example)
- [Design & Philosophy](#-design--philosophy)
- [Acknowledgments](#-acknowledgments)
- [Contributions](#-contributions)

---

## 💡 What is this project?

The **Prompt Analyzer Expert AI Spec-Kit** is not a code framework — it's a
portable, standalone copy of a **five-lens prompt/rule/skill auditing
methodology**. It teaches any AI assistant to adopt five specialist lenses
simultaneously — Prompt Engineer & Analyst, Repo Auditor, DevOps/Config
Engineer, Systems Forensics Analyst, Context Engineer — whenever
analyzing, designing, or auditing a prompt, rule file, skill, or system
architecture. It:

- ✅ **Cites evidence** — a finding without a file/line/command citation
  is not a finding
- ✅ **Classifies consistently** — Missing/Critical/Error/Warning/Advisory
  for a combined audit; Critical/Important/Optional for a single-prompt
  task
- ✅ **Doesn't rewrite on request to "analyze"** — Analysis mode reports
  problems; a rewrite only happens when explicitly asked for
- ✅ **Never claims a fix is verified without re-applying it**

> Without this kit, a "review this prompt" request tends to produce
> vague, unfalsifiable feedback ("this could be clearer") with no
> evidence trail, no severity ranking, and no way to tell a genuinely
> broken instruction from a stylistic preference.

---

## 🤔 Why use it?

| Without Spec-Kit | With the Spec-Kit |
|---|---|
| "This looks fine" with no evidence | Every finding cites a file/line/command |
| One AI's opinion, taken at face value | Multiple AIs' analyses reconciled via `analysis-base-prompt.md`'s reconciliation process, with disagreements resolved by re-checking evidence, not majority vote |
| Uncertain findings get rounded up to sound confident | `PARTIALLY_VERIFIED` stays explicit rather than inflating to `VERIFIED`; unsupported claims get routed to `DISCARDED`, not silently dropped |
| A "review" silently becomes a rewrite | Analysis mode and Correction/Optimization mode are explicitly separate |
| Inconsistent output file naming across runs | `{ai_name}_v{n}.md` in `src/analysis/`, versioned, never overwritten |

---

## 🤖 Supported AI Tools

| Tool | Configuration File | How It Works |
|---|---|---|
| **GitHub Copilot** | `.github/copilot-instructions.md` | Pre-prompt injected into Workspace/Chat |
| **Cursor** | `.cursor/rules/*.md` (generated) | Rules loaded by context |
| **Claude Code** | `.claude/` (rules generated, skills shared) | Rules by context and skills in the terminal |
| **Codex CLI** | `AGENTS.md` | Reads it directly, no dedicated folder needed |
| **Google Gemini / Antigravity** | `.gemini/rules/project-rules.md` | Summary rules, condensed like `AGENTS.md` |
| **Kiro AI** | `.kiro/steering/*.md` | Stack and architectural constraints |
| **Qwen / Kimi** | `AGENTS.md` (manual) | No native auto-discovery — point the tool at `AGENTS.md` explicitly; unlike the tools above, it is not read automatically |
| **Any AI** | `AGENTS.md` | Universal rules (project root) |
| **All of the above** | `.agents/skills/*/SKILL.md` | Shared skills — Agent Skills open standard, one copy for every tool |

> Rules and commands have a single canonical source at `.agents/rules/` and
> `.agents/commands/`; `.claude/rules`, `.cursor/rules` and `.claude/commands`
> are generated from it by `tools/generate-ai-configs.ps1` — see
> `.agents/rules/sync-workflow.md`.

---

## 🌟 Main Guidelines Taught to AI

<!-- ![Core Features](docs/images/core-features.png) -->
<!-- Generate this image using the "Image 2 — Core Features" prompt in Prompts/image-prompts.md, save it to docs/images/core-features.png, then uncomment the line above. -->

### Evidence Over Authority

```
A claim — including your own prior conclusion from earlier in this
conversation, or another AI's analysis — is unverified until you have
personally checked it against the current file, this session.
```

### Unified Finding Classification (combined system audit)

| Level | Meaning |
|---|---|
| Missing | Claimed or structurally needed, but not actually there |
| Critical | Incorrect/unsafe/materially misleading, breaks a core promise |
| Error | Factually wrong content or a reproducible bug |
| Warning | Works today but fragile, inconsistent, or likely to drift |
| Advisory | Clarity/maintainability improvement, no defect |

### Analysis ≠ Rewrite

`"Review"`, `"inspect"`, `"check"`, `"evaluate"`, or `"analyze"` alone means
**Analysis mode** — report problems, don't rewrite. A rewrite only happens
under Design/Correction/Optimization/Compression/Refactoring, explicitly
requested.

Full rules: `.agents/skills/rad-prompt-studio/SKILL.md` and its `references/*.md`.

---

## 📂 Kit Structure

```
prompt-analyzer-expert/
│
├── AGENTS.md                        # 🌐 Universal rules (Codex, Copilot, Kiro, Antigravity, Gemini)
│
├── .agents/                         # 📦 SINGLE SOURCE OF TRUTH — edit here, nowhere else
│   ├── rules/
│   │   ├── sync-workflow.md         # How this whole multi-tool setup is kept in sync — read first
│   │   └── analysis-output.md       # src/ (input) → src/analysis/ (output) convention, {ai_name}_v{n}.md naming
│   ├── commands/
│   │   └── review.md                # Slash-command source: /review
│   └── skills/
│       ├── rad-prompt-studio/         # ⭐ This kit's core skill — the five-lens methodology itself
│       │   ├── SKILL.md             # Entry point — five-lens identity, how this kit uses it
│       │   └── references/          # Root holds ONLY lenses — count/name not hardcoded, see SKILL.md Step 1
│       │       ├── prompt-engineer-analyst.md   # Prompt design/analysis/correction/optimization
│       │       ├── repo-auditor.md              # "Is this claim true, right now?" — VERIFICATION PROTOCOL
│       │       ├── devops-config-engineer.md    # Sync/generator architecture correctness
│       │       ├── systems-forensics-analyst.md # "Which copy is current / what happened" — read-only
│       │       ├── context-engineer.md          # What enters a model's context window at runtime
│       │       ├── design/                      # Subfolders are never lenses, however many files they hold
│       │       │   └── prompt-patterns.md        # Design-mode-only: named prompt structures (RTF, CoT, RISEN...)
│       │       └── prompts/
│       │           └── analysis-base-prompt.md  # THE standard: 10-category taxonomy, finding format, process —
│       │                                         # single file/folder, meta-review, and multi-AI reconciliation alike
│       ├── rad-skill-finder/        # Bundled — finds existing skills before writing one from scratch
│       ├── rad-python/              # Bundled — for ad-hoc helper scripts the AI writes while working here
│       └── rad-web-scraping/        # Bundled — web scraping / structured data extraction
│
├── tools/
│   └── generate-ai-configs.ps1      # Regenerates .claude/rules, .cursor/rules, .claude/commands
│
├── .claude/                         # Claude Code — CLAUDE.md, generated rules/commands
├── .github/                         # GitHub Copilot pre-prompt
├── .cursor/                         # Cursor — generated rules
├── .gemini/                         # Gemini/Antigravity summary
├── .kiro/                           # Kiro steering docs
├── .specify/                        # AI-assisted spec templates — see docs/prompt-analyzer-expert-analysis.md's
│                                     # Warning finding: still shaped for layered application code, use loosely
│
├── docs/
│   ├── proje-haritasi.md            # "What does every file do" map (human-facing, Turkish)
│   ├── ai-ignore-strategy.md        # AI context inclusion/exclusion strategy
│   └── prompt-analyzer-expert-analysis.md  # Five-lens self-audit of this kit
│
├── examples/                        # A worked example: a flawed prompt + its real five-lens analysis
│
└── src/                             # 🎯 Input staging — drop a prompt/rule/skill here to analyze
    ├── README.md
    └── analysis/                    # 🎯 Output — {ai_name}_v{n}.md lands here per analysis run
        └── README.md
```

---

## 🔧 Prerequisites

- **Any AI coding assistant with file access** (Claude Code, Cursor, Codex
  CLI, GitHub Copilot, Gemini/Antigravity, Kiro) — or Qwen/Kimi with
  `AGENTS.md`'s content shown manually.
- **PowerShell 7+ (`pwsh`)** — required to run `tools/generate-ai-configs.ps1`.
- **Node.js / `npx`** — required only for the bundled `rad-skill-finder`
  skill's primary search path. Not required to use this kit's core
  methodology; without it, `rad-skill-finder` falls back to its web-based
  search steps.

---

## ⚡ Quick Start

### 1. Copy the kit to the root of your project

```
YourProject/
├── (your own files)
├── AGENTS.md                 ← copy from the root
├── .agents/                  ← copy the folder (single source of truth: rules, commands, skills)
├── tools/                    ← copy the folder (generate-ai-configs.ps1)
├── .claude/                  ← copy the folder (generated rules/commands already included)
├── .github/                  ← copy the folder
├── .cursor/                  ← copy the folder (generated rules already included)
├── .gemini/                  ← copy the folder
├── .kiro/                    ← copy the folder
└── .specify/                 ← copy the folder (optional — see the Kit Structure note above)
```

If you later add or edit a file under `.agents/rules/` or `.agents/commands/`,
re-run `pwsh tools/generate-ai-configs.ps1` from the project root to refresh
`.claude/rules`, `.cursor/rules` and `.claude/commands`.

### 2. Drop something to analyze into `src/`

A prompt, a rule file, or a whole skill folder.

### 3. Ask for the analysis

Point your AI tool at this project (see Supported AI Tools above for how
each one picks up the rules), then ask it to adopt
`.agents/skills/rad-prompt-studio/` and analyze what's in `src/`. Results
land in `src/analysis/{ai_name}_v1.md`.

### 4. (Optional) Run it across multiple AIs and reconcile

See `.agents/skills/rad-prompt-studio/references/prompts/analysis-base-prompt.md`
for running the same analysis across several tools and reconciling the
results into one evidence-verified report.

> **No additional configuration required.** Open the project, use your preferred AI and notice the difference.

---

## 💬 Example Prompts

### Adopting the identity — any of these work

None of these need to be word-for-word — any request that matches what
`.agents/skills/rad-prompt-studio/` does triggers it automatically once
your AI tool has loaded its primary file (see Supported AI Tools above).

1. "Adopt the `rad-prompt-studio` personas for this conversation."
2. "You are now a prompt-analyzer."
3. "You're a senior prompt analyzer."
4. "Now, from the perspective of these five roles, examine the five files
   under `skills/rad-prompt-studio/references/` (`prompt-engineer-analyst.md`,
   `repo-auditor.md`, `devops-config-engineer.md`,
   `systems-forensics-analyst.md`, `context-engineer.md`)."

For a meta-review of the five lens files themselves, or reconciling
several AIs' analyses of the same target, see
`.agents/skills/rad-prompt-studio/references/prompts/analysis-base-prompt.md` —
the one standard taxonomy and format for every analysis this kit produces.

### Running an analysis

| You say | What happens |
|---|---|
| "Analyze" | Analyzes whatever's staged in `src/` |
| "Analyze" (`src/` is empty) | Asks: "What would you like me to analyze?" |
| `Analyze "c:\path\to\prompt.md"` | Analyzes that file directly, no staging needed |
| `Analyze "c:\path\to\some-folder\"` | Analyzes that folder directly |

### For Qwen / Kimi (no native auto-discovery)

These tools won't read `AGENTS.md` on their own — paste this in, with the
project folder visible/attached, before anything else:

```
Bu klasörü referans alarak .agents/skills/rad-prompt-studio/ klasöründeki
SKILL.md'yi oku, sonra references/ kökünde (alt klasörler hariç) bulunan
her dosyayı oku — kaç tane olduğu önemli değil, hepsi bir uzmanlık
merceği — ve hepsini aynı anda tek bir birleşik kimlik olarak üstlen.

Bir analiz yapman istendiğinde, references/prompts/analysis-base-prompt.md
dosyasını da oku ve oradaki on-kategorili taksonomi (OVERALL/CRITICAL/BUG/
ERROR/MISSING/WARNING/ADVISORY/ADDITION/REMOVAL/MERGE/DISCARDED) ile
Standard Finding Format'ı kullanarak analiz üret.

Analiz edilecek hedef için: isteğimde açık bir dosya/klasör yolu
belirtirsem onu direkt kullan; belirtmezsem src/ içindekini analiz et;
src/ de boşsa ne analiz etmemi istediğimi sor.
```

Tools that auto-load their own primary file (Codex CLI's `AGENTS.md`,
Claude Code's `.claude/CLAUDE.md`, etc.) don't need this — just open the
project.

See `.agents/rules/analysis-output.md` for the full resolution order.

---

## 💡 Worked Example

`examples/sample-prompt.md` is a short, deliberately under-specified
support-ticket-triage prompt. `examples/sample-analysis.md` is a real
Analysis-mode report on it — no output format specified, an ambiguous
"prioritize it" instruction, and a silent-guessing fallback with no
confidence signal, each with a concrete recommended correction. See it for
what the RESPONSE FORMAT actually looks like applied to real content.

---

## 🎯 Design & Philosophy

<!-- ![Design & Philosophy](docs/images/design-philosophy.png) -->
<!-- Generate this image using the "Image 3 — Design & Philosophy" prompt in Prompts/image-prompts.md, save it to docs/images/design-philosophy.png, then uncomment the line above. -->

**Verified, not assumed.**

This kit's central design bet is that a confident-sounding finding is
worthless without a citation, so every lens's RESPONSE FORMAT forces a
file path, line number, or command output before a verdict is allowed to
stand — and an uncertain verdict stays `PARTIALLY_VERIFIED` rather than
getting rounded up to `VERIFIED` for a cleaner-looking report. The other
deliberate tradeoff is loading all five lenses unconditionally instead of
picking one at a time: a prompt/rule/skill problem rarely respects a
single specialty boundary — a bad prompt is often simultaneously a
DevOps sync bug and a context-budget problem — so `SKILL.md`'s Step 1
loads every file under `references/`'s root together as one combined
identity by design, accepting the extra context cost in exchange for
never missing a cross-lens finding because only one lens was in the room.

---

## 🚫 AI Ignore / Context Checklist

This project enforces a multi-layer strategy to control what AI agents index and use as context. Before submitting a PR:

- [ ] Essential instruction files (`AGENTS.md`, rules, skills, examples) are **NOT** excluded
- [ ] `.vscode/settings.json` excludes are up to date for new artifact types
- [ ] No secrets (`*.key`, `*.pfx`, `.env`) are committed or referenced

> See [docs/ai-ignore-strategy.md](docs/ai-ignore-strategy.md) for the full rationale and maintenance guide.

---

## 🙏 Acknowledgments

See [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the open-source projects,
commercial tools, and references this kit was built on.

---

## 🤝 Contributions

Pull Requests are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for the
full guide (bug reports, PR process, technical standards) and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community expectations.
Found a security issue instead? See [SECURITY.md](SECURITY.md) — don't
open a public issue for it.

Quick version — if you want to extend the methodology, add:

1. **A new lens** → a new `.agents/skills/rad-prompt-studio/references/<lens-name>.md` following the existing lenses' ROLE/PRIORITIES/WORK MODES/RESPONSE FORMAT shape, then update `SKILL.md`'s Step 1 table and Step 3's unified taxonomy mapping.
2. **A new rule** → `.agents/rules/your-topic.md`, then run `pwsh tools/generate-ai-configs.ps1` to regenerate `.claude/rules/` and `.cursor/rules/` — do **not** hand-edit those two folders directly.
3. **A worked example** → a real flawed prompt plus a real analysis of it in `examples/`, following `sample-prompt.md`/`sample-analysis.md`'s shape.

### How to contribute

```bash
# Fork and clone, create a descriptive branch
git checkout -b feat/add-something

# Commit and Pull Request
git commit -m "feat: add something"
git push origin feat/add-something
```

---

## 🗣️ AI Commands You Can Use

Open **this kit itself** as the working folder in any supported AI CLI (Claude Code, Codex, Gemini/Antigravity, Cursor) — the commands below run locally, driven by the bundled `rad-prompt-studio` skill and this kit's own `AGENTS.md`:

| You say | What happens |
|---|---|
| `Sistemi analiz et` / `Analyze the system` | Analyzes this kit's own system layer (`.agents/skills/`, `.agents/rules/`, `.agents/commands/`, `AGENTS.md`, `.claude/CLAUDE.md`) — `examples/`, `docs/`, `src/`, `tools/` stay out unless you ask. The report lands in this kit's own `analysis/result/{ai}_v{n}.md` — a local working artifact, gitignored by design; the permanent record of applied fixes is git history + issues + CHANGELOG. |
| `Değerlendir` / `Evaluate the findings` | Grades the existing reports in `analysis/result/` against current content (`STILL_VALID`/`STALE`/`REFUTED`...), presents a correction list, and waits for your approval. |
| `Düzelt: <hedef>` / `Fix <target>` | Approval-gated edit: analysis → evaluation of priors → your explicit approval → the edit. If the edited file is a bundled shared skill (`rad-*`) or a `Prompts/system/` master and this kit sits inside its parent AI-Spec-Kits-Maker workspace, the same fix is applied to the parent's master copy too — both sides stay current. |
| `<konu> için skill var mı?` / `Is there a skill for <topic>?` | The bundled `rad-skill-finder` searches local → `npx skills` ecosystem → directories → MCP/plugin registries → web with visible evidence (≥3 query phrasings); finds go through quarantine + a security scan, then a single install approval. |

---

<div align="center">

Made with ❤️ for evidence-based prompt engineering.

*[🇹🇷 Türkçe](README.tr-TR.md) · [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Acknowledgments](ACKNOWLEDGMENTS.md) · [License](LICENSE)*

*If this kit helped you, leave a ⭐ in the repository!*

</div>
