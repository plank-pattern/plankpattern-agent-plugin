# Plank & Pattern — Agent Plugin & Skill

Official agent plugin manifests and authoring skill for **[Plank & Pattern](https://plankpattern.co)**'s remote MCP server (`https://plankpattern.co/mcp`).

This repository contains **only** plugin manifests, configuration snippets, and the `plank-pattern-design` skill — nothing to build locally. All design compilation, catalogue search, project storage, and cut-sheet / fabrication-pack export run on the Plank & Pattern remote MCP server over Streamable HTTP with OAuth 2.1.

## What your agent can do

- **Read (`pnp:read`)**: search the house furniture catalogue, inspect design parameters and joinery, read the `.kdl` design-language reference (`pnp://language/*`, `pnp://agent-reference/quickstart`), compile and check `.kdl` designs, and read or export your own projects.
- **Author (`pnp:author`)**: create and update your own projects from catalogue designs or original `.kdl` files, record diary notes, propose catalogue submissions, and publish a project (always after you confirm).

See [plankpattern.co/agents](https://plankpattern.co/agents) and [plankpattern.co/agents/docs](https://plankpattern.co/agents/docs) for the live tool list, scopes, and sign-in details.

> **Honesty note:** A clean compile checks syntax, geometry, clashes, and joint contact. It does **not** verify structural load capacity, deflection/sag, tipping stability, wood movement, or tooling clearances. Review every design before building.

## Connect your client

**Server URL:** `https://plankpattern.co/mcp` (Streamable HTTP, OAuth 2.1 — sign in with your Plank & Pattern account when prompted; no API keys or static tokens).

### Claude (claude.ai, Claude Desktop, Cowork)

**Add the plugin marketplace (plugin + `plank-pattern-design` skill):**

1. Open **Customize → Plugins** in Claude (web, Claude Desktop, or Cowork).
2. Add this marketplace repository URL: `https://github.com/plank-pattern/plankpattern-agent-plugin`.
3. Install **Plank & Pattern** and complete OAuth sign-in when prompted.

**Or add the remote MCP connector directly:**

1. Open **Customize → Connectors → + → Add custom connector**.
2. Set **Name** to `Plank & Pattern` and **Remote MCP Server URL** to `https://plankpattern.co/mcp`.
3. Choose **Connect** and sign in with your Plank & Pattern account over OAuth 2.1. Once connected, it syncs across claude.ai web, Claude Desktop, mobile, and Cowork.

### Claude Code

```sh
claude mcp add --transport http plank-pattern https://plankpattern.co/mcp
```

Then run `/mcp` inside Claude Code and choose **Authenticate** to sign in and approve the connection. Claude Code receives the `plank-pattern-design` skill directly from the server over MCP.

You can also install this repository via Claude Code's plugin marketplace using `.claude-plugin/marketplace.json`.

### ChatGPT (chatgpt.com)

1. Open **Apps / Connectors** in ChatGPT (if required by your workspace, enable **Developer Mode** under **Settings → Security & Login / Advanced Settings** first).
2. Select **`+` → Add custom MCP server**.
3. Set **Name** to `Plank & Pattern`, **Server URL** to `https://plankpattern.co/mcp`, and **Auth** to **OAuth**.
4. Acknowledge the prompt and complete OAuth sign-in with your Plank & Pattern account.

### Codex CLI

Add [`configs/codex.toml`](configs/codex.toml) to `~/.codex/config.toml`:

```toml
[mcp_servers.plank-pattern]
url = "https://plankpattern.co/mcp"
```

Then run `codex mcp login plank-pattern`.

### Antigravity

Install the plugin directly (includes both the `plank-pattern` MCP server via `mcp_config.json` and the `plank-pattern-design` skill):

```sh
agy plugin install https://github.com/plank-pattern/plankpattern-agent-plugin
```

Or install interactively with `/plugin` inside an Antigravity session, or via **Customizations → Marketplace** in the Antigravity App.

For a global MCP-only fallback, add [`configs/antigravity.mcp_config.json`](configs/antigravity.mcp_config.json) to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "plank-pattern": {
      "url": "https://plankpattern.co/mcp"
    }
  }
}
```

Inspect active tools under **Additional Options (...) → MCP Servers** and sign in via OAuth 2.1 when prompted.

### VS Code + GitHub Copilot

Add [`configs/vscode.mcp.json`](configs/vscode.mcp.json) to `.vscode/mcp.json`:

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

Or run:

```sh
code --add-mcp '{"name":"plank-pattern","type":"http","url":"https://plankpattern.co/mcp"}'
```

### Cursor

Add [`configs/cursor.mcp.json`](configs/cursor.mcp.json) to `~/.cursor/mcp.json` (or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "plank-pattern": {
      "url": "https://plankpattern.co/mcp"
    }
  }
}
```

### Generic Streamable HTTP MCP client

```json
{
  "mcpServers": {
    "plank-pattern": {
      "type": "http",
      "url": "https://plankpattern.co/mcp"
    }
  }
}
```

## Bundled skill (`plank-pattern-design`)

[`skills/plank-pattern-design/SKILL.md`](skills/plank-pattern-design/SKILL.md) guides agents through searching the catalogue first, authoring `.kdl` designs in a compile-and-fix loop, and communicating geometric-vs-structural honesty.

> **Requirement:** The bundled skill only works when your client is connected to `https://plankpattern.co/mcp` and signed in via OAuth 2.1.

## Repository layout

| Path | Purpose |
| --- | --- |
| `plugin.json`, `mcp.json` | Agent Plugins 1.0 manifest and MCP server config (VS Code, Copilot CLI, Cursor, OpenAI) |
| `mcp_config.json` | Antigravity native plugin MCP server config (discovered alongside `plugin.json` and `skills/`) |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude & Claude Code plugin and self-hosted marketplace manifests |
| `.codex-plugin/plugin.json` | Codex plugin manifest |
| `.cursor-plugin/plugin.json` | Cursor Marketplace plugin manifest |
| `server.json` | Official MCP Registry manifest (`co.plankpattern/plank-pattern`) |
| `skills/plank-pattern-design/SKILL.md` | Bundled `plank-pattern-design` skill (plus `agents/openai.yaml`) |
| `configs/` | Ready-to-copy client configuration snippets (Antigravity, Codex CLI, Cursor, VS Code) |
| `llms-install.md` | Step-by-step setup guide for coding agents |

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
