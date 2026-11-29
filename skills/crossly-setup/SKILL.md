---
name: crossly-setup
description: Connect Kiro to a Crossly seller account through this power's MCP server (@crossly/mcp): create a personal access token with the right scopes, approve the CROSSLY_PAT environment variable, choose toolsets, and check the connection with get_me. Use when the Crossly tools are missing or failing, or before the first Crossly task.
---

# Set up the Crossly power

The power runs Crossly's official MCP server, `npx -y @crossly/mcp`, which exposes the Crossly seller API as tools. Every call is made as the owner of the token, and the API enforces the token's scopes.

## 1. Create a token

1. Sign in at https://crossly.net and open **Settings → API & developers → Personal Access Tokens**.
2. Create a token. Give it only the scopes the task needs:
   - Read-only assistant: `inventory:read`, `listings:read`, `orders:read`, `sales:read`, `analytics:read`.
   - Crossposting and edits: add `inventory:write` and `listings:write`.
   - Shipping: add `orders:write` (tracking numbers).
3. Copy it. It starts with `crossly_pat_live_` (or `crossly_pat_test_` for the sandbox).

## 2. Give it to Kiro

The power's `mcp.json` reads the token from the `CROSSLY_PAT` environment variable:

```bash
export CROSSLY_PAT=crossly_pat_live_...
```

Set it in the shell profile Kiro starts from, then restart Kiro. Kiro only expands environment variables you approve: when it warns about `CROSSLY_PAT`, approve it (Settings → **Mcp Approved Env Vars**).

## 3. Toolsets

`CROSSLY_TOOLSETS=core` loads the everyday tools: listings, inventory, orders, marketplaces, messages and analytics. To change it, edit `CROSSLY_TOOLSETS` in the power's `mcp.json` (comma-separated toolset names, or `all` for every seller endpoint). Fewer tools keep the agent fast and accurate.

## 4. Check the connection

Call `get_me`. It returns the account the token belongs to. Then `list_listings` with a small `limit` confirms read access.

| Symptom | Cause | Fix |
|---|---|---|
| Crossly tools missing, or the server says the token is missing | Variable unset or not approved | Export it, approve it in Kiro, restart |
| 401 on every tool | Token revoked, mistyped or expired | Create a new token |
| 403 on one tool | Token lacks that scope | Add the scope (create a new token) |
| 429 | Rate limit | Wait for `Retry-After`, then retry |

## Working rules for the agent

- Read before you write: look the listing or order up first, and confirm destructive actions (delist, delete, bulk price changes) with the user.
- Crossposting is asynchronous: after creating a listing, poll it until each marketplace is live or failed (see the **crossly-crosspost** skill).
- Never print the token.

Docs: https://crossly.net/docs/mcp-agent · Support: support@crossly.net
