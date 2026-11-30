# Crossly power for Kiro

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Docs](https://img.shields.io/badge/docs-crossly.net-0a7cff.svg)](https://crossly.net/docs/mcp-agent)

Run a reselling business from [Kiro](https://kiro.dev). This power connects Kiro to [Crossly](https://crossly.net), the crosslisting platform for resellers, through Crossly's official MCP server [`@crossly/mcp`](https://www.npmjs.com/package/@crossly/mcp).

Ask Kiro things like:

- "List these 5 items on eBay, Poshmark and Mercari."
- "Which of my listings have been up for 60+ days without a sale? Drop them 10%."
- "What sold this week, and what was my profit after fees?"
- "Add tracking 1Z999AA10123456784 to my latest Poshmark order."

## What's inside

| File | Purpose |
|---|---|
| `plugin.json` | Power manifest (name, description, activation keywords) |
| `mcp.json` | Runs `npx -y @crossly/mcp` with your token from `CROSSLY_PAT` |
| `skills/crossly-setup` | Token, scopes, approving the env var, toolsets, troubleshooting |
| `skills/crossly-crosspost` | Create, crosspost, poll, edit and delist listings |
| `skills/crossly-orders-sales` | Orders, tracking, sales and profit |

## Install

1. In Kiro open **Powers → Add Custom Power → Import power from GitHub** and paste `https://github.com/crossly-dev/crossly-kiro`.
2. Create a personal access token at crossly.net → **Settings → API & developers → Personal Access Tokens** (least-privilege scopes: see `skills/crossly-setup`).
3. Export it where Kiro can read it, then restart Kiro and approve `CROSSLY_PAT` when Kiro asks:
   ```bash
   export CROSSLY_PAT=crossly_pat_live_...
   ```
4. Ask Kiro: "Who am I on Crossly?" It should call `get_me` and answer with your account.

Requirements: Node.js 20+ (for `npx`) and a Crossly account.

## Privacy and security

- The MCP server runs on your machine and talks only to the Crossly API (`https://crossly.net/api`), using your token. Nothing is sent to third parties.
- Your token stays in your environment; the power never stores it. Revoke it any time in Crossly's settings.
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
