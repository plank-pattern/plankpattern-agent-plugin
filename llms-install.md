# Installing Plank & Pattern MCP (for AI coding agents)

Follow these steps to connect a user's MCP-capable client to the Plank & Pattern remote MCP server. Nothing needs to be cloned, built, or run locally.

## Connection details

- **Server name:** `plank-pattern` (registry ID: `co.plankpattern/plank-pattern`)
- **Transport:** Streamable HTTP (`streamable-http` / `http`)
- **Endpoint URL:** `https://plankpattern.co/mcp`
- **Authentication:** OAuth 2.1 (PKCE S256; supports CIMD and Dynamic Client Registration). Unauthenticated requests return `401` with `WWW-Authenticate: Bearer ... resource_metadata=...` so the client discovers the authorization server automatically.
- **Scopes:** `pnp:read` (catalogue search, language reference, compile, read/export own projects) and `pnp:author` (create/edit own projects, diary notes, proposals, confirm-gated publishing).
- **Documentation:** `https://plankpattern.co/agents/docs?format=md`

## Client configuration

1. **Claude (claude.ai, Claude Desktop, Cowork):**
   - **Plugin marketplace:** Open **Customize → Plugins**, add `https://github.com/plank-pattern/plankpattern-agent-plugin`, install **Plank & Pattern**, and complete OAuth sign-in.
   - **Direct remote MCP connector:** Open **Customize → Connectors → + → Add custom connector**, set **Name** to `Plank & Pattern` and **Remote MCP Server URL** to `https://plankpattern.co/mcp`, then click **Connect** to complete OAuth sign-in (syncs across web, Claude Desktop, mobile, and Cowork).
2. **Claude Code:**
   ```sh
   claude mcp add --transport http plank-pattern https://plankpattern.co/mcp
   ```
   Ask the user to run `/mcp` and choose **Authenticate**.
3. **ChatGPT (chatgpt.com):**
   Open **Apps / Connectors** (enable **Developer Mode** under **Settings → Security & Login / Advanced Settings** if required by the workspace) → **`+` → Add custom MCP server**, set **Name** to `Plank & Pattern`, **Server URL** to `https://plankpattern.co/mcp`, and **Auth** to **OAuth**, then acknowledge the prompt and complete OAuth sign-in.
4. **Codex CLI (`~/.codex/config.toml`):**
   ```toml
   [mcp_servers.plank-pattern]
   url = "https://plankpattern.co/mcp"
   ```
   Ask the user to run `codex mcp login plank-pattern`.
5. **Antigravity:**
   Install the plugin (bundles `mcp_config.json` and `skills/plank-pattern-design/SKILL.md`):
   ```sh
   agy plugin install https://github.com/plank-pattern/plankpattern-agent-plugin
   ```
   Or run `/plugin` inside a session / open **Customizations → Marketplace** in the Antigravity App.
   Global MCP fallback (`~/.gemini/config/mcp_config.json`):
   ```json
   {
     "mcpServers": {
       "plank-pattern": {
         "url": "https://plankpattern.co/mcp"
       }
     }
   }
   ```
   Inspect active tools under **Additional Options (...) → MCP Servers**.
6. **VS Code + Copilot (`.vscode/mcp.json`):**
   ```json
   {
     "servers": {
       "plank-pattern": {
         "type": "http",
         "url": "https://plankpattern.co/mcp"
       }
     }
   }
   ```
7. **Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`):**
   ```json
   {
     "mcpServers": {
       "plank-pattern": {
         "url": "https://plankpattern.co/mcp"
       }
     }
   }
   ```

## Verify the connection

Once the user completes OAuth sign-in in their browser:

1. Call `server_about` to confirm authentication and active scopes.
2. Call `catalogue_search` (for example, query `"desk"` or `"bookshelf"`) to confirm read access.
3. Read `pnp://agent-reference/quickstart` via MCP resources (or call `language_get` if the host does not expose MCP resources) before authoring any original `.kdl` design.
4. Load [`skills/plank-pattern-design/SKILL.md`](skills/plank-pattern-design/SKILL.md) if your client does not automatically import skills from the MCP server.
