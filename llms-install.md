# Installing the SEO Pop MCP server (for AI agents)

SEO Pop is a **remote** MCP server. There is nothing to clone, build or run locally.

- Endpoint: `https://seopop.io/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with dynamic client registration. The client opens a browser window; the user signs in to SEO Pop with a one-time email code. No API key or environment variable is needed.

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "seo-pop": {
      "type": "streamableHttp",
      "url": "https://seopop.io/mcp"
    }
  }
}
```

Then click **Authenticate** next to the server in Cline's MCP Servers view and finish the sign-in in the browser.

## Other clients

Cursor, VS Code, Windsurf and other clients that read `mcp.json`:

```json
{
  "mcpServers": {
    "seo-pop": { "type": "http", "url": "https://seopop.io/mcp" }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http seo-pop https://seopop.io/mcp
```

## Check that it works

After sign-in, the server lists 45 read-only tools (for example `audit_site`, `keyword_ideas`, `backlinks_summary`, `geo_grid`). Ask: "Audit example.com and tell me what to fix first."
