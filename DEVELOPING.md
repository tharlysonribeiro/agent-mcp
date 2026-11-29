# Development guidelines

## Project organization

- `mcp/claude-code/` and `mcp/codex/` contain client-specific configuration examples.
- `scripts/install-mcps.sh` installs selected servers into user-level client configuration.
- Keep the README aligned with server requirements, authentication and credential handling.

When changing an MCP server, update both client examples when applicable and keep the installer behavior consistent with them. Never add real credentials, private database details or machine-specific paths to the examples.

## Validate changes

Run the shell syntax check from the repository root:

```sh
bash -n scripts/install-mcps.sh
```

Test installer behavior with temporary client configuration, stub client commands and fake credentials. Do not run development checks against your active user-level MCP configuration. The installer can write credentials and launch external servers.

## Commit messages

Use Conventional Commit prefixes such as `feat`, `fix`, `docs`, `test` and `chore`. Commits do not publish or release this repository.
