# Client configuration examples

Endpoint for every client: `https://pkmnreborn.com/mcp` (Streamable HTTP, no authentication).

Each example is marked with how it was checked:

- **Run**: we executed it against the live server and got the expected result.
- **From docs**: written from the client's official documentation. We have not run that client against this server, so
  small differences between client versions are possible. If one does not work, please open an issue.

| Client | File | Status |
|---|---|---|
| curl | [curl.md](curl.md) | Run (2026-11-15) |
| Claude Code | [claude-code.md](claude-code.md) | From docs |
| VS Code | [vscode.md](vscode.md) | From docs |
| Cursor | [cursor.md](cursor.md) | From docs |
| Windsurf | [windsurf.md](windsurf.md) | From docs |
| Claude Desktop (custom connector) | [claude-desktop.md](claude-desktop.md) | From docs |
| MCP Inspector | [mcp-inspector.md](mcp-inspector.md) | From docs |

After connecting, ask something like "Which forms of Lugia are registered in Dusk Reborn?" and approve the tool call if
your client asks.
