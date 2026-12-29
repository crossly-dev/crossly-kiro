---
name: crossly-setup
description: Connect an AI agent to a Crossly store and check that its marketplace accounts are ready to sell. Add the hosted Crossly MCP server (https://crossly.net/mcp, OAuth sign-in to Crossly) or the local npx @crossly/mcp server with a personal access token, confirm the connection, then report which marketplace accounts (eBay, Poshmark, Mercari, Depop, Etsy and more) are working, will need attention soon, need reconnecting or are not connected, and tell the seller what to do in the Crossly app for the rest. Use when a seller is setting up Crossly in an agent for the first time, when Crossly tools are missing or return 401, or when asked which marketplaces are connected.
---

# Set up Crossly and check the marketplaces

Crossly (https://crossly.net) lists one inventory on many marketplaces. This skill gets the Crossly tools working in
the agent, then checks the state of the seller's marketplace accounts. Adding a new marketplace account, or
reconnecting one, is done by the seller in the Crossly app; this skill tells them which ones need it.

## 1. Add the Crossly MCP server

If the Crossly tools (for example `get_analytics_today`) are already available, skip to step 2. In Kiro this power
already adds the hosted server: the first Crossly tool call opens the Crossly sign-in page, and there is nothing to
add by hand.

**Hosted (recommended).** Add a remote MCP server named `crossly` with the URL `https://crossly.net/mcp`
(Streamable HTTP). The client opens a Crossly sign-in page (OAuth); nothing to paste.

```json
{ "mcpServers": { "crossly": { "url": "https://crossly.net/mcp" } } }
```

**Local (stdio).** For clients without remote MCP support, run the npm package with a personal access token. It
needs Node.js 20 or newer (`node --version`) and `npx` on the PATH:

```json
{
  "mcpServers": {
    "crossly": { "command": "npx", "args": ["-y", "@crossly/mcp"], "env": { "CROSSLY_PAT": "<token>" } }
  }
}
```

Mint the token at https://crossly.net/settings/api/tokens/new with only the scopes the agent needs. Never write a
real token into a file that gets committed. Clients that send custom headers can also use the hosted URL with
`Authorization: Bearer <token>`.

The two snippets are generic examples. The file and the key differ by client (`mcpServers` in Kiro, Claude Code and
Cursor, an `mcp` block in Kilo Code and OpenCode, and so on), so use the client's own MCP settings screen, marketplace
install or add-server command when it has one, and adapt the snippet to its format otherwise. After adding the
server, have the seller reload or restart the client (or its MCP servers) and check that the Crossly tools are
listed before going on.

No account yet? Sign up free at https://crossly.net/register. Full guide: https://crossly.net/docs/mcp-agent

## 2. Confirm the connection

Call `get_analytics_today`. It takes no input, changes nothing and returns the seller's checklist counts, so a result
means the agent is signed in to Crossly. A 401 means the Crossly sign-in expired or the token was revoked. The fix
depends on how the agent signs in to Crossly:

- Hosted with OAuth: reconnect the server in the client so it signs in to Crossly again.
- A personal access token (the hosted URL with an `Authorization` header, or the local server's `CROSSLY_PAT`): mint a
  new token, replace the old one in the client's configuration, and reload the server.

A 403 that names a scope means the token or the approved permissions lack that scope.

## 3. Check the marketplaces

1. `get_connections_health` lists every marketplace account with when Crossly last saw it work and a forecast of
   when it will next need the seller's attention (`forecast.daysLeft`, `forecast.expiringSoon`). Start with this one.
2. `list_platform_accounts` lists the seller's marketplace accounts (there can be more than one per marketplace),
   each with platform, label, username, status and last sync.
3. `list_connections` lists the seller's store connections for eBay, Etsy, Shopify, Amazon and Walmart, each with
   whether it is active, its shop URL and when it was last seen.
4. `list_marketplaces` lists every marketplace Crossly supports and whether the seller can add it now or it is
   coming soon. Use it when the seller asks about a marketplace that is not in the lists above.

If the stored statuses look old, offer `refresh_account_status`: it checks now whether each connected account is
still working and marks each one active or as needing attention. It updates the stored status, so ask first.

Summarize as a short table: marketplace, account, state (working, needs attention soon, needs reconnecting, not
connected).

## 4. What the seller does in the Crossly app

These tools report the state of marketplace accounts; they do not add or reconnect one.

- **Not connected:** the seller adds the marketplace account in the Crossly app at https://crossly.net (Settings,
  then Connections).
- **Needs reconnecting, or needs attention soon:** the seller reconnects that account in the same place.

When the seller says it is done, run `refresh_account_status` and then `get_connections_health` again, and confirm
each marketplace now shows as working.

## Rules

- Crossly tools act on the seller's real store and live marketplace listings. Read before you write.
- Never ask the seller for a marketplace password in the chat. Marketplace accounts are added and reconnected in the
  Crossly app only.
- Next steps: **crossly-crosspost-listing** to list items, **crossly-daily-sales-report** for a daily summary.
