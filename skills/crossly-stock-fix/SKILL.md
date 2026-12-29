---
name: crossly-stock-fix
description: Find and fix inventory and stock problems in a Crossly store with the Crossly MCP tools. Items that sold but are still live on another marketplace (failed delists), the listing issue queue (quantity or price out of line with a marketplace, partly delisted, hidden or stale listings, failed publishes), wrong counts after a recount, and listings that have to come down. Shows each problem, proposes the fix, and applies only what the seller approves. Use when a seller reports an oversell or double sale, wrong stock, a listing still up after it sold, or asks to check their stock.
---

# Stock problems and fixes

Needs the Crossly MCP server (see **crossly-setup**). Fixes change what buyers can order, so show each change and get
approval first. Work from the most urgent problem down.

## 1. Sold but still live (double-sale risk)

`list_delist_outcomes` with status failed lists recent sales where the item is still live on another marketplace,
with what happened on each marketplace. `list_listings` with status sold and `stillLive` true finds the same risk
from the listing side.

Explain each failure (often a marketplace account that needs reconnecting, see **crossly-setup**) and, once approved,
call `retry_delist_outcome` with the sale id and the marketplace. A result saying it is already delisted means
nothing is left to do.

## 2. The listing issue queue

`get_listing_issues` lists what needs attention across the seller's listings, most severe first: sold but still
live, partly delisted, quantity or price out of line with a marketplace, missing SKU, failed publish, stale sync,
hidden by the marketplace. Pass `type` for one kind, or `listingId` for one listing. Each issue names the listing,
the marketplace, the reason and the fix that can be run for it.

For each issue, say what the fix would do and recommend one of:

- Run the fix: `fix_listing_issue` with the issue's `key`. Some fixes act on the marketplace: a delist takes a live
  listing down and a price fix changes a live price. Run those only when the seller asked for it or the item is sold
  out.
- Set it aside: `dismiss_listing_issue` with the `key` for 7 days, 30 days or for good. Only when the seller says the
  issue is expected.
- Leave it for the Crossly app: adding a missing SKU and resolving variations cannot be run from here. The seller
  does those in Crossly at https://crossly.net.

After approved fixes, read `get_listing_issues` again and confirm the issues are gone.

## 3. Correct the counts

Read the current numbers first: `list_inventory` (by `search` or `sku`) and `get_inventory_item`, which also shows
every marketplace the item is listed on.

Change stock with `adjust_stock`: either `delta` (a signed change, such as +3 or -1) or `setTo` (the count to end
at), never both, plus a reason that fits the direction: received, found or returned for increases; damaged, lost or
written_off for decreases; recount, transfer or correction otherwise. Tell the seller before saving that:

- the new count is pushed to every marketplace the item is on, and a count of 0 ends its listings;
- lost and written_off also record the item's cost as a write-off in the seller's books.

After a physical recount, show the before and after for every item and get approval before saving any of them.

`update_inventory_item` edits the catalog record (title, SKU, cost and so on). Its `quantity` is stored in Crossly
only and is not pushed to live listings, so use `adjust_stock` for stock corrections.

## 4. Failed publishes

`list_publish_tasks` with `state` failed shows the crosspost, update, delist and relist jobs that failed, each with
the marketplace's error. Fix the cause when the error names one, then `retry_publish_tasks` with the task ids. If
the seller no longer wants that listing on that marketplace, `discard_publish_task` removes the failed task and
sends nothing.

## 5. Take a listing down

When an item is gone and a listing is still up, `delist` with the listing id and `platforms` to limit it to the
marketplaces named. Without `platforms` it is taken down from every marketplace it is live on, so name them unless
the seller wants it gone everywhere.

## Done in the Crossly app

These are not available through this power's tools. Send the seller to https://crossly.net for them:

- choosing field by field between Crossly's value and a marketplace's value for a listing;
- inventory holds, and releasing held units;
- setting quantities for many items at once;
- per-marketplace quantity caps and safety buffers;
- syncing from a source store;
- the history of stock adjustments.

## Report

List what was fixed, what was left as is, and anything that still needs the seller (a marketplace account to
reconnect, or one of the fixes above that is done in the Crossly app).
