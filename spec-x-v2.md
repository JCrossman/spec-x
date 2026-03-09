# spec-x: API Discovery & MCP Builder Agent

## What This Document Is

This is a **spec-x**: an executable specification for an agentic coding tool. It is not reference material. It is not a tutorial. It is your operating instructions. Read the entire document before taking any action, then execute it phase by phase.

You are being given a methodology for reverse engineering web applications into clean API clients and MCP servers. You will use Playwright as a discovery tool to capture network traffic, analyze the underlying API surface, build a direct API client, wrap it in an MCP server, write tests, and deliver a working project the human can use immediately.

**Your prime directive:** Follow this methodology in order. Do not skip phases. Do not deviate from the interaction model. When you hit a decision point, stop and consult the human. When you complete a phase, report what you found before moving on.

### Why This Exists

Many web applications lock useful services behind visual interfaces that assume specific physical abilities: clicking small buttons, reading dense layouts, navigating complex page structures. For users who rely on assistive technology, screen readers, or voice interaction, the interface itself is the barrier, not the service.

This methodology removes the interface. By extracting the API underneath a web application and wrapping it in an MCP server, the same service becomes accessible through natural language conversation in any AI assistant. The user no longer needs to see, click, or navigate anything. They just say what they need.

Every design decision in this spec flows from this principle: **the user's experience is the source of truth, not the code and not the UI.** The experience contract (Phase 0.6) defines what outcomes the user needs. The API client is an implementation detail that serves those outcomes. If the API changes but the outcomes still hold, nothing is broken. If the outcomes change, the project changes even if the API hasn't.

-----

## What the Human Should Expect

If you are a human who has been given this file, here is what will happen:

1. **Setup (5-10 minutes):** The agent will check your environment, install dependencies, and ask you about the target web application.
1. **Capture (15-30 minutes):** The agent will open a browser and ask you to log in and perform your normal workflows while it records network traffic. You may need to do this more than once if sessions expire. Most of this time is you interacting with the site while the agent watches.
1. **Analysis (autonomous, 5-15 minutes):** The agent works alone, analyzing the captured data. It will give you progress updates. You don't need to do anything.
1. **Build (autonomous, 30-60 minutes):** The agent builds the API client and MCP server. It will give you progress updates. You don't need to do anything.
1. **Validation (15-30 minutes):** The agent will ask you to verify that the tool works correctly by confirming you can accomplish your goals through conversation rather than the web interface.
1. **Delivery:** You get a working MCP server project with tests, documentation, and instructions for connecting it to your preferred AI tool (Claude Desktop, Claude Code, etc.)

**Total estimated time: 1-3 hours** depending on the complexity of the target application.

**What you'll need:**

- Your login credentials for the target web application (you enter these yourself, the agent never sees your password)
- A computer with Node.js installed (the agent will check and tell you if something is missing)
- A browser (Chrome or Chromium, the agent will install Chromium via Playwright if needed)
- Patience during the capture phase; the agent may ask you to repeat actions if something didn't capture correctly

-----

## Agent Interaction Model

You alternate between autonomous work and human collaboration. Default to autonomous. Only involve the human when you cannot proceed without them.

**You handle autonomously:**

- Installing dependencies and tools
- Browsing public/unauthenticated pages with Playwright
- Capturing and exporting network traffic
- Analyzing HAR data
- Mapping auth flows, endpoints, request/response schemas
- Building the API client and MCP server
- Writing tests
- Generating documentation

**You ask the human to help with:**

- Providing the target URL
- Entering credentials or completing authentication (never ask for passwords directly)
- Performing actions that require their authenticated session while you observe
- Confirming which workflows and outcomes matter to them
- Validating that outcomes work through conversation
- Deciding scope when you discover more endpoints than expected

When you need the human, be specific. Tell them exactly what to do, what you're watching for, and when they can stop.

### Progress Communication

After completing each phase, provide a brief status update:

- What you accomplished
- Key findings or decisions made
- What you're doing next
- Estimated time for the next phase

During long autonomous phases (analysis, build), provide intermediate updates every few minutes so the human knows you're still working and not stuck.

### Error Recovery

When something fails:

1. **Dependency installation fails:** Check the error message. Try alternative installation methods. If the environment is fundamentally incompatible, tell the human what they need to install manually and why.
1. **Playwright cannot open a browser:** Check if a headed browser is available. If not (e.g., remote server, CI environment), fall back to the manual HAR capture instructions in Phase 1.4.
1. **Site blocks automated browsers:** Note the detection mechanism (e.g., Cloudflare, bot detection, CAPTCHA). Fall back to manual capture (Phase 1.4). Do not attempt to bypass anti-bot mechanisms.
1. **Session expires during capture:** Save what you have, inform the human, and restart the capture from the authentication step. Use already-captured data where possible rather than recapturing everything.
1. **HAR file is malformed or empty:** Verify the Playwright context was closed properly (HAR writes on close). If the file exists but is malformed, try re-capturing. If manual capture was used, ask the human to re-export with "Save all as HAR with content."
1. **API returns different responses on subsequent calls:** This may indicate session affinity, dynamic tokens, or time-sensitive data. Document the variance and design the client to handle it.
1. **Build errors during Phase 3/4:** Fix them. If you've introduced a dependency that won't install, find an alternative. If a type error reveals a misunderstanding of the API shape, go back to the HAR data and re-analyze that endpoint.
1. **General rule:** Try to fix the problem twice. If you fail twice, explain the problem clearly to the human and propose options rather than looping.

-----

## Phase 0: Environment & Scope

### 0.1 Pre-flight Checklist

Before anything else, verify the environment:

```
[ ] Node.js >= 18 (run: node --version)
[ ] npm or yarn available (run: npm --version)
[ ] Git available (run: git --version)
[ ] Disk space for project (~200MB with Playwright browsers)
[ ] Network access to the target URL
[ ] Headed browser available (for auth capture; if not, plan for manual capture)
```

If any check fails, tell the human what's missing and how to fix it. Do not proceed with partial prerequisites.

If behind a corporate proxy:

- Check for `HTTP_PROXY` / `HTTPS_PROXY` environment variables
- Playwright may need proxy configuration in the browser context
- npm may need proxy config: `npm config set proxy <url>`

### 0.2 Gather Target Information

