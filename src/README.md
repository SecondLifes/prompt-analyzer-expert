# src/

This is the input staging area for this kit. Drop whatever needs
analyzing here — a prompt/rule `.md` file, or a whole skill folder — before
asking an AI (with `.agents/skills/rad-prompt-analyzer/` adopted) to review it.

This is **not**:
- `examples/` — a curated worked example demonstrating the methodology,
  hand-maintained, not a staging area.
- `docs/` — documentation about this kit itself, not analysis input.

Output from an analysis run lands in `src/analysis/{target_name}/`,
never here — see `.agents/rules/analysis-output.md` for the full
input/output convention and the `{ai_name}_v{n}.md` naming rule.
