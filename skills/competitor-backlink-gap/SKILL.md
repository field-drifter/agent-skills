---
name: competitor-backlink-gap
description: Find referring domains that link to every competitor the user lists but not to the user's own site, spam-filtered, dofollow-checked and scored for outreach, or list the referring domains of one site. Use when the user asks for backlink gap analysis, link gap, link building prospects, competitor backlinks or a referring domains check.
license: MIT
compatibility: Needs the hosted Apify MCP server connected to field_drifter/competitor-backlink-gap-api, or an Apify API token for the Apify API. Live data needs a paid Apify plan.
metadata:
  author: Field Drifter
  actor: field_drifter/competitor-backlink-gap-api
  mcp-tool: field_drifter--competitor-backlink-gap-api
---

# Competitor backlink gap

Runs the Apify Actor [Competitor Backlink Gap & Referring Domains for Outreach](https://apify.com/field_drifter/competitor-backlink-gap-api). It returns up to 1,000 referring domains that link to every competitor listed but not to the target site, each scored by outreach priority.

## Connect

MCP server URL:

```text
https://mcp.apify.com?tools=field_drifter/competitor-backlink-gap-api
```

The Actor is exposed as the tool `field_drifter--competitor-backlink-gap-api`. The server also adds `get-actor-run`, `get-dataset-items`, `get-key-value-store-record` and `abort-actor-run`. Client configs are in the repository README. Official MCP Registry ID: `io.github.field-drifter/competitor-backlink-gap-api`.

## Modes

| `mode` | What it returns |
|---|---|
| `competitor_backlink_gap` (default) | Referring domains that link to every one of 1-5 `competitorDomains` and not to `targetDomain` |
| `referring_domains_audit` | The spam-filtered referring domains of the one site in `targetDomain` |

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `mode` | string | `"competitor_backlink_gap"` | See modes above |
| `targetDomain` | string | none | **Required.** Your site; domains already linking to it are left out. In audit mode, the site to audit. `https://`, `www.` and paths are removed automatically |
| `competitorDomains` | array of strings | none | Required for gap mode, 1-5 domains. Only sites linking to every listed competitor are returned, so 1-2 competitors give a longer list |
| `maxDomains` | integer | `500` | 10 to 1,000. Billed per 500-domain pack. The second pack is charged only if the first pack fills all 500 rows |
| `minDomainRank` | integer | `20` | 0-100. Leaves out referring domains ranked below this |
| `maxSpamScore` | integer | `40` | 0-100, lower is cleaner |
| `dofollowOnly` | boolean | `true` | Count only dofollow backlinks |
| `excludeSubdomains` | boolean | `true` | Ignore links that point only to subdomains |
| `includeTargetBaseline` | boolean | `false` | Gap mode only. Also checks your own referring domains and adds the comparison to `SUMMARY`. Billed as one referring-domains pack |
| `sampleMode` | boolean | `false` | 10-domain sample of made-up `.example` domains, no live lookup, no charge |

Free Apify plans always get the 10-domain sample. Live results need a paid Apify plan. If the user sets a maximum charge per run, it must be at least the Actor's minimum run budget shown on the Store page.

Rank and spam filters are applied to each referring domain's metrics for the first competitor in the list, and results are sorted by that rank. The `www.` and non-`www.` versions of a referring domain are merged, so a run can return slightly fewer domains than `maxDomains`.

## How to run

1. If the user wants to check the output columns first, or is on a free plan, run with `"sampleMode": true` and say the domains are made-up samples.
2. Get the user's domain and 1-5 competitor domains. Suggest 1-2 competitors if they want a longer list.
3. Keep the default filters unless the user asks for stricter or looser ones.
4. Call the Actor tool. If the run is still going, check it with `get-actor-run`.
5. Read the dataset rows and the `SUMMARY` record. Present `outreach_ready` rows first, sorted by `outreach_priority_score`, with `recommended_outreach_angle`. Check `is_sample` before presenting domains as real prospects.

## Example prompts

- "Find sites that link to ahrefs.com and semrush.com but not to moz.com, and rank them for outreach."
- "List the referring domains of ahrefs.com with spam filtering."
- "Show me a sample of the backlink gap output first." Input: `{"targetDomain": "moz.com", "sampleMode": true}`

```json
{
  "mode": "competitor_backlink_gap",
  "targetDomain": "moz.com",
  "competitorDomains": ["ahrefs.com", "semrush.com"],
  "maxDomains": 500,
  "minDomainRank": 20,
  "maxSpamScore": 40,
  "dofollowOnly": true,
  "excludeSubdomains": true
}
```

## Output

Each dataset row is one referring domain: `referring_domain`, `mode`, `target_domain`, `outreach_priority_score` (0-100), `outreach_ready`, `domain_rank`, `competitor_overlap_count`, `competitor_overlap_ratio`, `competitor_targets_linked`, `total_backlinks_to_targets`, `total_referring_pages`, `dofollow_ratio`, `spam_score`, `spam_risk_tier` (`low`, `medium`, `high`), `link_acquisition_difficulty` (`easy`, `moderate`, `hard`), `recommended_outreach_angle`, `broken_backlinks`, `first_seen`, `last_seen` (always `null`), `platform_types`, `top_countries` (filled in audit mode only), `is_sample`.

Link shorteners and job boards stay in the dataset but are never tagged `outreach_ready`.

The `SUMMARY` key-value record holds `isSample`, `sampleReason`, `warnings`, `totalProspectsFound`, `outreachReadyCount`, `highPriorityCount`, `averageDomainRank`, `averageSpamScore`, `overlapDistribution`, `difficultyDistribution`, `top10QuickWins`, `targetBaseline`, `pagination` and `billing`.

## Troubleshooting

- **Rows are `.example` domains with `is_sample: true`**: sample mode or a free Apify plan. Not live data.
- **Few or no results**: only domains linking to every listed competitor are returned. Remove competitors, or lower `minDomainRank` / raise `maxSpamScore`.
- **Input error about the target**: `targetDomain` is required.
- **Run stops before charging**: the maximum charge per run is below the run price.
