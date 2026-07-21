# rad-skill-finder.md Analysis

### [OVERALL] Genel Değerlendirme
The `rad-skill-finder` skill provides a comprehensive, well-structured, and defensive procedure for discovering and installing AI agent skills. It excels in Context Engineering (explicit instruction injection defenses, clear progressive disclosure rules) and Prompt Engineering (unambiguous search ordering, explicit handling of empty results). The primary risks are minor ambiguities regarding local workspace paths and missing collision handling during the installation phase (a DevOps/Config failure mode where existing local skills might be silently overwritten). Overall, the skill is highly effective and requires only minor material revision.

### [MISSING] Collision handling for existing skills

- Category: MISSING
- Lens(es): DevOps/Config Engineer
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: lines 169-214 (Installation section)
- Finding: The installation instructions detail how to add a new skill via `npx skills add` or manual web download, but do not specify what happens if the target folder (e.g., `.agents/skills/<name>/`) already exists.
- Evidence: The text states "target is usually `spec-kits/<template>/.agents/skills/<name>/`" but omits any check for whether `<name>` is already populated.
- Impact: Silent overwrite of existing local modifications, or an unexpected tool failure if the agent tries to clone/copy into an existing directory.
- Recommendation: Add an explicit instruction to check if the target directory exists before installing, and to warn the user or use a merge approach if it does.

### [WARNING] Unverifiable external URLs and potential blocks

- Category: WARNING
- Lens(es): Repo Auditor, Context Engineer
- Verification verdict: UNVERIFIABLE
- Evidence type: static-review-based
- Location: lines 87-98 (Step 3: Four directory sites)
- Finding: The skill relies on four external directory URLs (`claudeskills.info`, `claudemarketplaces.com`, `awesomeclaude.ai`, `openskills.cc`). Live verification is prohibited by safety rules (no external network requests), and these sites may change their bot-blocking policies at any time.
- Evidence: The text itself notes "mcpmarket.com and skills.rest consistently return 429/403" but assumes the four primary sites remain accessible.
- Impact: If the primary sites start blocking automated fetches, the search will fail silently or hang without a fallback instruction.
- Recommendation: Include an explicit fallback instruction: "If any of these URLs return 403/429 or timeout, immediately skip them and proceed to the next available source rather than retrying."

### [WARNING] Ambiguous `.claude/skills/` scope

- Category: WARNING
- Lens(es): Systems Forensics Analyst
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: lines 60-61 and 181-183
- Finding: Step 1 instructs checking "this workspace's local skill library (spec-kits/*/.agents/skills, .claude/skills)", but the Installation section explicitly warns against targeting "the user's global `~/.claude/skills/`". It's unclear whether the workspace-local `.claude/skills/` is ever an acceptable *installation* target for new skills, or strictly a read-only search location.
- Evidence: "does anything under this workspace's ... `.claude\skills\*` already cover this topic?" vs "because our target is always a specific template's `.agents/skills/` folder, not the user's global `~/.claude/skills/`."
- Impact: An agent might correctly avoid `~/.claude/skills` but still install into the workspace-local `.claude/skills/` instead of the template's `.agents/skills/`, causing an inconsistent or un-version-controlled state.
- Recommendation: Explicitly state whether the workspace-local `.claude/skills/` is ever a valid installation target. If not, clarify that it is a read-only source.

### [ADVISORY] Parallel request instruction relies on environment support

- Category: ADVISORY
- Lens(es): Prompt Engineer & Analyst
- Verification verdict: VERIFIED
- Evidence type: static-review-based
- Location: lines 87-90
- Finding: The instruction "send simultaneous (parallel) requests to all four" assumes the executing AI agent has native or tool-based support for executing concurrent asynchronous web requests in a single thought cycle.
- Evidence: Many LLM environments force sequential tool execution.
- Impact: The agent may fail to parse the instruction, or simply execute the requests sequentially, leading to longer processing times.
- Recommendation: Soften to "query all four sites (in parallel if your tool environment supports it, otherwise sequentially)".

### [ADVISORY] Proximity to progressive disclosure size limit

- Category: ADVISORY
- Lens(es): Context Engineer
- Verification verdict: VERIFIED
- Evidence type: executed-this-session
- Location: line 223 (EOF)
- Finding: The file is 223 lines long. The skill's own progressive disclosure rule states "A single-file SKILL.md exceeding 250-350 lines is never accepted". At 223 lines, it is approaching its own maximum.
- Evidence: The file has exactly 223 lines, which is near the 250-line threshold mentioned in lines 194-201.
- Impact: Future additions (such as the collision handling logic recommended above) will push it closer to or over the limit, requiring an architectural split.
- Recommendation: Consider moving the dense "Search order" and "Installation" sections into `references/search-order.md` and `references/installation.md` proactively.
