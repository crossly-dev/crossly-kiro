<p align="center">
  <a href="https://crossly.net"><img src="https://crossly.net/logo.png" alt="Crossly" height="64"></a>
</p>

<h1 align="center">Crossly power for Kiro</h1>

<p align="center">Run your Crossly store from Kiro: crosspost inventory items, get a daily sales report, answer offers and fix stock through the hosted Crossly MCP server.</p>

<p align="center">
  <a href="https://github.com/crossly-dev/crossly-kiro/blob/main/LICENSE"><img src="https://img.shields.io/github/license/crossly-dev/crossly-kiro" alt="License" height="20"></a>
</p>

<p align="center">
  <a href="https://crossly.net/docs">Docs</a> ·
  <a href="https://crossly.net/docs/mcp-agent">Guide</a> ·
  <a href="https://crossly.net/register">Free account</a> ·
  <a href="https://github.com/crossly-dev">All Crossly repos</a>
</p>

Run your [Crossly](https://crossly.net) store from [Kiro](https://kiro.dev): crosspost inventory items to eBay,
Poshmark, Mercari, Depop, Etsy, Shopify and more, get a daily sales report, answer buyer offers and fix stock
problems. The power connects Kiro to Crossly's hosted MCP server at `https://crossly.net/mcp` and adds skills and
steering for everyday reselling tasks.

This power is made and maintained by Crossly. Marketplace names are used only to say where Crossly can list; they
are trademarks of their owners.

Ask Kiro things like:

- "List my newest inventory item on Poshmark and Mercari."
- "Give me today's sales report."
- "Go through my open offers; never go below 80%."
- "Something sold on eBay but is still up on Depop. Fix it."

## Quick start

1. In Kiro open **Powers → Add Custom Power → Import power from GitHub** and paste `https://github.com/crossly-dev/crossly-kiro`.
2. Ask Kiro: "What needs doing in my Crossly store today?" The first time Kiro uses a Crossly tool it opens a Crossly
   sign-in page (OAuth). Sign in to Crossly and approve the permissions it lists; there is no API key to copy. Kiro
   then calls `get_analytics_today` and answers with your checklist.

You need a Crossly account (free at https://crossly.net/register). The tools act on the store you sign in to, and only
within the permissions you approved on the sign-in page. Revoke access any time in Crossly under Settings → API &
developers → Connected apps.

Marketplace accounts are added and reconnected in the Crossly app at https://crossly.net, not through this power.
The power can tell you which of your accounts are working and which need your attention.

## What's inside

| File | Purpose |
|---|---|
| `plugin.json` | Power manifest (Agent Plugins 1.0.0): name, description, activation keywords. |
| `mcp.json` | Crossly's hosted MCP server at `https://crossly.net/mcp` (Streamable HTTP, OAuth 2.1 with PKCE and dynamic client registration), with its default tool list. |
| `dev.kiro/INSTRUCTIONS.md` | Power overview Kiro reads on activation. |
| `dev.kiro/steering/crossly.md` | Ground rules: read before writing, confirm before anything that changes listings, prices, stock or money. |
| `skills/crossly-setup` | Confirms the connection to Crossly, reports which marketplace accounts are working, need attention soon, need reconnecting or are not connected, and says what to do in the Crossly app for the rest. |
| `skills/crossly-crosspost-listing` | Finds an inventory item, checks the marketplace accounts, gathers required fields, confirms, publishes, follows the publishing jobs and reports each result. Uses AI tools, see [AI models used](#ai-models-used). |
| `skills/crossly-daily-sales-report` | Today's checklist, sales, revenue and net profit, the split by marketplace, and what needs a decision. Read-only. |
| `skills/crossly-handle-offers` | Storefront and marketplace offers checked against each listing's floor price; nothing is sent without your approval. |
| `skills/crossly-stock-fix` | Failed delists after a sale, the listing issue queue, stock corrections after a recount, failed publishes and takedowns. |

The skills and steering name only tools from the server's default tool list. A few things are done in the Crossly app
instead: adding or reconnecting a marketplace account, adding a marketplace to a listing that already exists,
crossposting or delisting many existing listings in one go, choosing field by field between Crossly's value and a
marketplace's, inventory holds, and source store sync.

### Interactive views

In clients that support MCP Apps, the server can show interactive views for orders, listings, sales and today's
checklist. An action in a view that would change something asks you to confirm before it runs. In other clients the
same tools return plain results.

## AI models used

**The skills and steering in this power run in your own agent model, the one you chose in Kiro.** They are
instructions that the model follows, and they call the Crossly tools. The power ships no model of its own.

**Some Crossly tools send part of the request to another AI model that Crossly does not run.** That model is run by
the AI provider set for the seller's account: the seller chooses it in their Crossly settings, or, for a seller whose
account is managed by a partner and who has set none, that partner chooses it. The provider is one of **OpenAI,
Anthropic, Google (Gemini), Groq, OpenRouter, xAI or Together AI**, or an OpenAI-compatible endpoint of their own.
With no provider set, no outside AI model is called.

| Tools | What the AI model does | What the provider receives |
| --- | --- | --- |
| `magic_scan`, `magic_synthesize` (Magic List) | Reads size, brand and material from the photos and writes the draft listing (title, description, category, item specifics). | The item's photos, the matched listings' details and the seller's note. |
| `listing_magic_fill` | Chooses categories and attributes that Crossly's fixed lookups cannot resolve. | The listing's fields and the seller's note. |
| `inbox_ai_suggest` (suggested replies) | Writes a suggested reply. Nothing is sent to the buyer. | The conversation's messages and the linked item's title, price, brand, condition and description. |
| `import_listing_by_url`, `start_import` | Decides whether an imported listing duplicates one the seller has, only when Crossly's own checks cannot tell. | Both listings' title, brand, size, condition and photo. |
| `crosspost_listing`, `update_listing` | Picks attribute values for OfferUp listings only. It writes no title or description. | The item's listing details. |

Every other tool calls no AI model. Separately, `magic_scan` sends the item's main photo to an image search service
to find matching marketplace listings.

In this power, the `crossly-crosspost-listing` skill is the only skill that calls tools from this table
(`crosspost_listing`, `update_listing` and `listing_magic_fill`). The other skills call none of them. The steering
file names the tools in this table so the agent tells you before it calls one.

## Safety

Crossly tools act on your real store and live marketplace listings. The skills read before they write, show what will
change, and ask before anything that changes prices, listings, offers or stock.

- The power talks only to Crossly (`https://crossly.net`).
- The power stores no credentials. Kiro keeps the OAuth tokens for your Crossly sign-in.

## Prefer a local server or a token?

Crossly's MCP server also runs locally with a personal access token
([create one](https://crossly.net/settings/api/tokens/new)). Replace `mcp.json` with:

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

Export the token as `CROSSLY_PAT`, restart Kiro and approve the variable. Requires Node.js 20+.

More skills for building on the Crossly API (webhooks, OAuth apps, the buyer API and more) are in
[crossly-dev/crossly-skills](https://github.com/crossly-dev/crossly-skills). The five skills in this power are
maintained here and written for the hosted server's default tool list; CI validates the manifests against the Agent
Plugins schemas and checks that every tool the docs name is in that list.

## Links

- MCP and agent guide: https://crossly.net/docs/mcp-agent
- MCP server source: https://github.com/crossly-dev/crossly-mcp

## Support, privacy and terms

- Support: https://crossly.net/contact/support or support@crossly.net
- Issues: https://github.com/crossly-dev/crossly-kiro/issues
- Privacy policy: https://crossly.net/legal/privacy
- Terms of service: https://crossly.net/legal/terms

## License

[MIT](LICENSE)

---

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/crossly.svg" alt="Crossly"></a>
</p>
<p align="center">
  <b>Crossly</b>: list once, sell everywhere.<br>
  <a href="https://crossly.net">Website</a> · <a href="https://crossly.net/docs">API docs</a> · <a href="https://github.com/crossly-dev/crossly-sdk">SDK</a> · <a href="https://github.com/crossly-dev/crossly-cli">CLI</a> · <a href="https://github.com/crossly-dev/crossly-mcp">MCP</a> · <a href="https://github.com/crossly-dev">All repos</a>
</p>
