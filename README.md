# Wayne for your own agent

Use your Wayne workspace from Claude, ChatGPT, Claude Code, Codex, Cursor or any agent that speaks the Model Context Protocol. Your agent reads your lists, leads, sequences and results, builds campaigns, and hands the searching and qualifying to Wayne's own agent. Connect once and it works across your whole workspace.

The connector's address is `https://mcp.waynesi.com/mcp`.

## Claude

Open Plugins, select Add, then Add custom connector. Name it Wayne, paste the address and sign in to Wayne. You choose the workspace and whether Claude may change things. This works on every Claude plan; the free plan allows one custom connector.

## ChatGPT

On Business and Enterprise, an admin opens Plugins, selects the plus button, then Add custom MCP server, and pastes the address. ChatGPT Pro can add it for reading only. Other plans connect apps from ChatGPT's plugin directory, where Wayne is not listed yet.

## Every coding agent at once

```bash
npx add-mcp https://mcp.waynesi.com/mcp
```

It finds the coding agents installed on your machine (Claude Code, Codex, Cursor, VS Code and others) and adds Wayne to each. Sign in when your agent asks.

## Claude Code

As a plugin, which also installs the two skills:

```bash
claude plugin marketplace add wayne-si/wayne-plugin
claude plugin install wayne@wayne
```

Then run `/mcp` in Claude Code and sign in to Wayne.

Or the connector alone, with a key from Wayne (AI connections, Connect an AI):

```bash
claude mcp add --transport http wayne https://mcp.waynesi.com/mcp --header "Authorization: Bearer $WAYNE_API_KEY"
```

## Codex

```bash
codex mcp add wayne --url https://mcp.waynesi.com/mcp
codex mcp login wayne
```

Or with a key, in `~/.codex/config.toml`:

```toml
[mcp_servers.wayne]
url = "https://mcp.waynesi.com/mcp"
bearer_token_env_var = "WAYNE_API_KEY"
```

## Cursor and other agents

Add a remote server with the address above. Sign in when asked, or send a key as the header `Authorization: Bearer <key>`.

```json
{
  "mcpServers": {
    "wayne": {
      "url": "https://mcp.waynesi.com/mcp",
      "headers": { "Authorization": "Bearer ${WAYNE_API_KEY}" }
    }
  }
}
```

## What is in this folder

- `plugins/wayne/.claude-plugin/plugin.json` and `.mcp.json`: the plugin as Claude Code reads it.
- `plugins/wayne/plugin.json` and `mcp.json`: the same plugin in the Agent Plugins format, for the directory ChatGPT and Codex share.
- `plugins/wayne/skills/`: two skills in the open Agent Skills format, "run-a-campaign" and "work-the-pipeline".
- `.claude-plugin/marketplace.json`: lets Claude Code install the plugin from this repository.
