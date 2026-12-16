<img src="logo.png" width="80" alt="AwardClaw" align="right">

# AwardClaw Points Data MCP Server (free, no key)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-williamhsu-awardclaw-points-data-mcp-e3fc5f02/badge.svg)](https://www.tensorblock.co/mcp/servers/github-williamhsu-awardclaw-points-data-mcp-e3fc5f02)

A free, public [Model Context Protocol](https://modelcontextprotocol.io) server with US credit card and points data from [AwardClaw](https://www.awardclaw.com): welcome offer history for credit cards, live transfer bonuses, every bank-to-airline/hotel transfer bonus since 2016, and transfer partner charts.

No sign-up, no API key, no OAuth. Point any MCP client at the URL and ask.

| | |
|---|---|
| **MCP endpoint** | `https://www.awardclaw.com/api/mcp/free` |
| **Transport** | Streamable HTTP (plain JSON responses) |
| **Auth** | None |
| **Rate limit** | 60 requests a minute per IP |
| **Tools** | 5, all read-only |
| **Docs** | https://www.awardclaw.com/mcp |
| **REST twin** | `https://www.awardclaw.com/api/public/v1` ([OpenAPI](https://www.awardclaw.com/api/public/v1/openapi.json)) |
| **Official MCP registry** | `com.awardclaw/points-data` |

## Tools

| Tool | What it returns | Example questions |
|---|---|---|
| `get_card_offer_history` | The current welcome offer for one card, the best offer on record, the typical offer and a dated history (some cards back to 2013), with a verdict on whether today's offer is good. | "Is the Amex Platinum 175k offer good?" "What's the best Sapphire Preferred bonus ever?" |
| `get_card_offers` | Current welcome offers ranked by estimated value, with annual fees, earn rates, best-ever offers, this month's offer news and issuer rules (Chase 5/24 and others). Filters: issuer, category, currency, card type, max annual fee. | "Best credit card bonuses right now?" "Best no-annual-fee Chase card?" |
| `get_current_transfer_bonuses` | Transfer bonuses running today from Chase, Amex, Citi, Capital One, Bilt, Wells Fargo and others to airline and hotel programs, with size, dates and days left. | "Any transfer bonuses right now?" "Is there an Amex to Virgin bonus?" |
| `get_transfer_bonus_history` | Every past transfer bonus since 2016 for a bank and/or partner, with a summary: count, biggest and typical bonus, average length, which months they start in. | "How often does Amex run a bonus to Flying Blue?" "Biggest Citi to Avianca bonus ever?" |
| `get_transfer_partners` | Transfer partners for Chase Ultimate Rewards, Amex Membership Rewards, Citi ThankYou, Capital One, Bilt and Wells Fargo, with ratios, transfer times and alliances. Pass a partner to see every bank that transfers to it. | "Which cards transfer to Aeroplan?" "Chase transfer partners and ratios?" |

Every result includes a `source.url` on awardclaw.com. Coverage today: 126 cards, 894 card offers since 2013, 352 transfer bonuses since 2016, 6 bank programs.

## Setup

### Claude (claude.ai and Claude Desktop)

Settings > Connectors > Add custom connector. Name: `AwardClaw Points Data`, URL: `https://www.awardclaw.com/api/mcp/free`. Leave the OAuth fields empty.

### Claude Code

```bash
claude mcp add --transport http awardclaw-points https://www.awardclaw.com/api/mcp/free
```

### ChatGPT

Settings > Apps & Connectors > Advanced > turn on Developer mode, then Create. MCP server URL: `https://www.awardclaw.com/api/mcp/free`, Authentication: No authentication.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "awardclaw-points": {
      "url": "https://www.awardclaw.com/api/mcp/free"
    }
  }
}
```

### Cline

See [llms-install.md](llms-install.md), or add a remote server with URL `https://www.awardclaw.com/api/mcp/free` and type Streamable HTTP.

### VS Code, Windsurf and other clients

Any client that supports remote Streamable HTTP servers works with the URL above. For clients that only run local (stdio) servers, use the `mcp-remote` bridge:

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

### Raw JSON-RPC

```bash
curl -s https://www.awardclaw.com/api/mcp/free \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_transfer_partners","arguments":{"partner":"Aeroplan"}}}'
```

## REST API (same data, no key)

```bash
# Card offer history
curl 'https://www.awardclaw.com/api/public/v1/card-offer-history?card=Amex%20Platinum'

# Best current card offers from Chase
curl 'https://www.awardclaw.com/api/public/v1/card-offers?issuer=chase&limit=5'

# Transfer bonuses running now
curl 'https://www.awardclaw.com/api/public/v1/transfer-bonuses'

# Amex to Flying Blue bonus history
curl 'https://www.awardclaw.com/api/public/v1/transfer-bonus-history?issuer=amex&partner=Flying%20Blue'

# Chase transfer partners
curl 'https://www.awardclaw.com/api/public/v1/transfer-partners?program=chase'
```

OpenAPI spec: https://www.awardclaw.com/api/public/v1/openapi.json

## Attribution

The data is free to use. Please credit AwardClaw and link to the `source.url` returned with each result (or https://www.awardclaw.com). For live saver business and first class award seat alerts, see [awardclaw.com](https://www.awardclaw.com).

## Related

- Paid AwardClaw MCP server with award seat search, alerts and trip watches (key required): `com.awardclaw/award-travel`, see https://www.awardclaw.com/agents
- Docs: https://www.awardclaw.com/mcp
- Contact: support@awardclaw.com

## License

MIT for the contents of this repository (docs and config). See [LICENSE](LICENSE).