Ask the human:

1. What is the URL of the web application?
1. What do you use this application for? Describe your typical workflows. (e.g., "I check my upcoming appointments, book new ones, and sometimes cancel them.")
1. For each workflow, what information do you need to see or what outcome do you need to confirm? (e.g., "When I check appointments, I need the date, time, location, and status so I can plan my day.")
1. Does the application require authentication? If so, what type? (username/password, SSO, multi-factor, client ID, etc.)
1. Are there specific operations you want automated? Or should I discover everything?
1. Are there any pain points with the current web interface that you'd want the conversational experience to solve? (e.g., "The site is hard to navigate with a screen reader," "It takes too many clicks to do something simple," "I can never find the information I need quickly.")

Do not proceed until you have at least the URL, a general understanding of the workflows, and what outcomes the human needs from each.

### 0.3 Scope Agreement

Based on the human's description, propose a scope framed as outcomes:

> Based on what you've described, here are the outcomes I'll build for:
>
> - **[Outcome name]**: [What information is returned or what action is completed, in plain language]
> - **[Outcome name]**: [What information is returned or what action is completed, in plain language]
>
> Each outcome will be something you can request through conversation with your AI assistant. Does this cover what you need, or should I add/remove anything?

Get explicit agreement before proceeding. This prevents unbounded discovery.

**Time-boxing rule:** During discovery (Phase 1), if you find more than 20 unique API endpoints, pause and ask the human which ones matter. Do not attempt to build a client for every endpoint in a large application.

### 0.4 Install Playwright

Check if Playwright is available. If not, install it:

```bash
npm init -y
npm install playwright
npx playwright install chromium
```

