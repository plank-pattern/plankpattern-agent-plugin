# Plank & Pattern — Plugin & MCP Install Reference

- **MCP URL:** `https://plankpattern.co/mcp` (Streamable HTTP, OAuth 2.1, no API keys)
- **Plugin repo:** `https://github.com/plank-pattern/plankpattern-agent-plugin`
- **Server key:** `plank-pattern`

## Safety rules

- Never run `curl | sh`, `npx`, or `uvx`; nothing builds or runs locally.
- Ask the user before running CLI commands or editing global config files.
- Install **EITHER** the plugin **OR** standalone MCP — **never both** (avoids duplicate tools).
- Merge `plank-pattern` into existing JSON configs; never overwrite unrelated entries.

## Setup by client

### Claude Code
Primary (plugin marketplace — MCP + skill):
```sh
claude plugin marketplace add plank-pattern/plankpattern-agent-plugin
claude plugin install plank-pattern@plank-pattern
```
Fallback only if plugin CLI is unavailable (never both):
```sh
claude mcp add --transport http plank-pattern https://plankpattern.co/mcp
```

### Antigravity
Primary (native plugin — `mcp_config.json` + skill):
```sh
agy plugin install https://github.com/plank-pattern/plankpattern-agent-plugin
```
Or `/plugin` / **Customizations -> Marketplace**. Fallback (merge `~/.gemini/config/mcp_config.json`):
```json
{"mcpServers":{"plank-pattern":{"url":"https://plankpattern.co/mcp"}}}
```

### Codex CLI
```sh
codex mcp add plank-pattern --url https://plankpattern.co/mcp
```
Then tell the user to run `codex mcp login plank-pattern`.

### Cursor
Merge into `~/.cursor/mcp.json` (or `.cursor/mcp.json`):
```json
{"mcpServers":{"plank-pattern":{"url":"https://plankpattern.co/mcp"}}}
```
Or local plugin: `git clone https://github.com/plank-pattern/plankpattern-agent-plugin ~/.cursor/plugins/local/plank-pattern`.

### VS Code Copilot
```sh
code --add-mcp '{"name":"plank-pattern","type":"http","url":"https://plankpattern.co/mcp"}'
```
Or merge `.vscode/mcp.json`: `{"servers":{"plank-pattern":{"type":"http","url":"https://plankpattern.co/mcp"}}}`.

### OpenCode
Merge `opencode.json`: `{"mcp":{"plank-pattern":{"type":"remote","url":"https://plankpattern.co/mcp"}}}`.
Then tell the user to run `opencode mcp auth plank-pattern`.

### Claude (web, Desktop, Cowork)
Do not run shell commands. Print these 3 steps:
1. Open **Customize -> Plugins** and add `https://github.com/plank-pattern/plankpattern-agent-plugin` (or **Customize -> Connectors -> + -> Add custom connector**, Name `Plank & Pattern`, URL `https://plankpattern.co/mcp`).
2. Click **Connect** and finish OAuth sign-in.
3. Start a new chat (syncs across web, Desktop, mobile, Cowork).

### ChatGPT (chatgpt.com)
Do not run shell commands. Print these 3 steps:
1. Enable **Developer Mode** under **Settings -> Security & Login / Advanced Settings** if required.
2. Open **Apps / Connectors -> + -> Add custom MCP server** (Name `Plank & Pattern`, URL `https://plankpattern.co/mcp`, Auth **OAuth**).
3. Acknowledge the prompt and finish OAuth sign-in.

## Reload, sign in, and verify

1. **Reload/restart** the session so the MCP server loads.
2. **Sign in** via browser OAuth 2.1 when prompted (`/mcp` -> Authenticate, `codex mcp login plank-pattern`, `opencode mcp auth plank-pattern`, or Connect).
3. **Verify** with read-only `catalogue_search` (`query: "desk"`) or `language_get`. On `401 Unauthorized`, finish browser OAuth and retry; on success, setup is ready.
