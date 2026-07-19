# Sample Analysis — `sample-prompt.md`

> Demonstrates the Prompt Engineer & Analyst lens's Analysis-mode RESPONSE
> FORMAT applied to `examples/sample-prompt.md`. A real analysis run would
> be saved to `src/analysis/{ai_name}_v{n}.md` instead — see
> `.agents/rules/analysis-output.md`. This file is a worked reference, not
> live analysis output.

## Overall assessment

`sample-prompt.md` (Support Ticket Triager) establishes a category set and
a rough behavioral stance, but has no defined output format and two
under-specified behaviors (urgency handling, low-confidence category
guessing) that will produce materially inconsistent results across runs.
No Critical findings — nothing here is unsafe or unusable, just
under-specified in ways that will cause real downstream inconsistency.

## Important findings

1. **No output format specified.**
   - *Problem:* The prompt says "respond in a friendly tone" but never
     states what fields the response must contain (category? urgency
     flag? a summary? free prose?) or in what structure (plain text,
     JSON, a fixed template).
   - *Behavioral impact:* Any downstream system consuming this output
     (a ticketing queue, a dashboard) cannot reliably parse it — the
     model will produce a different shape of response run to run,
     since nothing constrains it.
   - *Recommended correction:* Add an explicit output schema — at
     minimum, a required `category` field (from the stated list) and a
     required `urgency` field, with the format stated exactly (e.g. a
     small JSON object, or a fixed-order plain-text template).

2. **"Prioritize it" names no action.**
   - *Problem:* "If the ticket seems urgent, prioritize it" doesn't say
     what prioritizing means in this context — escalate to a human? Add a
     tag? Reorder something? There's no queue or system described that
     "prioritize" could act on.
   - *Behavioral impact:* Three different runs could produce three
     different interpretations (one adds "URGENT" to a summary line, one
     tries to invoke a tool that doesn't exist, one just writes a more
     concerned-sounding response) — inconsistent, not just imprecise.
   - *Recommended correction:* State the concrete action explicitly (e.g.
     "set `urgency: high` in the output schema above; do not take any
     other action").

3. **"Just make your best guess" has no fallback path.**
   - *Problem:* For genuinely ambiguous tickets, the prompt instructs
     silent guessing rather than defining a fallback category or a
     confidence signal.
   - *Behavioral impact:* A billing ticket silently misclassified as a
     bug (or vice versa) is invisible downstream — nothing in the output
     indicates the classification was low-confidence, so a human never
     knows to double-check it.
   - *Recommended correction:* Either add a `confidence` field to the
     output schema, or route genuinely ambiguous cases to an explicit
     `Other` / `Needs Review` category rather than forcing a guess into
     one of the three specific categories.

## Optional improvements

1. **Decorative opening line.** "You are a helpful assistant" contributes
   no behavioral content — per the Prompt Engineer & Analyst lens's
   Artifact style rule (prefer direct instructions over decorative
   framing), this can be removed with no loss of function.
2. **No explicit scope boundary.** The prompt never states what the
   assistant should *not* do (e.g., don't attempt to resolve the ticket
   directly, don't respond to the customer). Low-risk here since the task
   is narrowly triage-shaped, but worth stating explicitly if this prompt
   is ever extended.

## Removal/merge candidates

None — the prompt is short enough that nothing is redundant; the findings
above are gaps, not excess content.
