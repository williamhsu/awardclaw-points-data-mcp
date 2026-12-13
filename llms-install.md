# Installing the AwardClaw Points Data MCP server

This is a hosted remote MCP server. There is nothing to clone, build or run, and no API key.

- URL: `https://www.awardclaw.com/api/mcp/free`
- Transport: Streamable HTTP
- Auth: none

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "awardclaw-points": {
      "type": "streamableHttp",
      "url": "https://www.awardclaw.com/api/mcp/free",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

If the client only supports local (stdio) servers, use the `mcp-remote` bridge instead:

```json
{
  "mcpServers": {
    "awardclaw-points": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.awardclaw.com/api/mcp/free"]
    }
  }
}
```

## Check it works

Call `get_transfer_partners` with `{"partner": "Aeroplan"}`. It should list the banks that transfer to Air Canada Aeroplan with their ratios.
