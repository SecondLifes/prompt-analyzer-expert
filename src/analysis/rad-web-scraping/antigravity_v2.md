# Deep Analysis: rad-web-scraping (v2)

**Target:** `src/rad-web-scraping/` (Deep Traversal)
**Files Read:** `SKILL.md`, `references/discovery-and-extraction-patterns.md`, `references/tool-selection.md` (Total 3 files).
**Verifications Performed:** `Invoke-WebRequest` to verify ScrapeGraphAI MCP requirements and Crawl4AI stats.

## Overall Assessment

A deep structural audit of the web-scraping skill reveals serious contradictions regarding ethical boundaries and architectural dependencies. While the skill structure is clean, its explicit instructions instruct agents to break its own safety rules and misrepresent hosted services as local open-source libraries.

## Critical Findings

### 1. Contradiction: Bot Evasion vs Safety Boundary
- **Symptom/Location:** `SKILL.md` explicitly forbids bot detection evasion. However, `references/discovery-and-extraction-patterns.md` recommends using `curl_cffi` explicitly to "mimic real browser TLS fingerprints to get past client fingerprinting."
- **Evidence:** Bypassing client fingerprinting is technically evading access controls, which conflicts directly with the skill's golden rule.
- **Impact:** An agent using this skill will be placed in an ethical conflict, potentially generating non-compliant or malicious behavior.
- **Fix:** Remove the `curl_cffi` impersonation flow from the documentation, or explicitly carve out a narrow exception in the Golden Rule for basic TLS impersonation if it is intended to be permitted.

### 2. Undisclosed Managed Service Boundary (ScrapeGraphAI MCP)
- **Symptom/Location:** `references/tool-selection.md` presents ScrapeGraphAI's MCP server as a local exposure of the MIT-licensed open-source package.
- **Evidence:** `Invoke-WebRequest` of the `scrapegraph-mcp` README confirms that it actively requires an `SGAI_API_KEY` and routes data through their managed cloud API, not the local open-source library.
- **Impact:** A user choosing this tool based on its "open source local library" presentation will inadvertently leak data across a cloud boundary and hit unexpected paywalls/API requirements.
- **Fix:** Split the ScrapeGraphAI recommendation: clearly label the Python library as self-hosted/local, and explicitly label the MCP server as a managed, API-keyed cloud service.

## Important Findings

### 3. Missing Static-HTML Transformation Path
- **Symptom/Location:** The decision tree forces users into either basic `httpx` (for APIs) or `Crawl4AI` (for clean Markdown/LLM extraction). 
- **Evidence:** There is no lightweight, non-browser path to convert static HTML into Markdown. 
- **Impact:** A simple static page scrape will incur the massive overhead of a headless browser (via Crawl4AI) just to get Markdown output.
- **Fix:** Add a middle branch to `tool-selection.md` recommending `httpx` + `markdownify` or similar lightweight static HTML extractors.

## Advisory Findings

### 4. Overly Restrictive Authentication Retry Logic
- **Symptom/Location:** `discovery-and-extraction-patterns.md` categorically states that 401/403 errors "shouldn't retry".
- **Evidence:** While blind retrying is bad, remediation workflows (e.g., refreshing a token and trying exactly once more) are standard engineering practice.
- **Impact:** Legitimate session-refresh logic might be rejected by the agent.
- **Fix:** Soften the language to permit at most one retry following an explicit credential/session refresh.
