# src/analysis/

Output only — each analyzed target gets its own subfolder,
`src/analysis/{target_name}/`, containing `{ai_name}_v{n}.md` results
(or `synthesis_{ai_name}_v{n}.md` for a consolidated multi-AI report).
See `.agents/rules/analysis-output.md` for the full convention. Nothing
here is hand-authored; this file exists only so the folder survives a
fresh clone.

The reports are local work product and are ignored by git; only this
file is tracked.
