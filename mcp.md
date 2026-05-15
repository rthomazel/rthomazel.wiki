# MCP server debugger

You can use the official MCP Inspector tool to visually inspect the tools provided by this server, view their parameters and descriptions, and perform test calls directly.

```bash
# npx @modelcontextprotocol/inspector mcp-server-command...
npx @modelcontextprotocol/inspector uvx pgsql-mcp-server --dsn "postgresql://postgres:@localhost:5432/hub"
```

# good mcp

By that standard, a good MCP has to meet one of these criteria:

**1. Access to a system the model can't reach otherwise**
- A database (your postgres-mcp) — model can't just query postgres, it needs a socket
- A private API behind auth — model can't hold credentials
- The filesystem/shell (jail) — model can't exec commands natively

**2. Stateful side effects that outlive the conversation**
- Jail again — git commits, file changes persist
- Postgres — data changes persist

**3. Real-time data the model doesn't have**
- Web search, live prices, sensor data — things that change

The pattern that fails is MCPs that try to **improve how the model thinks** rather than **expand what it can touch**. Those are just dressed-up system prompts. The ones that work give the model a hand in the real world.