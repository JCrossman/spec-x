# Copilot Instructions

## What This Repository Is

This repository contains **spec-x**, an executable specification ("spec") that instructs an AI coding agent to reverse-engineer a web application's API and build an MCP server from it. The file `spec-x-v2.md` is the core — it is not reference documentation but a step-by-step methodology to be executed in order.

This is a **documentation-only repo** — it contains no application code, no build steps, and no tests. The deliverables are the spec itself and its supporting files.

The [Edmonton Move Learn Play](https://github.com/JCrossman/edmonton-move-learn-play) MCP server is a reference implementation built by executing the spec. It lives in a separate repository.

The spec drives a 7-phase workflow: Environment Setup → Playwright Reconnaissance → HAR Analysis → API Client Build → MCP Server Build → Human Validation → Maintenance/Updates.

## How the Spec Is Used

The spec is executed in a **separate project directory**, not in this repo. The workflow is:

1. Create a new project directory and copy `spec-x-v2.md` into it
2. Open an AI coding agent (Copilot, Claude Code, Cursor) and tell it to read and execute the spec against a target website
3. The agent follows the 7 phases autonomously, consulting the human at defined decision points
4. The result is a working MCP server project in that directory

When working in this repo, you are editing the methodology itself — not executing it.

## Architecture & Key Concepts

- **Experience Contract** (`experience-contract.md`): The source of truth for any project built from this spec. It defines user outcomes in natural language — not API shapes, not UI flows. All types, tools, and error messages trace back to this contract.
- **Outcome-driven design**: The spec maps API endpoints to user outcomes, not the other way around. API field names are translated to user-facing language.
- **Five supported protocols**: REST, SOAP, GraphQL, Form-based RPC, and Server-rendered HTML. For HTML sites, use cheerio for parsing — there is no structured API.
- **Phased execution with decision points**: Phases must be executed in order. Certain moments (listed in "Decision Points") require stopping and consulting the human before proceeding.
- **Playwright is reconnaissance, not delivery**: Playwright captures network traffic during discovery. The final deliverable is always a direct API/HTML client — never browser automation.
- **Read-only safety boundary**: During autonomous page crawling, the agent follows links and navigation controls but never submits forms or clicks action buttons (Book, Buy, Delete, etc.). Uncertain interactions are skipped and reported to the human.
- **Tool descriptions are LLM prompts**: MCP tool descriptions guide the LLM's behavior — when to filter, what defaults to use, when to ask the user for preferences. They're not just documentation.

## Generated Project Conventions

The spec prescribes detailed conventions for the MCP server projects it produces (TypeScript strict mode, typed error classes, named exports, rate limiting, etc.). These are fully documented in `spec-x-v2.md` itself — refer to the spec when you need specifics about generated project code style, project structure, or security rules.

## Repo-Specific Files

- **`spec-x-v2.md`**: The executable spec. This is the core deliverable. Changes here affect every future project built from the spec.
- **`.github/instructions/improve-spec.instructions.md`**: A Copilot prompt-file instruction that activates when the user asks to "improve the spec." It defines a methodology-audit workflow for analyzing a built MCP project and applying generalized lessons back into `spec-x-v2.md`.

## Editing the Spec

When modifying `spec-x-v2.md`:

- **Maintain the voice**: Direct, imperative, prescriptive. The spec gives orders to an AI agent — it's not a tutorial or reference guide.
- **Generalize, don't specialize**: Never add project-specific details (site names, URLs, specific CSS selectors). Every addition should help across *any* target website.
- **Preserve phase order**: The 7 phases are sequential by design. Add guidance within existing phases rather than inserting new ones.
- **Smallest edit that works**: Add guidance where the spec was silent, don't rewrite what's already correct. Keep existing conventions (numbered steps, code blocks, tables).
- **Decision points are sacred**: If a change affects when the agent should consult the human, update the Decision Points section accordingly.

## Human Interaction Model

- Default to autonomous work. Only involve the human at defined decision points.
- When asking the human for help, be specific: what to do, what you're watching for, when they can stop.
- Report progress at every phase boundary and during long autonomous phases.
- If something fails twice, explain the problem and propose options rather than looping.
