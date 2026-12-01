# Crossly power for Kiro

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Docs](https://img.shields.io/badge/docs-crossly.net-0a7cff.svg)](https://crossly.net/docs/mcp-agent)

Run a reselling business from [Kiro](https://kiro.dev). This power connects Kiro to [Crossly](https://crossly.net), the crosslisting platform for resellers, through Crossly's hosted MCP server at `https://crossly.net/mcp`. Sign-in is OAuth: no API key to copy.

Ask Kiro things like:

- "Crosspost my newest 5 items to Poshmark and Mercari."
- "Give me today's sales report."
- "Go through my open offers; never go below 80%."
- "Something sold on eBay but is still up on Depop. Fix it."

## What's inside

| File | Purpose |
|---|---|
| `plugin.json` | Power manifest (Agent Plugins 1.0.0): name, description, activation keywords |
| `mcp.json` | Crossly's hosted MCP server (`streamable-http`, `https://crossly.net/mcp`, OAuth with dynamic client registration) |
| `dev.kiro/INSTRUCTIONS.md` | Power overview Kiro reads on activation |
| `dev.kiro/steering/crossly.md` | Ground rules: read before writing, confirm before anything that changes listings, prices or money |
| `skills/crossly-setup` | Confirm the connection, check marketplace health, connect missing marketplaces |
| `skills/crossly-crosspost-listing` | Preflight, fill required fields, confirm, crosspost one or many items, report results |
| `skills/crossly-daily-sales-report` | Today's checklist, sales and profit, split by marketplace, what needs a decision (read-only) |
| `skills/crossly-handle-offers` | Offers checked against each listing's floor; responds only with your approval |
| `skills/crossly-stock-fix` | Failed delists after a sale, marketplace drift, recounts, channel caps, source-store resync |

The skills are copied from [crossly-dev/crossly-skills](https://github.com/crossly-dev/crossly-skills); CI keeps them identical and validates the manifests against the Agent Plugins schemas.

## Install

1. In Kiro open **Powers → Add Custom Power → Import power from GitHub** and paste `https://github.com/crossly-dev/crossly-kiro`.
2. Ask Kiro: "Who am I on Crossly?" Kiro opens the Crossly sign-in in your browser. Approve, and Kiro calls `get_me` and answers with your account.

You need a Crossly account ([free sign-up](https://crossly.net/register)).

### Local server instead (token)

To run the server on your machine with a personal access token, replace `mcp.json` with:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "crossly": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@crossly/mcp"],
      "env": { "CROSSLY_PAT": "${CROSSLY_PAT}" }
    }
  }
}
```

Create the token at crossly.net → Settings → API & developers → Personal Access Tokens, export it as `CROSSLY_PAT`, restart Kiro and approve the variable. Requires Node.js 20+.

## Privacy and security

- The power talks only to Crossly (`https://crossly.net`). The OAuth sign-in grants only the scopes you approve; revoke it any time in Crossly under Settings → API & developers → Connected apps.
- The power stores no credentials. Kiro keeps the OAuth tokens.
- Crossly's privacy policy: https://crossly.net/legal/privacy · Terms: https://crossly.net/legal/terms

## Support

- Email: support@crossly.net
- Docs: https://crossly.net/docs/mcp-agent
- Issues: https://github.com/crossly-dev/crossly-kiro/issues

## Links

- [Create a free Crossly account](https://crossly.net/register)
- [All Crossly developer tools](https://github.com/crossly-dev)

## License

[MIT](LICENSE)
