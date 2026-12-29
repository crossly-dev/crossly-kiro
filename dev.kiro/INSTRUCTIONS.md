# Crossly

Crossly (https://crossly.net) is a crosslisting platform for resellers: one inventory, listed on eBay, Poshmark,
Mercari, Depop, Etsy, Grailed, Vinted, Whatnot, Shopify and more. This power connects Kiro to Crossly's hosted MCP
server at `https://crossly.net/mcp`, with its default tool list. The first time a Crossly tool runs, Kiro opens a
Crossly sign-in page (OAuth with dynamic client registration); there is no key to paste.

The tools act on the signed-in seller's real store and live marketplace listings.

Skills in this power:

- `crossly-setup`: confirm the connection to Crossly (`get_analytics_today`), report which marketplace accounts are
  working, need attention soon, need reconnecting or are not connected, and say what to do in the Crossly app.
- `crossly-crosspost-listing`: publish an inventory item to marketplaces, with an account and required-field check,
  then follow the publishing jobs. Calls tools that may use an outside AI model (see below).
- `crossly-daily-sales-report`: today's checklist, sales, profit, split by marketplace, what needs a decision.
- `crossly-handle-offers`: review offers against each listing's floor and respond only with approval.
- `crossly-stock-fix`: failed delists after a sale, the listing issue queue, stock corrections after a recount,
  failed publishes and takedowns.

Marketplace accounts are added and reconnected in the Crossly app at https://crossly.net, not through this power.
The tools report each account's state. Adding a marketplace to a listing that already exists, crossposting or
delisting many existing listings in one go, choosing field by field between Crossly's value and a marketplace's,
inventory holds and source store sync are also done in the Crossly app.

## AI models used

The skills and steering in this power run in the user's own agent model, the one chosen in Kiro. The power ships no
model of its own.

Some Crossly tools send part of the request to another AI model that Crossly does not run: `magic_scan`,
`magic_synthesize` and `listing_magic_fill` (Magic List), `inbox_ai_suggest` (suggested replies), and narrower uses
in `import_listing_by_url`, `start_import`, `crosspost_listing` and `update_listing`. That model is run by the AI
provider set for the seller's account: the seller chooses it in their Crossly settings, or, for a seller whose
account is managed by a partner and who has set none, that partner chooses it. It is one of OpenAI, Anthropic,
Google (Gemini), Groq, OpenRouter, xAI or Together AI, or an OpenAI-compatible endpoint of their own, and it receives
the item's photos and listing details, or the conversation's messages. With no provider set, no outside AI model is
called. Every other tool calls no AI model. Tell the seller before calling one of these tools.

## Interactive views

In clients that support MCP Apps, the server can show interactive views for orders, listings, sales and today's
checklist. An action in a view that would change something asks the seller to confirm before it runs. In other
clients the same tools return plain results.

Ground rules are in `steering/crossly.md`. Full guide: https://crossly.net/docs/mcp-agent
