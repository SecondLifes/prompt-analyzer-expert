# project:review

`project:review`

Please review the current diffs (`git diff` and `git diff --cached`) against this project's coding standards from `.claude/CLAUDE.md` and the appropriate rules within `.claude/rules/` (generated from the canonical `.agents/rules/`). Use the `code-review` skill's checklist (correctness, security, performance, SOLID, memory, naming, tests) as the review structure, and confirm at minimum that:
- Naming conventions ([FILL IN: this stack's prefix/casing rules]) are respected.
- [FILL IN: this stack's #1 resource-management rule, e.g. try/finally, RAII, context managers] is correctly applied everywhere it's needed.
- [FILL IN: this stack's #1 anti-pattern to catch, e.g. no `with` statements, no `any` types] is avoided.
- Resource/memory leaks are unlikely with the new changes.
- Specific database or framework constraints ([FILL IN: the databases/frameworks this stack uses]) are respected.
