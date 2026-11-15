# VS Code

Status: from the VS Code documentation, not run against this server.

Create `.vscode/mcp.json` in your workspace (or use the "MCP: Add Server" command and choose HTTP):

```json
{
  "servers": {
    "dusk-reborn": {
      "type": "http",
      "url": "https://pkmnreborn.com/mcp"
    }
  }
}
```

Start the server from the code lens above the entry, then use the tools in Agent mode.
