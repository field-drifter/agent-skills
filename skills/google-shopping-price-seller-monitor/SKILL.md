---
name: google-shopping-price-seller-monitor
description: Monitor Google Shopping prices and sellers for product keywords or SKUs, with multi-seller offers, direct merchant links, price spread, MAP violation checks, unauthorized-seller flags and price or seller changes since the last run. Use when the user asks to track Google Shopping prices, compare sellers for a product, check MAP compliance, find unauthorized resellers, or watch competitor prices over time.
license: MIT
compatibility: Needs the hosted Apify MCP server connected to field_drifter/google-shopping-price-seller-monitor, or an Apify API token for the Apify API. Live data needs a paid Apify plan.
metadata:
  author: Field Drifter
  actor: field_drifter/google-shopping-price-seller-monitor
  mcp-tool: field_drifter--google-shopping-price-seller-monitor
---

# Google Shopping price and seller monitor

Runs the Apify Actor [Google Shopping Scraper: Price, Sellers & MAP Monitor](https://apify.com/field_drifter/google-shopping-price-seller-monitor). For each product keyword or SKU it returns the Google Shopping listings, then looks up the sellers of the matching products and reports the lowest, highest and median price, the price spread, the buy-box seller, direct merchant links, MAP violations, sellers outside an approved list, and changes since the previous run.

## Connect

MCP server URL:

```text
https://mcp.apify.com?tools=field_drifter/google-shopping-price-seller-monitor
```

The Actor is exposed as the tool `field_drifter--google-shopping-price-seller-monitor`. The server also adds `get-actor-run`, `get-dataset-items`, `get-key-value-store-record` and `abort-actor-run`. Client configs are in the repository README. Official MCP Registry ID: `io.github.field-drifter/google-shopping-price-seller-monitor`.

## Modes

| `mode` | What it does | Needs |
|---|---|---|
| `search_and_sellers` (default) | Searches each query, then looks up the sellers of up to `maxSellerLookupsPerQuery` matching products per query | `queries` |
| `search` | Keyword search only, up to 40 product listings per query, no seller lookups | `queries` |
| `seller_lookup` | Seller lists for products already known by their IDs, with no search step | `sellerTargets`, each with `product_id`, `gid` and `data_docid` |

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `mode` | string | `"search_and_sellers"` | See modes above |
| `queries` | array of strings | `["Dyson V15 Detect"]` | Product names or model numbers, up to 100 per run, each up to 200 characters, for example `Sony WH-1000XM5`. Longer terms are shortened to 200 characters with a warning in `SUMMARY.warnings`. Barcodes and ISBNs are not a reliable search: an item that is only a 12 to 14 digit barcode or ISBN is skipped at no charge, whether or not `expectedBrand` is set, and the other searches still run. Each skipped item returns a row with `recordType: "error"` that explains the fix in `errorMessage`. Required in `search` and `search_and_sellers` modes. Duplicates removed. Each completed search is charged as one `shopping-search` on a live run |
| `sellerTargets` | array of objects | `[]` | For `seller_lookup` mode, up to 100 per run. Each object needs `product_id`, `gid` and `data_docid` together; a target missing any of the three, or with an invalid ID, is skipped and reported, not looked up. If every target in `seller_lookup` mode is missing an ID or has an invalid one, a live run fails without a charge. Each ID must be 3-128 characters of letters, numbers, underscores, colons or hyphens. Optional per target: `title`, `mapPrice`, `authorizedSellers` (these override the run-level values for that product) |
| `location` | string | `"US"` | One of 45 markets: `US`, `GB`, `CA`, `AU`, `DE`, `FR`, `ES`, `IT`, `NL`, `SE`, `NO`, `DK`, `FI`, `BE`, `AT`, `CH`, `IE`, `PL`, `PT`, `JP`, `SG`, `NZ`, `MX`, `BR`, `IN`, `AE`, `KR`, `AR`, `CL`, `CO`, `CZ`, `GR`, `HU`, `ID`, `IL`, `MY`, `PH`, `RO`, `SA`, `SK`, `ZA`, `TH`, `TR`, `UA`, `VN`. One market per run |
| `language` | string | `"auto"` | `auto` or one of 32 language codes: `en`, `de`, `fr`, `es`, `it`, `nl`, `ja`, `ko`, `pt`, `pt-br`, `pt-pt`, `pl`, `sv`, `no`, `da`, `fi`, `ar`, `hi`, `cs`, `el`, `hu`, `ro`, `sk`, `id`, `ms`, `fil`, `th`, `vi`, `tr`, `uk`, `he`, `iw`. `auto` uses the country's main language, for example `de` for `DE` or `ja` for `JP`, or `en` where that language is not supported |
| `expectedBrand` | string | none | Brand used to check that the search returned the right product family, up to 100 characters; longer names are shortened with a warning in `SUMMARY.warnings`. Set it to the user's brand when you know it; otherwise leave it blank and the Actor derives the match words from each query. If the results fall below `minBrandMatchRatio`, the Actor retries the search once, then sets `lowRelevanceWarning` and skips seller lookups for that query |
| `minBrandMatchRatio` | number | `0.2` | 0.05 to 1.0. Share of results that must match the brand or query words |
| `maxSellerLookupsPerQuery` | integer | `3` | 0 to 10. Matching products per query that get a full seller lookup in `search_and_sellers` mode. Each completed lookup is charged on a live run. The Actor attempts at most 100 seller lookups per run, then stops with `budgetStopped: true`; split larger product lists into several runs |
| `mapPrice` | number | none | Minimum Advertised Price, a number of at least 0.01 (for example, `348`). New, in-stock offers and offers with an unknown condition listed below it are flagged as MAP violations, except on low-relevance rows |
| `authorizedSellers` | array of strings | `[]` | Approved seller names, case-insensitive, up to 200. Any other seller on a monitored product is listed in `unauthorizedSellers` |
| `excludeUsedFromMap` | boolean | `true` | Leaves used, refurbished, open-box and out-of-stock offers out of MAP flags. They still appear in the seller list |
| `diffMode` | boolean | `false` | Compares this run with the previous snapshot of the same watchlist and reports price changes, new or removed sellers, buy-box switches and MAP changes. Not billed separately |
| `watchlistKey` | string | `"default-watchlist"` | Names the saved snapshot for Diff Mode. 1-64 letters, numbers, hyphens or underscores. Use one key per product set or client |
| `diffStoreName` | string | `"field-drifter-shopping-diff-v2"` | Named key-value store that keeps the snapshots between runs. 3-63 letters, numbers or hyphens; cannot start or end with a hyphen |
| `onlyChanges` | boolean | `false` | With Diff Mode on and a baseline present, outputs only products that changed |
| `maxCostUsd` | number | none | Spend ceiling for the run, at least `$0.03`. The Actor stops before any new search or seller lookup that would go over it |
| `demoMode` | boolean | `false` | Returns sample records with the same fields, no live lookup, no charge |

Free Apify plans always get sample records at no charge. Live Google Shopping data needs a paid Apify plan. If the user sets a maximum charge per run, it must be at least `$0.03`.

The IDs for `sellerTargets` come from earlier results: product rows carry `productId`, `gid` and `dataDocid`, which can be `null`. Use only rows from a live run where all three are present, and pass them back as `product_id`, `gid` and `data_docid`.

## Pricing

Billed per event by Apify. The price depends on the user's Apify plan tier.

| Event | What it bills | FREE / BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| `run-start` | Once per paid run (base price), charged together with the first completed search or seller lookup | $0.018 | $0.0165 | $0.015 |
| `shopping-search` | One keyword or SKU search, up to 40 listings | $0.045 | $0.041 | $0.038 |
| `seller-lookup` | One product's seller list, up to 10 sellers, per completed lookup, including lookups with no offers | $0.012 | $0.011 | $0.010 |

Examples at FREE / BRONZE prices: one search is $0.018 + $0.045 = $0.063; one search plus 3 seller lookups is $0.099; one direct seller lookup is $0.018 + $0.012 = $0.030. Sample runs, including every run on a free plan, are not charged. Current prices are on the Store page.

The base price (`run-start`) is charged once per run, together with the first completed search or seller lookup. Searches and seller lookups are billed per completed search or seller lookup, including zero-result searches or lookups. Failed searches and seller lookups are not charged. Diff Mode, input validation, and relevance retries cost nothing extra.

## How to run

1. If the user wants to see the output fields first, or is on a free plan, run with `"demoMode": true` and say the records are sample data.
2. Get the product keywords or SKUs, the brand, and the market. Set `expectedBrand` to the user's brand when you know it; otherwise the Actor derives the match words from each query.
3. Put all queries in one `queries` array so the check is one run, not one run per query. In `search_and_sellers` mode, if the number of queries times `maxSellerLookupsPerQuery` is over 100, lower `maxSellerLookupsPerQuery` or split the queries across runs.
4. Keep `maxSellerLookupsPerQuery` at 3 unless the user wants more products audited per query. Use `"mode": "search"` when the user only needs listing prices.
5. Add `mapPrice` and `authorizedSellers` only if the user gives them. For change tracking, set `"diffMode": true` and a stable `watchlistKey`.
6. Start the run asynchronously. Seller lookups can take 1 to 4 minutes per batch, so do not wait on one blocking call. Start the run, then check it with `get-actor-run` until it finishes. A run that is still going is not an empty result.
7. Read the dataset rows and the `SUMMARY` record. Check `sampleMode` before presenting prices as real, and check `lowRelevanceWarning` before trusting a product match. Report MAP violations and unauthorized sellers first.

## Example prompts

- "Who sells the Dyson V15 Detect on Google Shopping in the US, and what is the price spread?"
- "Check whether any seller lists the Sony WH-1000XM5 below our MAP of $348, ignoring used offers."
- "Track prices for these 5 SKUs every day and tell me what changed since yesterday." Input: `{"diffMode": true, "watchlistKey": "daily-skus"}`
- "Show me a sample of the Google Shopping monitor output first." Input: `{"demoMode": true}`

```json
{
  "mode": "search_and_sellers",
  "queries": ["Sony WH-1000XM5"],
  "expectedBrand": "Sony",
  "location": "US",
  "maxSellerLookupsPerQuery": 3,
  "mapPrice": 348,
  "authorizedSellers": ["Best Buy", "Sony"],
  "diffMode": true,
  "watchlistKey": "sony-audio"
}
```

Direct seller lookup for a product found in an earlier run:

```json
{
  "mode": "seller_lookup",
  "sellerTargets": [
    {
      "product_id": "PRODUCT_ID_FROM_EARLIER_ROW",
      "gid": "GID_FROM_EARLIER_ROW",
      "data_docid": "DATA_DOCID_FROM_EARLIER_ROW",
      "mapPrice": 348
    }
  ]
}
```

## Output

Each dataset row is one product. `recordType` is `product_sellers` (seller lookup done), `search_listing` (search result without a seller lookup), `skipped_target` (a `sellerTargets` entry with missing or invalid IDs) or `error`.

Product fields: `query`, `productId`, `gid`, `dataDocid`, `title`, `currency`, `minPrice`, `maxPrice`, `medianPrice`, `priceSpreadPct`, `sellerCount`, `buyBoxWinner`, `mapPrice`, `mapViolation`, `mapViolationCount`, `unauthorizedSellers`, `brandMatchRatio`, `lowRelevanceWarning`, `diff`, `sellers`, `sampleMode`, `checkedAt`.

Each entry in `sellers` has the seller name, domain, direct merchant URL, price, shipping, total price, condition and availability, plus MAP and authorized flags. Total price is the listed price plus listed shipping; tax is not included, and shipping that Google does not list is unknown, not free. Offers without a stated condition from marketplace sellers are marked as condition unknown.

`diff` is filled when Diff Mode is on: `diffStatus` (`baseline_seeded`, `compared`, `skipped_unreliable`), price change, new and removed sellers, buy-box change and MAP change. The first run of a watchlist only saves the baseline. Failed, empty or low-relevance results are not compared and do not overwrite the saved snapshot.

The `SUMMARY` key-value record holds `sampleMode`, `sampleReason` (`demo_mode` or `free_plan_gate`), `mode`, `queriesProcessed`, seller lookup counts, `lowRelevanceQueries`, `mapViolationsFound`, `diffModeEnabled`, `watchlistKey`, `budgetStopped`, `budgetStopReason`, `eventsCharged`, `errors` and `warnings`.

## Troubleshooting

- **Rows have `sampleMode: true`**: sample mode or a free Apify plan. The prices are not live.
- **`lowRelevanceWarning: true`**: Google Shopping returned unrelated products, no results, or the search failed. Read the row's `errorMessage`. For unrelated products, check `expectedBrand` and make the query more specific (brand plus model); for no results, try a broader product name.
- **Seller target skipped**: `product_id`, `gid` or `data_docid` was missing or invalid. All three are required; copy them from the same row of a recent live run in the same `location`.
- **Input error about queries**: `queries` is required in `search` and `search_and_sellers` modes. There is no `keywords` input.
- **A row has `recordType: "error"` and says a barcode or ISBN was skipped**: that item in `queries` is only a 12 to 14 digit barcode or ISBN, so it was not searched and not charged. The run still succeeds and the other searches still run; `SUMMARY.skippedBarcodeQueries` gives the count. Replace the barcode or ISBN in `queries` with the product name, model number or book title, like `["Sony WH-1000XM5"]`.
- **`watchlistKey` rejected**: use only letters, numbers, hyphens and underscores, up to 64 characters.
- **`diff` shows `baseline_seeded`**: the first run of this watchlist has nothing to compare with.
- **Run stops early or `budgetStopped: true`**: read `SUMMARY.budgetStopReason` for the cause. If `maxCostUsd` or the maximum charge per run was too low, raise it or monitor fewer products. Other causes are the 100 seller lookup limit per run, the run timeout, the service's daily capacity or a billing error; follow the instructions in `budgetStopReason`.
- **Run seems slow**: seller lookups can take 1 to 4 minutes per batch. Keep checking with `get-actor-run` instead of starting the run again.
