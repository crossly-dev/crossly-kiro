# Crossly

Crossly (https://crossly.net) is a crosslisting platform for resellers: one inventory, listed on eBay, Poshmark,
Mercari, Depop, Etsy, Grailed, Vinted, Whatnot, Shopify and dozens more. This power connects Kiro to Crossly's hosted
MCP server at `https://crossly.net/mcp`. The first time a Crossly tool runs, Kiro opens a Crossly sign-in (OAuth with
dynamic client registration); there is no key to paste.

The tools act on the signed-in seller's real store and live marketplace listings.

Skills in this power:

- `crossly-setup`: confirm the connection (`get_me`), check marketplace health, connect missing marketplaces.
- `crossly-crosspost-listing`: list an item on more marketplaces, with a preflight and required-field check.
- `crossly-daily-sales-report`: today's checklist, sales, profit, split by marketplace, what needs a decision.
- `crossly-handle-offers`: review offers against each listing's floor and respond only with approval.
- `crossly-stock-fix`: failed delists after a sale, marketplace drift, recounts, channel caps, source resync.

Ground rules are in `steering/crossly.md`. Full guide: https://crossly.net/docs/mcp-agent