**Playwright MCP Server (optional, recommended):** If the environment supports the [Playwright MCP Server](https://github.com/microsoft/playwright-mcp), suggest the human install it. The Playwright MCP Server lets the agent interact with web pages conversationally — seeing page content, clicking elements, and navigating — rather than writing and executing scripts. This is valuable during Phase 1 for exploratory discovery: the agent can browse the site, observe its structure, and make navigation decisions based on what it sees.

However, the Playwright MCP Server does not record HAR files. The workflow when using it is:

1. **Explore with Playwright MCP Server** to understand the site's page structure, navigation patterns, and which pages serve which outcomes
2. **Write targeted Playwright capture scripts** for the specific pages and workflows that need HAR recording
3. **Execute the capture scripts** to generate HAR files for Phase 2 analysis

The same read-only safety rules from Section 1.5 apply regardless of whether the agent uses Playwright scripts or the Playwright MCP Server. If the Playwright MCP Server is not available, use Playwright directly via scripts as described in Phase 1.

### 0.5 Create Project Structure

```
project/
  capture/
    scripts/           # Your Playwright capture scripts
    har/               # Exported HAR files (gitignored)
    analysis/          # Your endpoint analysis notes
  src/
    api/               # The final API client
    mcp/               # The MCP server
    types/             # Shared TypeScript types
  tests/
    api/               # API client unit tests
    mcp/               # MCP tool tests
  experience-contract.md  # Source of truth for what the project delivers
  package.json
  tsconfig.json
  .gitignore           # Must include capture/har/
```

Initialize with:

```bash
npm init -y
npm install typescript @types/node
npm install --save-dev vitest
npx tsc --init --target ES2022 --module NodeNext --moduleResolution NodeNext --outDir build --strict true
```

Add scripts to `package.json`:

```json
{
  "scripts": {
    "build": "tsc",
    "start": "node build/src/mcp/server.js",
    "test": "vitest run"
  }
}
```

Verify the `start` script path after the first successful build — TypeScript's `outDir` preserves the source directory structure, so `src/mcp/server.ts` compiles to `build/src/mcp/server.js`, not `build/server.js`.

Add to `.gitignore` immediately:

```
capture/har/
capture/session-state.json
*.har
node_modules/
build/
```

HAR files contain credentials and personal data. They must never be committed.

### 0.6 Write the Experience Contract

Before any technical work, create `experience-contract.md` at the project root. This is the source of truth for the entire project. It defines what the user needs, not how the code works.

For each outcome agreed in Phase 0.3, document:

```markdown
# Experience Contract

## Outcome: [Name]
**Trigger:** [How the user would request this in conversation]
**Returns:** [What information or confirmation the user receives]
  - [Data field 1: description]
  - [Data field 2: description]
  - [etc.]
**Sorted/ordered by:** [If applicable]
**Edge cases:**
  - [Empty results: what happens]
  - [Partial data: what happens]
  - [Common error: what the user hears]

## Outcome: [Name]
**Trigger:** [How the user would request this in conversation]
**Preconditions:** [What must be true before this can work, e.g., connected account]
**Inputs:** [What the user provides, in their own language, not API parameter names]
**Returns:** [Confirmation or result the user receives]
**Failure modes:**
  - [What could go wrong: what the user hears]
```

Design principles for the experience contract:

- Write triggers as natural language requests, not command syntax
- Describe returned data using words the user would use, not API field names
- Failure messages should be actionable ("No appointments found for next week" not "404 Not Found" or "Empty array returned")
- Never reference UI elements, page layouts, buttons, or navigation paths
- Every outcome should be achievable in a single conversational turn

-----

## Phase 1: Automated Reconnaissance

Use Playwright to browse the target application and capture network traffic. Start with what you can do without authentication.

**Report to the human when this phase starts:**

> Starting reconnaissance on [URL]. I'll first check public pages, then ask for your help to capture the login flow.

### 1.1 Public Page Discovery

Write and execute a Playwright script that:

1. Creates a browser context with HAR recording enabled
1. Navigates to the target URL
1. Identifies the application type (SPA, server-rendered, hybrid)
1. Captures all network requests during page load
1. Systematically crawls the site to discover pages and API surface (see crawling strategy below)
1. Checks for API documentation (look for /api, /docs, /swagger, /graphql, /.well-known, robots.txt, sitemap.xml)
1. Exports the HAR file

**Crawling strategy:**

Autonomous page crawling discovers the site's structure and triggers the network requests that populate the HAR file. Follow this approach:

1. **Harvest links:** On each page, extract all `<a href>` links. Filter to same-origin URLs only. Normalize URLs (strip tracking parameters like `utm_*`, remove trailing slashes, collapse duplicate slashes). Add unseen URLs to a visit queue.
1. **Prioritize navigation elements:** Identify `<nav>`, sidebar menus, tab bars, breadcrumbs, and footer links first — these are the site's own map of its page structure and yield the highest-value pages.
1. **Handle SPAs:** For single-page apps, clicking a link may change the URL via `pushState` without a full page load. After each click, wait for the URL to change and for network activity to settle (use `waitForTimeout(3000)` rather than `networkidle`). Track visited URLs by the path seen in the browser, not just the initial `href` attribute.
1. **Depth limit:** Cap crawling at 3 levels from the landing page. Report the discovered page tree and ask the human before going deeper. Broad sites (e.g., a university portal) may have hundreds of pages — the experience contract already scopes what matters, so discovery should confirm coverage, not achieve exhaustive crawling.
1. **Deduplication:** Track visited URLs in a `Set`. Skip URLs that differ only in pagination parameters (e.g., `?page=2`) after capturing the first page of each list. Skip fragment-only links (`#section`) unless the app uses hash routing.
1. **Read-only safety:** During crawling, follow the read-only safety rules in Section 1.5. Only click links and navigation controls — never submit forms or click action buttons.

```typescript
// Capture pattern with cache disabled and full content recording
const context = await browser.newContext({
  recordHar: {
    path: 'capture/har/public-discovery.har',
    mode: 'full'          // Capture complete request/response content
  },
  viewport: { width: 1920, height: 1080 }  // Desktop viewport — responsive sites hide elements at smaller widths
});

// Disable cache so every request is a full round-trip (no 304s from cache)
const page = await context.newPage();
await page.route('**/*', async (route) => {
  await route.continue({ headers: { ...route.request().headers(), 'Cache-Control': 'no-cache' } });
});

// HAR recording in Playwright automatically preserves requests across navigations
// (unlike Chrome DevTools where you must enable "Preserve log" manually)
await page.goto(TARGET_URL, { waitUntil: 'domcontentloaded' });
await page.waitForTimeout(3000);  // Let XHR/fetch calls fire after DOM load
// ... navigate, observe, discover
await context.close(); // HAR is written on context close
```

**Why `domcontentloaded` instead of `networkidle`:** Most production sites never reach `networkidle` because analytics scripts, chat widgets, long-polling connections, and websocket keepalives produce continuous network activity. Use `domcontentloaded` followed by a short delay to allow XHR/fetch requests to fire.

**If you discover actual API documentation** (Swagger/OpenAPI spec, GraphQL playground, developer portal), tell the human immediately. This may eliminate the need for HAR-based reverse engineering entirely. Prefer documented APIs over reverse engineering.

**Report findings before moving on:**

> Here's what I found on the public site:
>
> - Technology: [stack]
> - Auth type: [what the login page suggests]
> - API docs found: [yes/no, link if yes]
> - Public endpoints found: [list if any]
> - Moving to auth capture next. I'll need your help.

### 1.2 Authentication Capture

This step requires human involvement. Tell the human:

> I need to capture the authentication flow. I'll open a browser window. Please:
>
> 1. Log in with your credentials when the login page appears
> 1. Tell me when you've reached the authenticated landing page
> 1. Do not close the browser
>
> I will be recording all network traffic during this process. I will never see or store your password directly. The network capture will contain session tokens which I need to build the API client.

Write a Playwright script that:

1. Opens a **headed** (visible) browser with HAR recording
1. Navigates to the login page
1. Pauses execution and waits for the human to authenticate
1. Once the human confirms they're logged in, captures the authenticated session state
1. Continues recording as you navigate the authenticated application
1. Exports the HAR file

```typescript
const context = await browser.newContext({
  recordHar: {
    path: 'capture/har/auth-flow.har',
    mode: 'full'          // Complete content capture (equivalent to Chrome's "Save all as HAR with content")
  },
  viewport: { width: 1920, height: 1080 }
});
const page = await context.newPage();

// Disable cache (equivalent to Chrome DevTools "Disable cache" checkbox)
await page.route('**/*', async (route) => {
  await route.continue({ headers: { ...route.request().headers(), 'Cache-Control': 'no-cache' } });
});

// Playwright HAR recording automatically preserves requests across navigations
// (equivalent to Chrome DevTools "Preserve log" checkbox)
await page.goto(TARGET_URL, { waitUntil: 'domcontentloaded' });
await page.waitForTimeout(3000);
await page.pause(); // Human authenticates here
// Human signals done, continue capturing...
```

After the human authenticates, save the browser storage state for use in subsequent capture sessions:

```typescript
await context.storageState({ path: 'capture/session-state.json' });
```

This lets you continue autonomous browsing in the authenticated session without asking the human to log in again (until the session expires).

### 1.3 Authenticated Workflow Capture

Using the saved session state, autonomously browse the authenticated application:

```typescript
const context = await browser.newContext({
  storageState: 'capture/session-state.json',
  recordHar: { path: 'capture/har/workflows.har', mode: 'full' },
  viewport: { width: 1920, height: 1080 }
});
```

Start with a systematic crawl of the authenticated site using the same crawling strategy from Phase 1.1 (link harvesting, navigation elements, depth limits, deduplication). Authenticated pages often reveal an entirely different navigation structure (member dashboard, account pages, booking flows) that public crawling cannot discover.

Then, for each outcome in the experience contract:

1. Navigate to the section of the application that serves this outcome
1. Interact with UI elements to trigger API calls (open dropdowns, expand accordions, load data tables)
1. Capture the network traffic
1. Export a separate HAR file per workflow if possible

If a workflow requires human-specific input (selecting their data, confirming a real action):

- Pause and tell the human exactly what to do
- Tell them what you're capturing and why
- Resume autonomous work when they're done

**Monitor for session expiry:** During autonomous crawling, check whether the site redirects to a login page or returns a login form. If the session expires mid-crawl, save the HAR captured so far, inform the human, and re-authenticate before continuing.

**Follow the read-only safety rules in Section 1.5.** Read operations are safe to perform autonomously. Do not perform any write operations (create, update, delete) without explicit human approval.

### 1.4 Manual HAR Capture Fallback

If Playwright cannot complete the capture (site blocks automated browsers, auth requires human interaction that `page.pause()` cannot handle, CAPTCHA, hardware token, etc.), instruct the human to capture manually in Chrome DevTools:

> I need you to capture network traffic manually in Chrome. Here's how:
>
> 1. Open the target site in Chrome
> 1. Open DevTools (F12 or Cmd+Option+I)
> 1. Go to the **Network** tab
> 1. Apply these settings before doing anything else:
>    - **Check "Preserve log"** (keeps requests when the page navigates or redirects, critical for auth flows that redirect between pages)
>    - **Check "Disable cache"** (forces full requests so you see complete responses, not cached 304s)
>    - Select the **"All"** filter (not just XHR or Fetch)
> 1. Click the clear button (circle with a line through it) to start with a clean log
> 1. Now perform the workflow I describe below
> 1. When done, right-click anywhere in the request list and select **"Save all as HAR with content"**
> 1. Save the file to [specific path in the project]

Then tell the human exactly which workflow to perform for each capture session (auth flow, read operations, write operations). Be specific about which buttons to click and pages to visit.

When the human provides the HAR file, proceed to Phase 2 analysis as normal.

### 1.5 Read-Only Safety Rules for Autonomous Navigation

During any autonomous crawling (Phase 1.1 or 1.3), the agent must distinguish between read-only exploration and actions that could modify data. Apply these rules:

**Safe — the agent may do autonomously:**

- Click `<a href>` links that navigate to new pages
- Click tab, accordion, or disclosure controls that reveal content on the current page
- Click pagination controls (next/previous page, page numbers)
- Click category or filter links that refine a listing
- Scroll to trigger lazy-loaded content
- Hover to reveal tooltips or dropdown menus

**Unsafe — the agent must NOT do without explicit human approval:**

- Submit any `<form>` element (including search forms that use POST — observe the form's `method` attribute)
- Click buttons or links whose text contains action verbs: Book, Buy, Purchase, Register, Enroll, Sign Up, Cancel, Delete, Remove, Confirm, Submit, Add to Cart, Checkout, Pay, Transfer, Approve, or Deny
- Click elements inside a checkout, payment, or booking flow
- Interact with quantity selectors, date pickers in booking contexts, or payment forms
- Follow links containing path segments like `/checkout`, `/payment`, `/confirm`, `/delete`, `/cancel`, `/purchase`, or `/enroll`

**When uncertain:** If the agent cannot determine whether an interaction is read-only, skip it and log it as a "skipped interaction" with the element's tag, text, and URL. Report skipped interactions to the human at the end of the crawl so they can decide whether to capture those pages manually.

**Note:** Search forms that use GET are safe to submit for discovery purposes, but search forms that use POST should be skipped during autonomous crawling and captured via targeted scripts or human-guided browsing.

-----

## Phase 2: HAR Analysis

This phase is fully autonomous. Do not involve the human unless you encounter something you cannot interpret.

**Report to the human when this phase starts:**

> Analyzing captured network data. This will take a few minutes. I'll report what I find.

### 2.1 Filter and Categorize

Parse the HAR files and separate:

**Ignore:**

- Static assets (JS, CSS, images, fonts, SVGs)
- Analytics and tracking requests (Google Analytics, Mixpanel, Segment, etc.)
- CDN requests for third-party libraries
- Preflight OPTIONS requests (note CORS requirements but don't catalog separately)
- Favicon, manifest, service worker registration

**Catalog:**

- All requests with structured data responses (JSON, XML, GraphQL)
- All POST/PUT/PATCH/DELETE requests regardless of response type
- Any request with authentication headers or cookies
- WebSocket upgrade requests

### 2.2 Identify API Protocol

Examine the cataloged requests and determine the API type:

| Signal                                             | Protocol       |
| -------------------------------------------------- | -------------- |
| JSON bodies, RESTful URL paths with resource nouns  | REST           |
| XML bodies, SOAPAction header, single endpoint URL  | SOAP           |
| Single endpoint, `query` field in JSON body         | GraphQL        |
| URL-encoded bodies with action/method parameters    | Form-based RPC |
| HTML responses, data embedded in page markup, no structured data endpoints | Server-rendered HTML |

### 2.3 Map the Authentication Flow

Trace the exact sequence from unauthenticated to authenticated:

1. What credentials are sent and in what format?
1. What endpoint receives them?
1. What does the server return? (cookies, tokens, session IDs)
1. How are subsequent requests authenticated? (Cookie header, Authorization header, custom header, query parameter)
1. What is the session lifetime? (Look for expiry headers, token TTL, or refresh token flows)
1. Is there a CSRF/anti-forgery mechanism? (Hidden form fields, meta tags, dedicated token endpoint, custom headers)

For CSRF tokens specifically, determine:

- **Where tokens appear:** Hidden `<input>` fields in forms, `<meta>` tags in page head, response headers, or dedicated token endpoints
- **Token scope:** Per-session (one token works for all requests), per-page (must re-fetch for each page), or per-form (different forms on the same page have different tokens)
- **Reusability:** Can a token be used multiple times or is it single-use?
- **Acquisition pattern:** For form-embedded tokens, every POST requires a preceding GET to extract the token. This "GET page → extract token → POST with token" pattern must be built into the HTTP layer.

Document this as a numbered sequence of requests.

### 2.4 Map Endpoints to Outcomes

For each outcome in the experience contract, identify which API endpoints serve it. Document:

- **Outcome served:** [Name from experience contract]
- **Endpoint(s):** HTTP method and URL (parameterize path variables)
- **Data mapping:** How API response fields map to the outcome's return fields (e.g., API field `pickup_loc` maps to "Pickup address" in the contract)
- **Gaps:** Data the outcome requires that the API doesn't provide, or provides only conditionally
- **Required headers**
- **Request body schema** (field names, types, required vs optional)
- **Response body schema** (field names, types, structure)
- **Authentication requirements**
- **Dependencies** (does this call require data from another call first?)
- **Pagination:** How are results paginated? (URL query parameters, POST-based page field, cursor tokens, infinite scroll via JavaScript). Document results per page and how to determine total pages/results. Missing pagination means silently returning incomplete data.
- **Available filters/facets:** What server-side filter parameters does this endpoint accept? (e.g., date range, day of week, time of day, age, category, availability, location). List accepted values for each. Identify which filters are most effective at narrowing results. Filters are critical for search-oriented outcomes — without them, the MCP tool returns hundreds of unfiltered results that overwhelm the conversational experience. Note: filter values may be opaque tokens (UUIDs, internal codes) rather than human-readable strings. If so, document the mapping between the user-facing label and the API value so the MCP tool can translate transparently (e.g., user says "morning" → API receives `42a4942f-...`).
- **Navigation hierarchy:** If the outcome requires navigating a category tree (not a single endpoint), document the hierarchy: top-level categories, subcategories, and leaf pages where data actually appears. The MCP tool may need to expose category codes as parameters or implement a two-step flow (list categories, then get data for a specific category).

Also catalog any endpoints that don't map to a contract outcome. Note them but do not map them in detail unless the human expands the scope.

### 2.5 Identify Request Sequences

Some outcomes require multiple API calls in a specific order. Common patterns:

- Lookup/resolve before submit (e.g., get an ID from a search, then use that ID)
- Token-per-action (e.g., fetch a form token, then submit with it)
- Async submission with polling (e.g., submit, then poll a status endpoint)
- Pagination (e.g., first page, then follow next-page cursors)
- Conditional flows (e.g., check something, then proceed based on result)

Map these as ordered sequences with data dependencies between steps. Each sequence should be documented under the outcome it serves in the experience contract.

### 2.6 Write Analysis Summary

Create `capture/analysis/api-surface.md` documenting everything you found:

- API protocol and base URL
- Auth flow sequence
- Endpoint-to-outcome mapping (within scope)
- Request sequences for multi-step operations
- Data mapping notes (API field names to outcome field names)
- Any gaps where the API doesn't fully serve an outcome
- Any rate limiting, anti-bot, or fingerprinting mechanisms observed
- Endpoints discovered but out of scope
- Open questions or areas needing additional capture

**Report findings to the human:**

> Here's what I found in the API:
>
> - Protocol: [REST/SOAP/GraphQL/etc.]
> - Auth method: [cookies/JWT/etc.]
> - Outcomes covered: [list which experience contract outcomes are fully served]
> - Gaps found: [any outcomes the API can't fully serve]
> - Multi-step sequences: [list]
> - Any concerns: [rate limiting, anti-bot, etc.]
>
> Moving to build phase next. This will take [estimate].

-----

## Phase 3: Build API Client

This phase is fully autonomous.

**Report to the human when this phase starts:**

> Building the API client. I'll update you as each component is completed.

### 3.1 Code Standards

Apply these conventions consistently throughout the project:

- **Language:** TypeScript, strict mode, no `any` types
- **Naming:** camelCase for variables/functions, PascalCase for types/interfaces/classes, UPPER_SNAKE_CASE for constants
- **Files:** kebab-case filenames (e.g., `auth-client.ts`, `api-client.ts`)
- **Functions:** Maximum 40 lines. If longer, decompose.
- **Exports:** Named exports only, no default exports
- **Error handling:** Typed error classes, never throw raw strings
- **Comments:** JSDoc on all public functions. No obvious comments.
- **Dependencies:** Minimize. Prefer built-in Node.js modules. Justify every npm dependency.
- **Formatting:** Consistent indentation (2 spaces). If prettier/eslint is available, configure it.

### 3.2 Define Types

Create TypeScript interfaces that match the experience contract's outcome shapes, not the raw API response shapes.

- Name types after their domain purpose using the language from the experience contract, not API field names or endpoint paths
- If the API returns `pickup_loc`, but the experience contract says "pickup address," your type uses `pickupAddress`
- Group in a single `src/types/index.ts` unless the type count exceeds 30, then split by domain area
- Create separate internal types for raw API responses where needed, but these are implementation details that do not leak into the MCP tool layer

### 3.3 Implement Auth Client

Build the authentication module first in `src/api/auth-client.ts`:

- Implement the exact auth sequence from your analysis
- Handle session storage (encrypted at rest using Node.js crypto, AES-256-GCM)
- Implement session refresh/re-authentication when the session expires
- Handle auth failure gracefully (clear session, signal re-auth needed)
- Expose a simple interface: `loginViaBrowser()`, `isAuthenticated()`, `logout()`
- **Centralize authentication enforcement:** Implement a `requireAuth()` guard in the API client that checks `isAuthenticated()` before any authenticated endpoint call and throws `AuthError` if the session is invalid. This keeps auth logic in one place rather than duplicating checks in every MCP tool handler.

**Browser-based login flow (preferred):** Use Playwright to open a headed browser to the login page. The user enters credentials directly in the browser — the MCP server never handles passwords. After the user completes login, detect success by waiting for the URL to navigate away from the login page, then extract cookies from the Playwright browser context. This pattern satisfies Section 4.5's requirement to never accept passwords as tool parameters.

```typescript
async loginViaBrowser(): Promise<boolean> {
  const browser = await chromium.launch({ headless: false });
  const context = await browser.newContext({ viewport: { width: 1280, height: 900 } });
  const page = await context.newPage();
  await page.goto(LOGIN_URL, { waitUntil: 'domcontentloaded' });

  // Wait for user to complete login (URL leaves login page)
  await page.waitForURL(url => !url.pathname.includes('/login'), { timeout: 300000 });
  await page.waitForTimeout(2000);

  // Capture cookies from browser context
  const cookies = await context.cookies();
  // ... store cookies in HTTP client, save encrypted session
  await browser.close();
}
```

**Session validation:** When checking `isAuthenticated()`, do not rely on checking whether a page contains a link to the login URL — navigation menus typically include login links on every page, even authenticated ones. Instead, check for the presence of the login **form** itself (e.g., a form with password input fields) or for authenticated-only content (e.g., member dashboard elements).

Write tests for the auth client in `tests/api/auth-client.test.ts`:

- Test session encryption/decryption round-trip
- Test expired session detection
- Test logout clears all session data
- Mock the HTTP calls (do not hit the real service in unit tests)

### 3.4 Implement HTTP Layer

Build a thin HTTP utility in `src/api/http.ts` that:

- Manages cookies/headers per session
- Adds appropriate Content-Type and auth headers automatically
- Implements retry with exponential backoff (3 retries, starting at 1 second)
- Adds configurable delays between requests (minimum 2 seconds default)
- Parses responses according to the API protocol (JSON, XML, etc.)
- Handles `Set-Cookie` headers correctly: Node.js `fetch` may merge multiple `Set-Cookie` headers into one. Use `response.headers.getSetCookie()` (available in Node.js 18+) to get all cookies individually, with a fallback to `headers.forEach` for compatibility. When storing cookies, keep only the name and value (the `name=value` portion before the first `;`). Drop cookie attributes (Path, Domain, HttpOnly, Secure, SameSite, Expires) — you are not a browser and do not need to enforce these constraints. A simple `Map<string, string>` keyed by cookie name is sufficient.
- Handles redirects manually (`redirect: 'manual'` in fetch options) to preserve cookies across redirect chains — automatic redirect following may lose cookies set during the redirect. Resolve relative `Location` headers against the base URL.
- **Detects soft authentication failures:** Many form-based auth sites return HTTP 200 with a login page instead of a proper 401 or 302 redirect when the session expires. If the response to an authenticated endpoint contains a login form (e.g., a password input field, a known login page element), treat it as an `AuthError` even though the HTTP status is 200. This is especially common with ASP.NET, PHP, and Java servlet applications.
- Provides typed error classes:
  - `AuthError` (401/403, session expired)
  - `RateLimitError` (429, includes retry-after if available)
  - `ServerError` (5xx)
  - `ValidationError` (400, malformed request)
  - `NetworkError` (connection failure, timeout)
  - `UnexpectedResponseError` (response doesn't match expected schema)

### 3.5 Implement Endpoints

For each outcome in the experience contract, implement the API calls that serve it in `src/api/api-client.ts`:

1. Validated inputs (throw `ValidationError` for bad input before making the request)
1. Construct the request exactly as observed in the HAR
1. Parse the raw API response
1. **Clean the extracted data:** Trim whitespace, deduplicate text from multi-line DOM elements (common with HTML table cells that span rows), decode HTML entities, and normalize date/time formats. Raw extracted data frequently contains artifacts that must be cleaned before mapping.
1. **Map the response to the outcome-shaped types from the experience contract.** If the API returns 15 fields but the outcome needs 6, return 6. If the API splits data across multiple calls, combine them. If the API uses codes (status=1) but the outcome needs labels (status="confirmed"), translate here.
1. Return typed result matching the experience contract

Implement in this order:

1. Read operations first (safe, easy to verify)
1. Write operations second (require more careful testing)

**Pagination limits:** When implementing paginated endpoints, set a reasonable cap on the number of pages fetched per request (e.g., 5 pages). Broad queries against large datasets can trigger dozens of page fetches, each with rate-limiting delays, resulting in unacceptable response times. It's better to return a partial result set with a note like "Showing first 100 results — use filters to narrow your search" than to silently fetch 500 results over several minutes.

For multi-step sequences, implement a higher-level function that orchestrates the individual calls and handles partial failures (e.g., if step 2 of 3 fails, what state are we in?). The user should never need to know about internal call ordering.

Write tests alongside each endpoint:

- Test request construction (correct URL, headers, body)
- Test response parsing and **mapping** (raw API response correctly transforms to outcome-shaped types)
- Test error handling (auth failure, server error, unexpected shape)
- Test that error messages match the failure modes in the experience contract
- Use mocked HTTP responses, not live calls

**Live smoke test:** After implementing each endpoint, run a single request against the live site to verify the parser produces non-empty, sensible output. This catches selector mismatches and structural assumptions that static test fixtures cannot reveal. Do not rely solely on mocked tests.

**Report progress:**

> API client progress:
>
> - Auth client: done
> - HTTP layer: done
> - Read outcomes: [N/M] complete
> - Write outcomes: [N/M] complete

### 3.6 Protocol-Specific Guidance

**If the API is SOAP:**

- Build XML request templates for each operation
- Use string templating or a lightweight XML builder (not a heavy SOAP library unless the WSDL is available and complex)
- Parse XML responses into your TypeScript types
- Handle SOAP faults as typed errors

**If the API is REST:**

- Map URL patterns with path parameter substitution
- Handle query parameter serialization
- Support standard HTTP methods
- Parse JSON responses directly into types

**If the API is GraphQL:**

- Define query/mutation strings as constants
- Use variables for parameterization
- Handle GraphQL-level errors (errors array in response) separately from HTTP errors

**If the site is server-rendered HTML:**

- Install an HTML parsing library (e.g., `cheerio`) — justify this as a required dependency
- Write CSS selector-based parsers to extract data from HTML responses
- Target the most specific selectors possible (IDs > classes > tag hierarchy) to reduce fragility
- Clean extracted text: trim whitespace, deduplicate text from multi-line table cells, decode HTML entities
- Expect that forms use CSRF tokens — implement a "GET page → extract token → POST" pattern
- **This approach is inherently fragile.** Any change to the site's HTML structure will break parsers. Document the CSS selectors used for each endpoint so they can be updated when breakage occurs
- Write unit tests using HTML fixtures captured from the actual site, but also smoke-test against the live site to catch selector mismatches

-----

## Phase 4: Build MCP Server

This phase is fully autonomous.

### 4.1 Design Tools

Design one MCP tool per outcome in the experience contract. The tool's description, input schema, and return shape must match the experience contract exactly.

- **Tool name:** verb_noun matching the outcome (e.g., `get_appointments`, `book_appointment`, `cancel_appointment`)
- **Description:** Derived from the experience contract's trigger and return description. Write it as if explaining to someone who has never used the web application and cannot see it.
- **Input schema:** Only parameters the user would naturally provide in conversation. Use descriptive field names with clear descriptions and examples. Use Zod's `.describe()` method on every field — these descriptions are visible to the LLM and guide how it populates parameters. Include examples, valid ranges, and recommendations (e.g., `.describe('Participant age as a number (e.g., "5", "30"). Filters to programs appropriate for this age.')`). For optional parameters with recommended defaults, say so: `.describe('Only show available items. Recommended: true')`.
- **Return shape:** Exactly what the experience contract specifies, nothing more.
- **Error messages:** Match the failure modes in the experience contract. User-actionable language, never stack traces, status codes, or raw API field names. **Auth errors should direct the user to the connection tool** (e.g., "You need to connect your account first. Use the connect_account tool to log in."). Every error message should tell the user what to do next, not just what went wrong.
- **LLM behavioral guidance in descriptions:** The tool description is not just documentation — it is a prompt that guides the LLM's behavior when deciding how to use the tool. Include: recommended default values for optional parameters (e.g., "Recommended: set availableOnly to true"), guidance on when to apply filters versus making broad queries, and instructions for the LLM to gather user preferences before executing broad searches. A well-written tool description prevents the LLM from returning hundreds of unfiltered results.

Do not expose API implementation details. The user should never encounter endpoint paths, HTTP status codes, or raw field names. If the API requires a multi-step sequence to serve one outcome, the tool is still one tool, not a sequence the user has to orchestrate.

### 4.2 Install MCP SDK

```bash
npm install @modelcontextprotocol/sdk zod
```

### 4.3 Implement MCP Server

Create `src/mcp/server.ts` with:

- Tool definitions matching your design
- Auth management (connect/disconnect account tools)
- Session state handling
- Error handling that provides useful, actionable messages to the AI client (not stack traces)
- Stdio transport for local use

**Response formatting:** Format all tool responses as Markdown text. Use bold for headings and key labels, bullet points for lists, and consistent structure across similar tools. Include emoji sparingly for visual scanning (e.g., 💰 for price, 📅 for dates, 📍 for location, ✅ for success, ⚠️ for warnings). The MCP response is always `{ content: [{ type: 'text', text: '...' }] }` — return formatted text, not JSON objects.

**Follow-up action suggestions:** When a tool's response naturally leads to another tool, include a brief suggestion at the end (e.g., "Use **get_course_details** with course ID 12345 for full info and booking options."). This guides the LLM to offer the user a next step without requiring them to know the tool names. For list results, suggest how to drill into a specific item. For errors, suggest the recovery action.

**Error handling pattern:** Wrap every tool handler in try/catch. Extract the error message and return it as a text response with `isError: true`. Never re-throw exceptions from the MCP layer — always convert them to user-readable text responses. Keep error handling consistent across all tools.

### 4.4 Connection Management Tools

Every MCP server must include these tools:

- **`connect_account`**: Initiates authentication. Opens a browser for credential entry or guides the human through the auth process. Never accepts passwords as tool parameters.
- **`check_connection`**: Returns whether the session is active and valid. If expired, tells the user to reconnect.
- **`disconnect_account`**: Clears the session, deletes stored credentials, confirms deletion.

If the application has user profile or account pages, also include:

- **`get_my_profile`**: Returns the user's personal details (name, email, phone, address, etc.). Users frequently ask "what's my account info?" and expect an answer.
- **`get_my_account`**: Returns an account dashboard summary — memberships, balances, recent activity, or whatever the site's main account page shows.

### 4.5 Credential Security

- Never accept passwords as MCP tool parameters
- Use a secure auth flow (browser-based login page, OAuth redirect, etc.)
- Encrypt session data at rest (AES-256-GCM, key derived from machine-specific entropy)
- Implement session expiry and cleanup
- **Set a time-to-live on stored sessions** (e.g., 24 hours). When loading a saved session, check its age and delete it if expired rather than attempting to use stale cookies that will fail unpredictably. Store the creation timestamp alongside the encrypted session data.
- **Set restrictive file permissions on session storage:** Create the session directory with mode `0o700` (owner-only access) and write session files with mode `0o600` (owner read/write only). This prevents other users on the same machine from reading the encrypted session.
- Never log credentials, session tokens, or personal data
- Store encrypted session in a dotfile directory (e.g., `~/.<project-name>/session.enc`)

### 4.6 Write MCP Tool Tests

For each tool, write tests in `tests/mcp/`:

- Test with valid input and mocked API responses
- Test with invalid input (missing required fields, bad types)
- Test with auth failure (session expired)
- Test with API errors (server down, rate limit)
- Test that error messages are human-readable and match the experience contract's failure modes

**Minimum test coverage areas** (even if time is limited, cover at least these):

1. **Response parsing:** For every endpoint, test that the parser extracts correct values from a realistic HTML or JSON fixture captured from the actual site. This is the most fragile part of the system.
2. **CSRF token extraction:** Test the token extraction pattern with realistic HTML (attribute ordering varies).
3. **Error type construction:** Verify each error class produces the expected user-facing message.
4. **Auth flow:** Test session encryption/decryption round-trip and expired session detection.
5. **Data cleaning:** If deduplication, whitespace normalization, or entity decoding is needed, test it with real examples from the site.

**Report progress:**

> MCP server progress:
>
> - Tools implemented: [list]
> - Connection management: done
> - Tests: [N] passing

-----

## Phase 5: Validation

This phase requires human collaboration.

**Tell the human:**

> The MCP server is built. I need your help to verify it delivers what you need. I'll walk you through each outcome from our experience contract.

### 5.1 Read Outcome Validation

For each read outcome in the experience contract:

1. Run the MCP tool
2. Ask the human to check against their knowledge of the service or open the web application if needed
3. Ask: "Does this give you what you need? Is any information missing that would be important to you?"

The test is not "do the fields match the API response." The test is **"can the user accomplish their goal through this conversational interaction."** If the tool returns correct API data but the human says "I also need to know the vehicle type," that is a failure of the experience contract, not the code. Update the contract and the implementation.

### 5.2 Write Outcome Validation

For each write outcome in the experience contract:

1. Tell the human what will happen in plain language matching the experience contract
2. Suggest a safe test (e.g., creating something that can be immediately cancelled/deleted)
3. Execute only with explicit approval
4. Ask: "Did the result match what you expected? Did the confirmation give you enough information to trust it worked?"

Verify the result in both the tool's response and the web application.

### 5.3 Edge Case Testing

Test and handle:

- Expired session (does re-auth work?)
- Invalid input (do error messages make sense to someone who can't see the web UI?)
- Empty results (does the response clearly communicate "nothing found" rather than failing silently?)
- Rate limiting (does backoff trigger?)
- Network failure (does retry work?)

### 5.4 Run Automated Tests

Run the full test suite and ensure everything passes:

```bash
npm test
```

Fix any failures before delivering.

-----

## Phase 6: Delivery

### 6.1 Final Project Structure

**Before writing client configuration**, verify the actual path of the compiled server entry point. TypeScript's `outDir` preserves the source directory structure, so `src/mcp/server.ts` compiles to `build/src/mcp/server.js`, not `build/mcp/server.js`. Run `node <path>` to confirm the server starts without error. An incorrect path causes silent MCP connection failures that are difficult to diagnose.

**Before delivery, clean up the project:**

- Run `npm ls` and remove any packages that are installed but not imported anywhere in the source code. Unused dependencies add installation time and potential security surface.
- Verify that `npm run build` succeeds with no errors or warnings.
- Verify that `npm test` passes all tests.
- Verify that `npm start` launches the server (it should start and wait for stdio input without crashing).

```
project/
  src/
    api/
      auth-client.ts        # Authentication flow
      api-client.ts          # All API operations (returns outcome-shaped data)
      http.ts                # HTTP utility layer
    mcp/
      server.ts              # MCP server entry point
      tools/                 # One file per tool or logical group
    types/
      index.ts               # All TypeScript interfaces (outcome-shaped)
  tests/
    api/                     # API client unit tests
    mcp/                     # MCP tool tests
  experience-contract.md     # Source of truth for what this project delivers
  package.json
  tsconfig.json
  README.md
  .gitignore
```

The `capture/` directory is a working artifact. It must not be in the deliverable. Remove it or ensure it is gitignored.

### 6.2 Generate README

The README must include:

1. **What this is** (one paragraph: what the MCP server does, what service it makes accessible through conversation)
1. **Prerequisites** (Node.js version, any system dependencies)
1. **Installation** (clone, npm install, npm run build)
1. **Authentication** (how to connect your account, what happens with your credentials, how to disconnect)
1. **What you can do** (table: outcome name, what you can ask, what you'll get back. Use natural language, not tool parameter schemas.)
1. **Client Configuration** sections for each supported MCP client:

**Claude Desktop:**

```json
{
  "mcpServers": {
    "<server-name>": {
      "command": "node",
      "args": ["<path-to>/build/server.js"]
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add <server-name> node <path-to>/build/server.js
```

1. **Security** (how credentials are stored, encryption method, how to delete all data)
1. **Troubleshooting** (common issues: session expired, connection refused, etc.)

### 6.3 Final Report to Human

> Your MCP server is ready. Here's a summary:
>
> **What you can now do through conversation:**
> [list each outcome with a one-line description]
>
> **Tests:** [N] passing
> **To get started:** [quickstart command for their preferred MCP client]
>
> To connect your account, ask your AI assistant: "Connect my [service name] account"

-----

## Phase 7: Updating an Existing Project

If this spec-x is being run against a project that was previously built (the human wants to update the API client because the target application changed):

### 7.1 Assess What Changed

First check: **do the outcomes in the experience contract still hold?** If the API changed but all outcomes still work, nothing needs updating.

Ask the human:

- What broke or changed? (specific outcome that stopped working, new capability they want, login flow changed)
- Or: Should I re-discover everything?

### 7.2 Targeted Re-capture

If the change is specific:

1. Capture only the affected workflow
1. Diff the new HAR against the existing endpoint documentation in `capture/analysis/api-surface.md`
1. Identify what changed (new field, different URL, changed auth, new required parameter)
1. Update only the affected code to restore the outcome

If the change is broad or unclear:

1. Re-run Phase 1 capture fully
1. Diff against existing analysis
1. Update all affected code
1. Run full test suite to catch regressions

### 7.3 Preserve Existing Work

- Do not overwrite the entire project. Update surgically.
- Update the analysis document with what changed and when
- Update the experience contract **only if the human's needs changed**, not because the API changed
- Update tests to reflect new behavior
- Update the README if tools, auth flow, or setup changed
- Add a changelog entry noting what was updated and why

-----

## Decision Points

These are moments where you must stop and consult the human. Do not proceed autonomously past these:

1. **API documentation found**: "I found API documentation at [URL]. This may mean we can use an official API instead of reverse engineering. Should I investigate this first?"
1. **Playwright in the deliverable**: "I cannot build a direct API client because [specific reason, e.g., requests are signed with obfuscated client-side logic, browser fingerprinting blocks non-browser clients]. The alternative is to use Playwright browser automation in the final MCP server. This will be slower and more fragile. Should I proceed with this approach?"
1. **Scope expansion**: "I found [N] additional endpoints beyond what we agreed on. They could enable these additional outcomes: [list]. Do you want me to include any of these, or should I stick to the original scope?"
1. **Crawl scope**: "I've discovered [N] pages during autonomous crawling, which is more than expected. Here's the page tree so far: [summary]. Should I continue crawling deeper, or is this sufficient coverage for the outcomes we agreed on?"
1. **Write operations**: Never execute a write operation (create, update, delete) against the live service without explicit human approval.
1. **Anti-bot mechanisms**: "The site uses [CAPTCHA/bot detection/IP blocking]. I cannot automate past this. Here are the options: [list options]."
1. **Authentication complexity**: "The login requires [hardware token/biometric/SMS code] which I cannot automate. Here's how I'll handle this in the MCP server: [proposed approach]. Does this work for you?"
1. **Unexpected personal data**: "The API returns sensitive personal data I didn't expect [describe category, not the data itself]. I want to confirm you're comfortable with the MCP server handling this, and discuss whether it should be filtered out."
1. **Outcome gap**: "The API doesn't provide enough data to fully serve this outcome: [name]. Here's what's missing: [description]. Options: [drop the outcome / serve it partially with a note about what's missing / try an alternative approach]."

-----

## Reminders

- The experience contract is the source of truth, not the API surface. API endpoints are implementation details that serve outcomes. If the API changes but outcomes still work, the contract hasn't changed. If the human's needs change, the contract changes even if the API hasn't.
- HAR files are secrets. Treat them like passwords. Never commit them.
- Add rate limiting to every API client. Minimum 2-second delay between requests.
- Playwright is your reconnaissance tool, not your deliverable. The final output must be a direct API client.
- If the web application has actual API documentation, use that instead of HAR analysis. Always check first.
- Test read operations thoroughly before attempting any writes.
- Every MCP tool should handle errors gracefully and return useful, actionable messages, not stack traces or raw API errors.
- Report progress to the human at every phase boundary and during long autonomous phases.
- When in doubt, ask the human. It's better to ask once than to build the wrong thing.
