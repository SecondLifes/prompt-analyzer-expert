# project:review

`project:review`

Please review the current diffs (`git diff` and `git diff --cached`) against this project's conventions from `.claude/CLAUDE.md` and the appropriate rules within `.claude/rules/` (generated from the canonical `.agents/rules/`). Use `.agents/skills/rad-prompt-analyzer/SKILL.md`'s five-lens methodology as the review structure, and confirm at minimum that:
- Every finding cites a file path, line number, or command output — no uncited claims.
- No verdict was rounded up to CONFIRMED/REFUTED when the evidence was actually PARTIALLY CONFIRMED or UNVERIFIABLE.
- Analysis-mode changes didn't silently rewrite content that was only asked to be reviewed.
- Any removal/merge/addition to a prompt or rule file was explicitly authorized, not applied unilaterally.
- Output file naming follows `.agents/rules/analysis-output.md` (`{ai_name}_v{n}.md` in `src/analysis/`, versioned rather than overwritten).
