# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

BrowserTools MCP is a monorepo with three independent components that form a pipeline:

```
MCP Client (IDE) → MCP Server (stdio) → Node Server (HTTP, port 3025) → Chrome Extension
```

| Component | Path | Type | Build |
|---|---|---|---|
| `browser-tools-mcp` | `/browser-tools-mcp` | TypeScript (npm) | `npm run build` |
| `browser-tools-server` | `/browser-tools-server` | TypeScript (npm) | `npm run build` |
| `chrome-extension` | `/chrome-extension` | Plain JS | No build step |

### Running Services

- **browser-tools-server**: `cd browser-tools-server && node dist/browser-connector.js` (listens on port 3025, auto-discovers ports 3025–3035 if occupied)
- **browser-tools-mcp**: `cd browser-tools-mcp && node dist/mcp-server.js` (communicates via stdio, not HTTP; requires browser-tools-server to be running first)

### Non-obvious Caveats

- The MCP server uses **stdio transport** (not HTTP). To test it, pipe JSON-RPC messages via stdin. It auto-discovers the browser-tools-server by scanning ports 3025–3035.
- There are **no tests, no linter config, and no CI/CD** in this repository. Validation is done by building (`tsc`) and running the servers.
- The `browser-tools-server` depends on `puppeteer-core` for Lighthouse audits, which requires a real Chrome/Chromium browser to be installed for audit features to work. The core log-capture endpoints work without Chrome.
- Environment variables `BROWSER_TOOLS_PORT` and `BROWSER_TOOLS_HOST` can override the default server port (3025) and host (127.0.0.1).
- Each package has its own independent `package.json` and `package-lock.json` — there is no workspace-level config. Run `npm install` in each directory separately.
