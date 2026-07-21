# 🚀 [Project Name] AI Spec-Kit

<div align="center">

**An opinionated ecosystem of rules, *skills* and *steerings* to elevate [FILL IN: language/stack] development to state-of-the-art with Artificial Intelligence.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Ready-blue?logo=github)](https://github.com/features/copilot)
[![Cursor](https://img.shields.io/badge/Cursor-Rules-purple)](https://cursor.sh)
[![Claude](https://img.shields.io/badge/Claude-Code-brown?logo=anthropic)](https://claude.ai)
[![Gemini](https://img.shields.io/badge/Gemini-Skills-orange?logo=google)](https://gemini.google.com)
[![Kiro](https://img.shields.io/badge/Kiro-Steering-teal)](https://kiro.dev)
[![Qwen](https://img.shields.io/badge/Qwen-AGENTS.md-purple)](https://chat.qwen.ai)
[![Kimi](https://img.shields.io/badge/Kimi-AGENTS.md-lightgrey)](https://kimi.moonshot.cn)

*[🇹🇷 Türkçe](README.tr-TR.md) · [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md)*

</div>

## 📋 Index

- [What is this project?](#-what-is-this-project)
- [Why use?](#-why-use)
- [Supported AI-Tools](#-supported-ai-tools)
- [Main Guidelines](#-main-guidelines-taught-to-ai)
- [Supported Frameworks](#️-supported-frameworks-and-libraries)
- [Kit Structure](#-kit-structure)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Code Examples](#-examples-of-good-practices)
- [Contributions](#-contributions)

---

## 💡 What is this project?

The **[Project Name] AI Spec-Kit** is not a code framework — it's a set of **behavior guidelines** for your favorite AI. It "teaches" the assistant to write [FILL IN: stack] code that is:

- ✅ **Clean** — [FILL IN: this stack's #1 anti-pattern to avoid]
- ✅ **Secure** — [FILL IN: this stack's resource/memory-safety practice]
- ✅ **Testable** — [FILL IN: test framework], fakes/mocks, isolated from real infrastructure
- ✅ **Architected** — SOLID, layered/clean architecture, Repository/Service pattern

> [FILL IN: one memorable sentence about what bad AI-generated code in this stack looks like without this kit]

---

## 🤔 Why use it?

| Without Spec-Kit | With the Spec-Kit |
|---|---|
| AI generates code with logic in the UI layer | AI isolates layers correctly |
| Resources/objects created without cleanup | Resource-management gold standard always applied |
| Tests coupled to the real database | Fakes via interface, quick and isolated tests |
| Inconsistent naming | Consistent naming enforced everywhere |
| [FILL IN: this stack's #1 code smell] | Code smells blocked proactively |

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

> [FILL IN: 2-4 subsections here, one per major convention this kit enforces
> — e.g. resource management, testing discipline, SOLID/architecture,
> naming. Mirror the corresponding sections in `AGENTS.md` with a short
> code example each.]

---

## 🛠️ Supported Frameworks and Libraries

| Framework/Library | Domain | Rules Included |
|---|---|---|
| [FILL IN] | [FILL IN] | [FILL IN] |

---

## 📂 Kit Structure

```
[project-name]-spec-kit/
│
├── AGENTS.md                        # 🌐 Universal rules (Codex, Copilot, Kiro, Antigravity, Gemini)
│
├── .agents/                         # 📦 SINGLE SOURCE OF TRUTH — edit here, nowhere else
│   ├── rules/                       # Context-specific rules (one file per topic)
│   │   └── sync-workflow.md         # How this whole multi-tool setup is kept in sync — read first
│   ├── commands/
│   │   └── review.md                # Slash-command source: /review
│   └── skills/                      # On-demand skills (SKILL.md per folder) — read natively by
│       │                             # Claude Code, Cursor, Codex CLI, Copilot and Gemini/Antigravity
│       ├── rad-skill-finder/        # Bundled — finds existing skills before writing one from scratch
│       ├── rad-python/              # Bundled — for ad-hoc helper scripts the AI writes while working here
│       ├── rad-prompt-engineer/     # Bundled — five-lens prompt/system audit
│       └── rad-web-scraping/        # Bundled — web scraping / structured data extraction (tool selection, discovery priority)
│                                     # (add stack-specific skills here as the stack is filled in — see Step 7/8)
│
├── tools/
│   └── generate-ai-configs.ps1      # Regenerates .claude/rules, .cursor/rules, .claude/commands
│                                     # from .agents/ — run after any edit under .agents/rules|commands
│
├── .claude/
│   ├── CLAUDE.md                    # 🧠 Master system prompt for Claude
│   ├── settings.json                # Permission settings
│   ├── commands/                    # ⚙️ GENERATED from .agents/commands — do not hand-edit
│   │   └── review.md
│   └── rules/                       # ⚙️ GENERATED from .agents/rules — do not hand-edit
│
├── .github/
│   └── copilot-instructions.md      # 🤖 Pre-prompt for GitHub Copilot (hand-authored, references AGENTS.md)
│
├── .cursor/
│   └── rules/                       # ⚙️ GENERATED from .agents/rules — do not hand-edit
│
├── .gemini/
│   └── rules/
│       └── project-rules.md         # Hand-authored summary, same role as AGENTS.md but Gemini-specific
│
├── .kiro/
│   └── steering/
│       ├── product.md               # Product vision
│       ├── tech.md                  # Technology stack
│       ├── structure.md             # Layer architecture
│       └── frameworks.md            # Framework guides
│
├── .specify/                        # AI-assisted spec templates
│   ├── constitution.md              # Project constitution and constraints
│   ├── plan-template.md             # Implementation plan template
│   ├── spec-template.md             # Feature specification template
│   └── tasks-template.md            # Task breakdown template
│
├── docs/
│   ├── proje-haritasi.md            # "What does every file do" map (human-facing)
│   └── ai-ignore-strategy.md        # AI context inclusion/exclusion strategy
│
├── examples/                        # Complete, compilable example code
│                                     # (empty — add real examples here as the stack is filled in)
│
└── src/                             # 🎯 Default working/output root — AI-generated
    └── README.md                    # deliverables go here unless told otherwise (see AGENTS.md)
```

---

## 🔧 Prerequisites

- **PowerShell 7+ (`pwsh`)** — required to run `tools/generate-ai-configs.ps1`.
- **Node.js / `npx`** — required only for the bundled `rad-skill-finder` skill's
  primary search path (`npx skills find <topic>`). Not required to use the
  kit itself; without it, `rad-skill-finder` falls back to its web-based
  search steps — see `.agents/skills/rad-skill-finder/SKILL.md`.
- [FILL IN: this stack's own runtime/toolchain prerequisites]

---

## ⚡ Quick Start

### 1. Clone or download the kit

```bash
git clone [FILL IN: repo URL]
```

### 2. Copy to the root of your project

```
YourProject/
├── [FILL IN: your project's entry point]
├── AGENTS.md          ← copy from the root
├── .agents/           ← copy the folder (single source of truth: rules, commands, skills)
├── tools/             ← copy the folder (generate-ai-configs.ps1)
├── .claude/           ← copy the folder (generated rules/commands already included)
├── .github/           ← copy the folder
├── .cursor/           ← copy the folder (generated rules already included)
├── .gemini/           ← copy the folder
├── .kiro/             ← copy the folder
└── .specify/          ← copy the folder (optional — spec templates)
```

If you later add or edit a file under `.agents/rules/` or `.agents/commands/`,
re-run `pwsh tools/generate-ai-configs.ps1` from the project root to refresh
`.claude/rules`, `.cursor/rules` and `.claude/commands`.

### 3. AI automatically takes over the rules

- **Claude Code** — Applies `.claude/CLAUDE.md`, reads `.claude/rules/*.md` (generated) and `.agents/skills/*/SKILL.md` directly
- **Cursor** — Reads `.cursor/rules/*.md` (generated) automatically by context
- **Codex CLI** — Reads `AGENTS.md` at the project root, plus `.agents/skills/*/SKILL.md`
- **GitHub Copilot** — Reads `.github/copilot-instructions.md` in workspace, plus `.agents/skills/*/SKILL.md`
- **Antigravity / Gemini** — Reads `.gemini/rules/project-rules.md`, plus `.agents/skills/*/SKILL.md`
- **Kiro** — Reads `.kiro/steering/*.md` as fixed product context

> **No additional configuration required.** Open the project, use your preferred AI and notice the difference.

---

## 💡 Examples of Good Practices

> [FILL IN: 2-3 short code examples showing this stack's layered
> architecture, guard clauses, and test-with-fake pattern — mirror
> `AGENTS.md`'s corresponding sections.]

---

## 🚫 AI Ignore / Context Checklist

This project enforces a multi-layer strategy to control what AI agents index and use as context. Before submitting a PR:

- [ ] Build output folders of any new subproject are covered by `.gitignore`
- [ ] `.cursorignore` includes any new heavy or binary paths
- [ ] Essential instruction files (`AGENTS.md`, rules, skills, examples) are **NOT** excluded
- [ ] `.vscode/settings.json` excludes are up to date for new artifact types
- [ ] No secrets (`*.key`, `*.pfx`, `.env`) are committed or referenced

> See [docs/ai-ignore-strategy.md](docs/ai-ignore-strategy.md) for the full rationale and maintenance guide.

---

## 🤝 Contributions

Pull Requests are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for the
full guide (bug reports, PR process, technical standards) and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community expectations.
Found a security issue instead? See [SECURITY.md](SECURITY.md) — don't
open a public issue for it.

Quick version — if your favorite framework or library needs a guide for AI, add:

1. **Rule** → `.agents/rules/your-framework.md`, then run `pwsh tools/generate-ai-configs.ps1` to regenerate `.claude/rules/` and `.cursor/rules/` — do **not** hand-edit those two folders directly, your change will be overwritten on the next run.
2. **Skill** → `.agents/skills/your-framework/SKILL.md` (one copy, read natively by every supported tool — no content to regenerate, but run `pwsh tools/generate-ai-configs.ps1` afterward so Claude Code also gets the matching `/your-framework` command wrapper).
3. **Reference** → mention it in `AGENTS.md` (and `.gemini/rules/project-rules.md` if it's framework/database-specific, matching the existing entries).

### How to contribute

```bash
# Fork and clone
git fork [FILL IN: repo URL]
git clone [FILL IN: your fork URL]

# Create a descriptive branch
git checkout -b feat/add-something

# Commit and Pull Request
git commit -m "feat: add something"
git push origin feat/add-something
```

---

<div align="center">

Made with ❤️ for the **[FILL IN: community name]** community.

*[🇹🇷 Türkçe](README.tr-TR.md) · [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [License](LICENSE)*

*If this kit helped you, leave a ⭐ in the repository!*

</div>
