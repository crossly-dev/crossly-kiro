---
name: crossly-crosspost-listing
description: "Publish a Crossly inventory item to one or more marketplaces (eBay, Poshmark, Mercari, Depop, Etsy, Shopify and more) through the Crossly MCP tools. Find the item, check that the marketplace accounts are working, gather the required fields, confirm with the seller, publish, follow the publishing jobs and report each marketplace's result with fixes for failures. Use when a seller asks to list or crosspost an item that is in their Crossly inventory. AI disclosure: this skill runs in your own agent model (the one you chose in Kiro), and three of the Crossly tools it calls send listing details to another AI model that Crossly does not run (listing_magic_fill for categories and attributes; crosspost_listing and update_listing for OfferUp attributes only). That model is run by the AI provider set for the seller's Crossly account, one of OpenAI, Anthropic, Google (Gemini), Groq, OpenRouter, xAI, Together AI or an OpenAI-compatible endpoint of their own. With no provider set, no outside AI model is called."
---

# Crosspost an inventory item

Needs the Crossly MCP server (see **crossly-setup**). Crossposting puts real listings in front of buyers, so confirm
before publishing.

What this skill does: it publishes an item from the seller's Crossly inventory to the marketplaces they choose, by
creating a listing with `crosspost_listing`. What it does not do: add a marketplace to a listing that already
exists. That is done in the Crossly app at https://crossly.net, on the listing's page. If the item already has a
listing, say so and point the seller there instead of creating a second listing for the same item.

## 1. Find the item

- `list_inventory` with `search` (title or description text) or `sku`. To find what is not yet on a marketplace, pass
  `platforms` with `platformMode` set to "not_listed".
- `search` when the seller gives an identifier (SKU, barcode, a marketplace listing id or a listing URL).
- `get_inventory_item` with the item's id: it returns the item and every marketplace listing attached to it, so you
  can see where it is already live.
- Not in the inventory yet: `create_inventory_item` adds it to the catalog (it is not listed anywhere until it is
  crossposted). Use only details the seller gave you.

Keep the inventory item id. A listing made from an inventory item stays linked to its stock, so a sale on one
marketplace ends the listings on the others.

Show the title, price, quantity, number of photos and the marketplaces the item is already live on.

## 2. Pick marketplaces that can take it

1. Ask which marketplaces to publish to, or offer the ones with a working account.
2. `list_platform_accounts` shows each marketplace account and its status; `get_connections_health` shows when each
   was last seen working. Publishing to a marketplace where the seller has no working account fails.
3. For a marketplace that is not connected or needs reconnecting, point to **crossly-setup** (the seller fixes it in
   the Crossly app) and leave that marketplace out.

## 3. Gather the fields

- `get_platform_required_fields` for each chosen marketplace shows what a listing needs there: the common fields
  (title, description, price, condition, photos, brand, size, color) plus that marketplace's own.
- Category: `search_crossly_categories` finds the Crossly category (already mapped to each marketplace's category),
  and `get_crossly_category_aspects` lists its item specifics and which are required.
- `check_listing_duplicates` with the title (and a photo when there is one) shows whether the seller already has a
  matching listing. If it finds one, stop and ask.

Ask the seller for anything that is missing. Never invent a price, brand, size or measurement.

## 4. Confirm and publish

State exactly what will happen, for example "List *Nike Air Max 90, size 10* at $85 on Poshmark and Depop", and wait
for a yes.

Call `crosspost_listing` with `inventoryItemId`, `platforms` and `data` (at least title, description, price and
images; it is merged with the inventory item's defaults). Add `categoryId`, `itemSpecifics`, `condition` and `brand`
when you have them. It creates the listing and starts one background job per marketplace.

Pass an `idempotencyKey` and reuse it if the call has to be retried, so nothing is listed twice.

Publishing is asynchronous: a queued job is not a live listing yet. Check progress with `list_publish_tasks`
(`listingId`, and `state` of active, failed or done), or `get_listing` for each marketplace's status and link. Check
at most five times, waiting longer each time (about 10, 20, 40, 60 and 60 seconds), then stop and report what is
still publishing instead of waiting on it. The seller can ask for another check later.

## 5. Fix failures

A failed task carries the marketplace's error in plain words. Fix the cause first, then retry only that task.

- Missing shipping, returns, handling time or payment terms: `check_listing_readiness` says what is missing for each
  marketplace and where the seller sets it.
- Missing category or attributes on one marketplace: offer `listing_magic_fill` for that listing and marketplace. It
  fills only empty fields, never overwrites what the seller set, and changes only the listing stored in Crossly.
  Tell the seller that this tool may send the listing's fields to the AI provider set for their account, and show
  what it filled (`get_listing`) before going on.
- A wrong or missing value: `update_listing` with only the fields to change, after the seller approves them. It
  also pushes the change to the marketplaces the listing is already live on.
- Then `retry_publish_tasks` with the failed task ids. If the seller no longer wants the item on that marketplace,
  `discard_publish_task` removes the failed task and sends nothing.

## 6. Report

Per marketplace: live (with the link when returned), still publishing, left out (and why), or failed with its error
and what would fix it.
