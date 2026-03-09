# spec-x

An executable specification that turns any web application into an MCP server — making services accessible through natural language conversation instead of visual interfaces.

## What This Is

`spec-x-v2.md` is a document you hand to an AI coding agent. The agent reads it, asks you about a target website, and then autonomously reverse-engineers the site's API, builds a typed TypeScript client, wraps it in an [MCP server](https://modelcontextprotocol.io/), and delivers a working project you can connect to Claude, Cursor, or any MCP-compatible AI assistant.

The result: instead of clicking through a web app, you just say what you need in conversation.

## Why

Many web applications lock useful services behind interfaces that assume you can see, click, and navigate complex page structures. This methodology removes the interface. The same service becomes accessible through conversation — you just say what you need.

Every design decision in the spec flows from one principle: **the user's experience is the source of truth, not the code and not the UI.**

## How to Use It

### 1. Set up a new project directory

```bash
mkdir my-mcp-server
cd my-mcp-server
```

### 2. Copy the spec into your project

Download [`spec-x-v2.md`](spec-x-v2.md) and place it in your project directory:

```bash
curl -O https://raw.githubusercontent.com/JCrossman/spec-x/main/spec-x-v2.md
```

### 3. Open your AI coding agent and point it at the spec

The spec is agent-agnostic — it works with any AI coding agent that can read files and execute commands. It was developed and tested using [GitHub Copilot](https://github.com/features/copilot) in the CLI.

**GitHub Copilot:**
```bash
copilot
# Then tell it:
# "Read spec-x-v2.md and execute it. The target website is https://example.com"
```

**Claude Code:**
```bash
claude
# Then tell it:
# "Read spec-x-v2.md and execute it. The target website is https://example.com"
```

**Cursor / Other agents:**
Open the project directory, attach or reference `spec-x-v2.md`, and instruct the agent to read and execute it against your target website.

### 4. Follow along

The agent will:
1. **Ask you about the website** — what you use it for, what outcomes you need (~5 min)
2. **Open a browser for you to log in** — you enter credentials directly, the agent never sees your password (~15 min)
3. **Analyze the captured traffic** — fully autonomous (~10 min)
4. **Build the MCP server** — fully autonomous (~30-60 min)
5. **Ask you to validate** — confirm the tools return what you need (~15 min)
6. **Deliver** — working project with tests, docs, and setup instructions

**Total time: 1-3 hours** depending on site complexity.

### 5. Connect it to your AI assistant

The agent will generate the exact configuration, but it looks like this:

**Claude Desktop** (`claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["/path/to/my-mcp-server/build/src/mcp/server.js"]
    }
  }
}
```

**Claude Code:**
```bash
claude mcp add my-server node /path/to/my-mcp-server/build/src/mcp/server.js
```

## What You'll Need

- **Node.js 18+** and npm
- **An AI coding agent** (GitHub Copilot, Claude Code, Cursor, or similar)
- **A browser** (Chromium is installed automatically via Playwright)
- **Your login credentials** for the target web application (you enter these yourself in a browser window — the agent never handles your password)

## What the Spec Produces

A complete TypeScript project:

```
my-mcp-server/
  src/
    api/           # Direct API/HTML client with typed errors, retry, rate limiting
    mcp/           # MCP server with one tool per user outcome
    types/         # Outcome-shaped TypeScript interfaces
  tests/           # Unit tests with captured HTML/JSON fixtures
  experience-contract.md   # Source of truth for what the project delivers
  README.md        # Setup and usage instructions
```

The spec handles five API protocols: REST, SOAP, GraphQL, Form-based RPC, and server-rendered HTML (parsed with cheerio). It builds auth flows, CSRF token handling, pagination, search filters, session encryption, and comprehensive error handling — all driven by what the user needs, not what the API exposes.

## Reference Implementation

The [Edmonton Move Learn Play](https://github.com/JCrossman/edmonton-move-learn-play) MCP server was built by executing spec-x against the [City of Edmonton's Move.Learn.Play](https://movelearnplay.edmonton.ca) recreation portal. It demonstrates the full output: 14 MCP tools, browser-based auth, HTML parsing, search with filters, session encryption, and markdown-formatted responses.

You can study it as an example of what the spec produces, but you don't need it to use spec-x — the spec is self-contained.

## How It Works (7 Phases)

| Phase | What Happens | Who's Involved |
|-------|-------------|----------------|
| **0. Setup** | Environment check, scope agreement, experience contract | Human + Agent |
| **1. Reconnaissance** | Playwright captures network traffic while you browse | Human + Agent |
| **2. Analysis** | HAR files parsed, endpoints mapped to outcomes | Agent (autonomous) |
| **3. API Client** | TypeScript client with auth, retry, typed errors | Agent (autonomous) |
| **4. MCP Server** | One tool per outcome, connection management, tests | Agent (autonomous) |
| **5. Validation** | Human verifies each outcome works in conversation | Human + Agent |
| **6. Delivery** | README, client config, final verification | Agent (autonomous) |

Phase 7 covers updating an existing project when the target site changes.

## Security

- **Passwords never touch the agent** — you log in via a real browser window
- **Session data encrypted at rest** — AES-256-GCM with machine-specific keys
- **HAR files treated as secrets** — gitignored, never committed
- **Rate limiting built in** — minimum 2-second delay between requests
- **No write operations without approval** — the agent always asks before creating, updating, or deleting anything on the target site

## License

[MIT](LICENSE)
