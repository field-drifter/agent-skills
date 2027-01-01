---
name: ai-search-brand-visibility
description: Check whether ChatGPT, Gemini, Claude, Google AI Overviews or Perplexity mention or recommend a brand versus its competitors, and get rank, share of voice, sentiment and citation-gap pages. Use when the user asks about AI search visibility, GEO, AEO, LLM SEO, brand mentions in AI answers, or which sites AI engines cite.
license: MIT
compatibility: Needs the hosted Apify MCP server connected to field_drifter/ai-search-brand-visibility-tracker, or an Apify API token for the Apify API.
metadata:
  author: Field Drifter
  actor: field_drifter/ai-search-brand-visibility-tracker
  mcp-tool: field_drifter--ai-search-brand-visibility-tracker
---

# AI search brand visibility

Runs the Apify Actor [AI Brand Visibility Tracker](https://apify.com/field_drifter/ai-search-brand-visibility-tracker). It asks AI answer engines the questions a brand's buyers ask, then reports whether the brand is named, where it ranks among the tracked brands, and which third-party pages the engines cite.

## Connect

MCP server URL:

```text
https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker
```

The Actor is exposed as the tool `field_drifter--ai-search-brand-visibility-tracker`. The server also adds `get-actor-run`, `get-dataset-items`, `get-key-value-store-record` and `abort-actor-run` for reading results. Client configs are in the repository README. Official MCP Registry ID: `io.github.field-drifter/ai-search-brand-visibility-tracker`.

## Inputs

All inputs are optional in the schema; a run without a brand uses the defaults.

| Input | Type | Default | Notes |
|---|---|---|---|
| `brandName` | string | `"HubSpot"` | Brand to track, max 120 characters |
| `brandDomain` | string | none | Used to detect citations of the brand's own site |
| `competitors` | array of strings | none | Up to 20. `"Name"`, `"Name\|domain.com"` or `"domain.com"` |
| `prompts` | array of strings | `["What is the best CRM software for small businesses?", "Which CRM would you recommend for a startup sales team?"]` | Up to 500. One check = 1 prompt x 1 engine x 1 repeat |
| `category` | string | none | With the default prompts left untouched, writes 10 buyer prompts for this category at no extra cost. Ignored if you enter your own prompts |
| `engines` | array of strings | `["gemini"]` | Any of `gemini`, `google_ai_overview`, `claude`, `openai`, `perplexity` |
| `repeats` | integer | `1` | 1 to 5. Every repeat is billed as a normal check |
| `country` | string | `"US"` | `US`, `GB`, `CA`, `AU`, `DE`, `FR`, `ES`, `IT`, `NL`, `SE`, `IN`, `SG`, `AE`, `JP`, `KR`, `HK`, `CN`, `BR`, `MX`, `PL`, `PT`, `AT`, `CH`, `BE`, `IE`, `NZ`, `DK`, `NO`, `FI`, `CZ`, `TW`, `ZA`, `IL`. Not applied to Google AI Overviews |
| `includeRawAnswers` | boolean | `true` | Adds the full answer text to each row; set `false` to keep only the short snippet |
| `includeSummaryReport` | boolean | `true` | Adds the summary row and saves `OUTPUT`, `AUDIT_REPORT.html` and `CITATION_GAPS.csv` |
| `verifyCitationUrls` | boolean | `false` | Adds the HTTP status of citation-gap pages to `CITATION_GAPS.csv` |
| `trackHistory` | boolean | `true` | Compares with the previous run of the same brand, country and prompts |
| `historyStoreName` | string | `ai-visibility-history` | Key-value store that keeps the snapshots |
| `reportBrandName` | string | none | Replaces the heading of `AUDIT_REPORT.html`, for example an agency name |
| `demoMode` | boolean | `false` | Clearly labelled sample data, no AI engine called. Demo checks are not charged; only Apify's $0.005 start fee applies |
| `alertWebhookUrl` | string | none | Public https URL that gets one message when visibility drops versus the previous run |
| `alertDropPoints` | number | `5` | Drop in percentage points that triggers the alert, 0.1 to 100 |
| `geminiApiKey`, `anthropicApiKey`, `openaiApiKey`, `perplexityApiKey` | string (secret) | none | Optional own keys, billed at the lower own-key rate |

Engine access:

- `gemini`: hosted key, no key needed. Free Apify plans get a limited free allowance.
- `openai` (ChatGPT) and `claude`: hosted key on paid Apify plans. On a free plan, pass your own key.
- `google_ai_overview`: no key, but it runs Apify's Google AI Overviews Scraper on the user's account and needs a plan that can start that scraper.
- `perplexity`: needs `perplexityApiKey`.

## How to run

1. If the user only wants to see the output format, or is testing a workflow, run with `"demoMode": true`.
2. Otherwise collect the brand, its domain, competitors and the buyer questions. If the user has no questions, pass `category` and leave `prompts` at the default.
3. Put all prompts in one `prompts` array so the audit is one run, not one run per prompt.
4. Keep `engines` on `["gemini"]` unless the user asks for other engines, and keep `repeats` at 1 unless they want answer stability.
5. Call the Actor tool with that input. If the run is still going, check it with `get-actor-run`.
6. Read the results (below) and summarize: mention rate, share of voice, average rank, competitors named instead, and the top cited domains.

## Example prompts

- "Does Gemini recommend Stripe or Adyen for 'best payment processor for a SaaS startup'? List the sites it cites."
- "Run an AI visibility audit for Acme (acme.com) against Globex and Initech with these 5 buyer questions, then show share of voice and the top cited domains."
- "Show me the sample output of the brand visibility tracker first." Input: `{"demoMode": true}`

Example input:

```json
{
  "brandName": "Acme",
  "brandDomain": "acme.com",
  "competitors": ["Globex|globex.com", "Initech|initech.com"],
  "prompts": [
    "best invoicing software for freelancers",
    "Acme vs Globex",
    "top alternatives to Globex for small agencies"
  ],
  "engines": ["gemini"],
  "repeats": 1,
  "country": "US",
  "includeSummaryReport": true
}
```

## Output

**Dataset check rows** (`recordType: "check"`), one per prompt x engine x repeat: `engine`, `model`, `country`, `prompt`, `brandName`, `brandDomain`, `keySource` (`hosted`, `byok`, `apify` or `demo`), `repeatIndex`, `totalRepeats`, `brandMentioned`, `brandMentionCount`, `brandPosition`, `brandPositionLabel`, `brandDomainCited`, `brandSentiment`, `competitorsMentioned`, `citations`, `visibilityScore` (0-100), `answerSnippet`, `rawAnswer` (only with `includeRawAnswers`), `isDemo`, `freeAllowance`.

**Status rows** (`recordType: "status"`) explain skipped or failed checks and are never charged. `status` is one of `error`, `skipped_no_api_key`, `skipped_engine_disabled`, `skipped_budget_limit`, `skipped_free_plan_limit`, `skipped_capacity_limit`, `summary_skipped_budget`, `info`, `fatal_error`.

**Summary** (`recordType: "summary"`, also in the key-value record `OUTPUT`): `totalChecks`, `enginesChecked`, `promptsChecked`, `repeats`, `promptsAlwaysMentioned`, `promptsSometimesMentioned`, `promptsNeverMentioned`, `overall` (`shareOfVoicePct`, `mentionRatePct`, `citationRatePct`, `averageRank`, `averageVisibilityScore`, `sentiment`), `byEngine`, `byPrompt`, `promptStability`, `headToHead`, `topCitedDomains`, `insights`. `OUTPUT` also holds `citationGaps`, `citationShare`, `diff` (from the second run on), `outreachTargets` and `alertStatus`.

**Files** in the run's key-value store: `AUDIT_REPORT.html` (client-ready report), `CITATION_GAPS.csv` (pages cited in answers that named a competitor but not the brand) and `OUTREACH_TARGETS.csv` (those pages ranked for outreach).

Read dataset rows with `get-dataset-items` and the dataset ID from the run. Read `OUTPUT` with `get-key-value-store-record`.

## Troubleshooting

- **Status row `skipped_no_api_key`**: the engine needs a key on this plan. Use `gemini`, or pass the engine's own key.
- **Status row `skipped_free_plan_limit`**: the limited free allowance is used up. Use your own key, a paid Apify plan, or `demoMode`.
- **Google AI Overview checks fail with a plan message**: the account cannot start the Overviews scraper. Use `gemini`.
- **Prompts with no AI Overview**: Google does not show one for every query. Those come back as status rows and are not charged.
- **`diff` is empty**: the first run of a brand, country and prompt set has nothing to compare with.
- **Results change between runs**: AI answers vary. Use `repeats` of 3 to 5 and read `promptStability`.
