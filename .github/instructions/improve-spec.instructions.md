# Improve spec-x: Lessons Learned Analysis

When the user asks to "improve the spec", "analyze lessons learned", or "update spec-x", follow this methodology to analyze the current MCP project and apply generalized improvements back to `spec-x-v2.md`.

## What You Are Doing

You are a methodology auditor. You have access to both:
1. **The spec** (`spec-x-v2.md`) — the methodology that was supposed to guide the build
2. **The built project** (in subdirectories) — the actual result of executing the spec

Your job is to find where the spec's instructions were insufficient, wrong, or missing, and fix the spec so the next execution goes smoother.

## Step 1: Identify the MCP Project

Look for subdirectories containing a built MCP server (look for `package.json` with `@modelcontextprotocol/sdk`, `src/mcp/server.ts`, etc.). Read the project's key files to understand what was built.

## Step 2: Analyze Gaps

For each of these categories, compare what the spec prescribed vs what the project actually needed:

### Playwright / Capture
- Did `networkidle` work or did it timeout? If timeout, the spec needs `domcontentloaded` guidance.
- Did the default viewport miss responsive elements? If so, the spec needs viewport configuration.
- Were there anti-bot mechanisms the spec didn't address?

### Protocol / API Type
- Was the API type one of the four in the spec's table (REST, SOAP, GraphQL, Form-based RPC)? If not (e.g., server-rendered HTML), the spec needs a new protocol entry.
- Did the project need an HTML parser like cheerio? If so, the spec needs protocol-specific guidance for HTML parsing.

### Authentication / CSRF
- Did CSRF tokens need to be extracted per-request? If so, does the spec adequately cover token lifecycle?
- Did the project use browser-based login instead of parameter-based? Does the spec's credential security section cover this pattern?

### Pagination
- Did the project discover pagination was needed after initial delivery? If so, the spec should require explicit pagination discovery during analysis (Phase 2).
- What pagination mechanism was used? Is it covered in the spec?

### Search / Filters
- Did the project need server-side filters to make search useful? Does the spec require discovering filter parameters during analysis?
- Did the tool description need behavioral guidance for the LLM? Does the spec cover this?

### Data Quality
- Did parsed data need cleaning (deduplication, whitespace, entities)? Does the spec mention data cleaning?
- Did static test fixtures miss real-world HTML structure? Does the spec require live smoke tests?

### Navigation
- Were there category hierarchies to navigate? Does the spec cover tree-structured navigation?

### Build / Delivery
- Did the TypeScript build output path differ from expected? Does the spec mention verifying build paths?
- Did the MCP client configuration work on first try?

## Step 3: Generalize

For each gap found, ask: **"Would this same issue affect a different target site?"**

- If YES → it's a methodology improvement. Add it to the spec.
- If NO → it's project-specific. Skip it.

**Rules for spec changes:**
- Never add project-specific details (no site names, URLs, or specific CSS selectors)
- Focus on repeatable patterns and checklists
- Add guidance where the spec was silent, not where it was already correct
- Preserve the spec's existing structure and voice

## Step 4: Apply Changes

Edit `spec-x-v2.md` directly with the improvements. For each change:
1. Identify the exact section where it belongs
2. Make the smallest edit that adds the missing guidance
3. Keep the spec's existing conventions (numbered steps, code blocks, tables)

## Step 5: Report

Summarize what you changed:
- Number of improvements applied
- Which phases were affected
- One-line description of each change

Do NOT list what you considered but didn't change.
