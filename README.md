# Field Drifter Agent Skills

Checking whether AI answers mention your brand, turning a clip into a vertical Short, comparing Google and AI search volume, finding sites that link to competitors but not to you, or checking which sellers list a product below MAP on Google Shopping: each of these usually means a separate tool, an export and a spreadsheet.

These five skills let your AI agent do that work through the hosted Field Drifter Actors on Apify. The agent sends the input, waits for the run, and reads the results back as rows and summary records.

Each skill is a short `SKILL.md` that tells the agent which inputs to use, how to keep runs small while testing, and how to read the output. The Actors run in the cloud, so there is nothing to install or host on your side.

## The five skills

| Skill | Use it to | Apify Store | Official MCP Registry ID | MCP tool name |
|---|---|---|---|---|
| [ai-search-brand-visibility](skills/ai-search-brand-visibility/SKILL.md) | See whether ChatGPT, Gemini, Claude, Google AI Overviews or Perplexity mention a brand, with rank, share of voice and citation gaps | [AI Brand Visibility Tracker](https://apify.com/field_drifter/ai-search-brand-visibility-tracker) | `io.github.field-drifter/ai-search-brand-visibility-tracker` | `field_drifter--ai-search-brand-visibility-tracker` |
| [cloud-ffmpeg-video-pipeline](skills/cloud-ffmpeg-video-pipeline/SKILL.md) | Make vertical 9:16 video, burn in captions, add a watermark, join or trim clips, extract audio, thumbnails or GIFs | [Cloud FFmpeg Video Converter](https://apify.com/field_drifter/cloud-ffmpeg-video-pipeline) | `io.github.field-drifter/cloud-ffmpeg-video-pipeline` | `field_drifter--cloud-ffmpeg-video-pipeline` |
| [google-ai-keyword-search-volume](skills/google-ai-keyword-search-volume/SKILL.md) | Get Google search volume and AI search volume side by side, with CPC, trends and a GEO opportunity score | [Google Keyword Planner & AI Search Volume](https://apify.com/field_drifter/google-ai-keyword-search-volume) | `io.github.field-drifter/google-ai-keyword-search-volume` | `field_drifter--google-ai-keyword-search-volume` |
| [competitor-backlink-gap](skills/competitor-backlink-gap/SKILL.md) | Find referring domains that link to every competitor you list but not to your site, spam-filtered and scored for outreach | [Backlink Checker & Competitor Link Gap](https://apify.com/field_drifter/competitor-backlink-gap-api) | `io.github.field-drifter/competitor-backlink-gap-api` | `field_drifter--competitor-backlink-gap-api` |
| [google-shopping-price-seller-monitor](skills/google-shopping-price-seller-monitor/SKILL.md) | Check Google Shopping prices and sellers for a product, flag offers below MAP and sellers outside an approved list, and see price or seller changes since the last run | [Google Shopping Scraper: Price, Sellers & MAP Monitor](https://apify.com/field_drifter/google-shopping-price-seller-monitor) | `io.github.field-drifter/google-shopping-price-seller-monitor` | `field_drifter--google-shopping-price-seller-monitor` |

## 1. Connect the MCP server

The skills call the Actors through the hosted Apify MCP server. Each URL below loads one Actor as its own tool, plus the helper tools that read run results (`get-dataset-items`, `get-key-value-store-record`, `get-actor-run`, `abort-actor-run`).

Running an Actor needs an Apify account. You can sign in with OAuth on first use, or pass an Apify API token as `Authorization: Bearer YOUR_APIFY_TOKEN`. Keep the token in your client config, not in chat.

To load all five Actors in one server, use this URL:

```text
https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker,field_drifter/cloud-ffmpeg-video-pipeline,field_drifter/google-ai-keyword-search-volume,field_drifter/competitor-backlink-gap-api,field_drifter/google-shopping-price-seller-monitor
```

### Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "field-drifter": {
      "url": "https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker,field_drifter/cloud-ffmpeg-video-pipeline,field_drifter/google-ai-keyword-search-volume,field_drifter/competitor-backlink-gap-api,field_drifter/google-shopping-price-seller-monitor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

VS Code uses the `servers` key and needs `"type": "http"`.

```json
{
  "servers": {
    "field-drifter": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker,field_drifter/cloud-ffmpeg-video-pipeline,field_drifter/google-ai-keyword-search-volume,field_drifter/competitor-backlink-gap-api,field_drifter/google-shopping-price-seller-monitor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Claude Code

Claude Code also needs `"type": "http"` on a URL entry. Add it to `.mcp.json`, or run:

```bash
claude mcp add field-drifter "https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker,field_drifter/cloud-ffmpeg-video-pipeline,field_drifter/google-ai-keyword-search-volume,field_drifter/competitor-backlink-gap-api,field_drifter/google-shopping-price-seller-monitor" -t http
```

```json
{
  "mcpServers": {
    "field-drifter": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker,field_drifter/cloud-ffmpeg-video-pipeline,field_drifter/google-ai-keyword-search-volume,field_drifter/competitor-backlink-gap-api,field_drifter/google-shopping-price-seller-monitor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

Claude Desktop's config file starts local (stdio) servers, so remote servers go through the `mcp-remote` bridge, as in Apify's own setup guide. You can also add the same URL as a custom connector in Settings.

```json
{
  "mcpServers": {
    "field-drifter": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker,field_drifter/cloud-ffmpeg-video-pipeline,field_drifter/google-ai-keyword-search-volume,field_drifter/competitor-backlink-gap-api,field_drifter/google-shopping-price-seller-monitor",
        "--header",
        "Authorization:${APIFY_AUTH_HEADER}"
      ],
      "env": {
        "APIFY_AUTH_HEADER": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

The header has no space after the colon because `mcp-remote` splits the argument there. Leave out the `--header` and `env` lines to sign in with OAuth instead.

### Windsurf (`mcp_config.json`)

Windsurf reads remote servers from `serverUrl` (or `url`).

```json
{
  "mcpServers": {
    "field-drifter": {
      "serverUrl": "https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker,field_drifter/cloud-ffmpeg-video-pipeline,field_drifter/google-ai-keyword-search-volume,field_drifter/competitor-backlink-gap-api,field_drifter/google-shopping-price-seller-monitor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Codex (`~/.codex/config.toml`)

With only the URL, Codex signs in with OAuth (`codex mcp login field-drifter`). To use a token instead, set the `APIFY_TOKEN` environment variable and add `bearer_token_env_var`.

```toml
[mcp_servers.field-drifter]
url = "https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker,field_drifter/cloud-ffmpeg-video-pipeline,field_drifter/google-ai-keyword-search-volume,field_drifter/competitor-backlink-gap-api,field_drifter/google-shopping-price-seller-monitor"
bearer_token_env_var = "APIFY_TOKEN"
```

One Actor per server works the same way. For example, for the backlink gap Actor only:

```toml
[mcp_servers.competitor-backlink-gap]
url = "https://mcp.apify.com?tools=field_drifter/competitor-backlink-gap-api"
bearer_token_env_var = "APIFY_TOKEN"
```

## 2. Install the skills

With the [skills CLI](https://github.com/vercel-labs/skills), which installs into Claude Code, Codex, Cursor, Windsurf and other agents:

```bash
npx skills add field-drifter/agent-skills
```

Or copy the folders yourself. Each skill is one folder with a `SKILL.md` inside:

| Agent | Project folder | Personal folder |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.agents/skills/` or `~/.cursor/skills/` |
| GitHub Copilot | `.github/skills/`, `.claude/skills/` or `.agents/skills/` | `~/.copilot/skills/` or `~/.agents/skills/` |

```bash
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
```

Run the copy from the root of this repository.

For Claude.ai, zip one skill folder (the folder itself at the top level of the zip) and upload it under Skills.

## Cost and sample runs

Runs are billed per event by Apify. Current prices are on each Store page. The brand visibility, keyword, backlink and Google Shopping skills each have a sample run (`demoMode` or `sampleMode`) so you can check the output fields before a live run. For the brand visibility skill, demo checks are not charged, but Apify's $0.005 start fee still applies to the run. Cloud FFmpeg has no sample mode: a run with empty input processes a short sample clip and is charged as a normal run. Free Apify plans get a limited free allowance or sample output, depending on the Actor; the skill files say which.

## Help

If a run fails or a field looks wrong, open an issue in this repository with the Actor name, the input you sent (without API keys) and the run ID.

## License

[MIT](LICENSE)
