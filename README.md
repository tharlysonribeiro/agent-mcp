# Agent MCP

MCP configurations and an interactive installer for Claude Code and Codex.

## Install

```bash
bash scripts/install-mcps.sh
```

Choose a client and one or more servers. The installer writes user-level configuration and leaves existing entries unchanged. It requires Bash and the selected client CLI.

- **GitHub** — GitHub's hosted MCP server; authenticate with your GitHub account.
- **Linear** — Linear's hosted MCP server; authenticate with your Linear account.
- **Context7** — current library documentation and examples; authenticate with OAuth.
- **Sentry** — Sentry issues and project context; provide organization and project slugs to scope access, then authenticate with OAuth.
- **Figma** — Figma design context; authenticate with your Figma account. Availability depends on MCP client support.
- **MySQL** — local server started with `uvx`; requires a database and the `MYSQL_*` variables below.
- **Playwright** — Microsoft's headless browser server; requires Node.js and `npx`.

### MySQL

Export these variables in the same terminal before running the installer. `MYSQL_PORT` is optional and defaults to `3306`.

```bash
export MYSQL_HOST=127.0.0.1 MYSQL_PORT=3306 MYSQL_USER=agent_stack MYSQL_DATABASE=your_database
read -rsp 'MySQL password: ' MYSQL_PASSWORD
printf '\n'
export MYSQL_PASSWORD
bash scripts/install-mcps.sh
```

The installer writes the credentials to the selected client's user-level settings. Keep those files private and use a database account with limited permissions.

## Authenticate and check

- **Claude Code:** run `/mcp` to authenticate remote servers and inspect status; `claude mcp list` lists configured servers.
- **Codex:** run `codex mcp login SERVER_NAME` for each OAuth server, then `codex mcp list`.

If Codex reports that its remote MCP client is disabled, add this to `~/.codex/config.toml` and restart Codex:

```toml
[features]
experimental_use_rmcp_client = true
```

## Configure manually

Copy the server entries you need from [`mcp/claude-code/`](mcp/claude-code/) or [`mcp/codex/`](mcp/codex/). Replace `YOUR_SENTRY_ORG` and `YOUR_SENTRY_PROJECT` in the Sentry examples with your slugs. For MySQL, set the `MYSQL_*` environment variables before starting the client.

For a quick setup, the remote server commands are:

```bash
# Claude Code
claude mcp add --transport http --scope user context7 https://mcp.context7.com/mcp/oauth
claude mcp add --transport http --scope user sentry https://mcp.sentry.dev/mcp/YOUR_SENTRY_ORG/YOUR_SENTRY_PROJECT
claude mcp add --transport http --scope user figma https://mcp.figma.com/mcp

# Codex
codex mcp add context7 --url https://mcp.context7.com/mcp/oauth
codex mcp add sentry --url https://mcp.sentry.dev/mcp/YOUR_SENTRY_ORG/YOUR_SENTRY_PROJECT
codex mcp add figma --url https://mcp.figma.com/mcp
```

Use project scope only when intended. Review project configuration before committing it; never put credentials in shared files.

## Remove a server

```bash
claude mcp remove SERVER_NAME
codex mcp remove SERVER_NAME
```

Use `github`, `linear`, `context7`, `sentry`, `figma`, `mysql`, or `playwright` as the server name.

## Development

See [DEVELOPING.md](DEVELOPING.md) for repository organization and validation commands.

## Upstream documentation

- [GitHub MCP Server](https://github.com/github/github-mcp-server) · [Linear MCP](https://linear.app/docs/mcp) · [Context7 MCP](https://context7.com/docs/resources/all-clients)
- [Sentry MCP](https://mcp.sentry.dev/) · [Figma MCP](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)
- [MySQL MCP Server](https://github.com/designcomputer/mysql_mcp_server) · [Playwright MCP](https://github.com/microsoft/playwright/tree/main/packages/mcp) · [CodeGraph](https://github.com/colbymchenry/codegraph)
- Client guides: [Claude Code](https://code.claude.com/docs/en/mcp) · [Codex](https://developers.openai.com/learn/docs-mcp)
