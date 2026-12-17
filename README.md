# Aurora plugin for Codex and Claude Code

- **Find establishments.** “Find community centers near me with step-free access.” When the host has web or places search, the assistant returns a shortlist with sources and waits for your choice. Aurora’s MCP server has no standalone listings search.
- **Make concierge calls.** “Call the second center about Saturday access” contacts the selected center. You can also ask for a personal call, such as “Call my neighbor to coordinate the pickup.”
- **Find earlier results.** “Which centers from yesterday’s calls confirmed Saturday access?” reads existing Aurora results without starting new outreach.
- **Search rentals.** “Find a 2 bedroom near Dolores Park under $4,000 that allows dogs.” Aurora searches its index of live rental listings in Chicago, Philadelphia, New York City and San Francisco. It checks each wish against the listing text and photos, drops homes that fail one, and returns each home with its listing link. The search places no calls.

## Requirements

For live tools, use a production project API key from the [Aurora Developer Portal](https://sdk.aurorax.co). The plugin connects to the hosted [MCP endpoint](https://sdk.aurorax.co/mcp).

## Codex CLI

Install from GitHub in your terminal:

```sh
codex plugin marketplace add aurorax-inc/aurora-plugin
codex plugin add aurora@aurora-plugins
codex mcp add aurora --url https://sdk.aurorax.co/mcp --bearer-token-env-var AURORA_API_KEY
```

Set `AURORA_API_KEY` through your secret manager in the environment that starts Codex. Start a new Codex session. To check the connection using your own data, ask it to summarize a known request ID from your project.

To uninstall, run both commands. Codex stores the MCP connection separately from the plugin.

```sh
codex plugin remove aurora@aurora-plugins
codex mcp remove aurora
```

## Claude Code

In Claude Code, install from GitHub:

```text
/plugin marketplace add aurorax-inc/aurora-plugin
/plugin install aurora@aurora-plugins
/plugin configure aurora@aurora-plugins
```

Enter the project key in the sensitive configuration field. Start a new session and use `/mcp` to inspect the Aurora connection. If you already have a claude.ai connector for the same URL, launch with `ENABLE_CLAUDEAI_MCP_SERVERS=false` to test the plugin in isolation.

## Package layout

Both marketplace catalogs reference [plugins/aurora](./plugins/aurora). Its [request-management skill](./plugins/aurora/skills/manage-requests/SKILL.md) and [rental search skill](./plugins/aurora/skills/search-rentals/SKILL.md) are shared by both clients. The [portable MCP configuration](./plugins/aurora/mcp.json) and [Claude Code manifest](./plugins/aurora/.claude-plugin/plugin.json) describe the production connection.
