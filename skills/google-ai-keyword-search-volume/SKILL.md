---
name: google-ai-keyword-search-volume
description: Get Google keyword search volume and AI search volume side by side, with CPC, competition, 3-month and 12-month trends and a GEO opportunity score, for a keyword list by country or city, or for the keywords a competitor domain ranks for. Use when the user asks for keyword research, search volume, AI search demand, GEO keyword scoring, local keyword volume or competitor keyword gaps.
license: MIT
compatibility: Needs the hosted Apify MCP server connected to field_drifter/google-ai-keyword-search-volume, or an Apify API token for the Apify API. Live data needs a paid Apify plan.
metadata:
  author: Field Drifter
  actor: field_drifter/google-ai-keyword-search-volume
  mcp-tool: field_drifter--google-ai-keyword-search-volume
---

# Google and AI keyword search volume

Runs the Apify Actor [Keyword Search Volume: Google & AI Search Volume, GEO Score](https://apify.com/field_drifter/google-ai-keyword-search-volume). Each keyword comes back as one row with Google search volume, AI search volume (how often it is asked in AI assistants), CPC, trends and a GEO opportunity score from 0 to 100.

## Connect

MCP server URL:

```text
https://mcp.apify.com?tools=field_drifter/google-ai-keyword-search-volume
```

The Actor is exposed as the tool `field_drifter--google-ai-keyword-search-volume`. The server also adds `get-actor-run`, `get-dataset-items`, `get-key-value-store-record` and `abort-actor-run`. Client configs are in the repository README. Official MCP Registry ID: `io.github.field-drifter/google-ai-keyword-search-volume`.

## Modes

| `mode` | Use it for | Needs |
|---|---|---|
| `keywords` (default) | Google and AI search volume for a keyword list in one country | `keywords` or `keywordsText` |
| `local_keywords` | Google search volume for a city, state or metro area | A city, state or metro `locationCode`. AI search volume, if on, is reported for the whole country |
| `domain_gap` | The top 500 Google keywords a competitor ranks for, with AI search volume for the top 100 | `domain`, and a country-level location |

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `mode` | string | `"keywords"` | `keywords`, `local_keywords`, `domain_gap` |
| `keywords` | array of strings | none | Up to 5,000 per run, in batches of 1,000. Each keyword at most 80 characters and 10 words. Duplicates removed |
| `keywordsText` | string | none | Keywords separated by newlines or commas, combined with `keywords` |
| `domain` | string | none | Competitor domain for `domain_gap`, for example `hubspot.com` |
| `includeAiDemand` | boolean | `true` | Adds AI search volume, the AI-to-Google ratio and GEO scoring |
| `location` | string | `"US"` | Country code or name, for example `US`, `GB`, `DE` |
| `locationCode` | integer | none | Numeric location code, for example `1013962` Los Angeles, `1023191` New York, `1006886` London. Required for `local_keywords`. A city code in `keywords` mode switches the run to local pricing |
| `language` | string | empty | Leave empty (or send `"auto"`) to use English where the country supports it, otherwise the country's local language, for example `de` for Germany or `ja` for Japan. A language the country does not support is rejected before anything is charged, and the error lists the supported codes. Each country supports only certain languages; see the Actor README |
| `brandName` | string | none | Filled into the ready-made visibility tracker input in `SUMMARY` |
| `brandDomain` | string | none | Filled into the ready-made visibility tracker input in `SUMMARY` |
| `demoMode` | boolean | `false` | Sample rows with the same fields, at no charge. Sample numbers are made up |

Free Apify plans always get sample rows at no charge. Live Google and AI search volume needs a paid Apify plan. If the user sets a maximum charge per run, it must be at least the Actor's minimum run budget shown on the Store page.

## How to run

1. If the user wants to see the output format first, or is on a free plan, run with `"demoMode": true` and say the numbers are sample data.
2. Choose the mode. Ask for the city location code if the user wants city-level volume.
3. Send the whole keyword list in one run rather than one run per keyword.
4. Call the Actor tool. If the run is still going, check it with `get-actor-run`.
5. Read the dataset rows and the `SUMMARY` record. Sort or group by `geo_opportunity_score` and `priority_bucket`, and check `is_sample` before presenting numbers as real demand.
6. If the user wants to know whether AI assistants recommend their brand for these keywords, pass `SUMMARY.actor1_ready_input` to the AI Search Brand Visibility Tracker (`field_drifter/ai-search-brand-visibility-tracker`).

## Example prompts

- "Compare Google and AI search volume for these 20 CRM keywords in the US and rank them by GEO opportunity."
- "What are the top keywords hubspot.com ranks for, and which have rising AI search demand?"
- "Get search volume for 'emergency plumber' in Los Angeles."

```json
{
  "mode": "keywords",
  "keywords": [
    "best crm software for startups",
    "ai customer support platform",
    "project management tool for agencies"
  ],
  "includeAiDemand": true,
  "location": "US",
  "language": "en"
}
```

```json
{
  "mode": "local_keywords",
  "keywords": ["emergency plumber"],
  "location": "US",
  "locationCode": 1013962
}
```

## Output

Each dataset row is one keyword: `keyword`, `mode`, `location`, `language`, `google_monthly_volume`, `cpc_usd`, `competition_level` (`LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`), `competition_index`, `keyword_difficulty`, `ai_monthly_volume`, `ai_to_google_ratio`, `trend_3m_pct`, `trend_12m_pct`, `geo_opportunity_score`, `priority_bucket`, `suggested_ai_prompts`, `domain_rank_position` and `domain_etv` (domain_gap mode), `is_sample`.

`priority_bucket` is one of `quick_win_geo`, `rising_ai`, `high_cpc_seo`, `monitor`, `low_priority`, or `not_ai_enriched` (domain_gap rows outside the top 100 that did not get AI search volume).

Trends are capped at +1000% and are `null` when the earlier period averaged fewer than 10 monthly searches.

The `SUMMARY` key-value record holds `isSample`, `sampleReason`, `requestedMode`, `effectiveMode`, `autoSwitchedToLocal`, `location`, `totals`, `estimatedBuyerCostUsd`, `topQuickWins` and `actor1_ready_input`.

## Troubleshooting

- **Every row has `is_sample: true`**: the run was in demo mode or on a free Apify plan. The numbers are not real search demand.
- **`local_keywords` fails**: it needs a city, state or metro `locationCode`, not only a country.
- **Keyword rejected**: each keyword can be at most 80 characters and 10 words.
- **Run stops before charging**: the maximum charge per run is below the run price. Raise it or use fewer keywords.
