# MCP server debugger

You can use the official MCP Inspector tool to visually inspect the tools provided by this server, view their parameters and descriptions, and perform test calls directly.

```bash
# npx @modelcontextprotocol/inspector mcp-server-command...
npx @modelcontextprotocol/inspector uvx pgsql-mcp-server --dsn "postgresql://postgres:@localhost:5432/hub"
```