# Web Search API - Bing Results & Page Text for AI

> **This repository holds usage examples only.** The scraper itself runs on Apify:
> **[https://apify.com/sumitr_mardy/web-search-api](https://apify.com/sumitr_mardy/web-search-api)** (no install, no server, pay per result).
>
> Examples here: [Python](examples/run.py) · [Node.js](examples/run.mjs) · [cURL](examples/run.sh) · [input.json](examples/input.json)

A simple search API for AI agents, RAG pipelines and SEO checks: send queries, get **organic results from Bing or DuckDuckGo** (title, URL, domain, snippet, date) and, if you want, the **readable text of every result page** ready to feed into an LLM.

**$1 per 1,000 searches, page text $0.50 per 1,000 pages.** Queries with no results and pages that fail to load are free. No API key, no proxy, no browser.

## What you get

One row per result:

| Field | Example |
|---|---|
| `query`, `position`, `engine` | "best coffee maker 2026", 1, bing |
| `title`, `url`, `domain` | The 9 Best Coffee Makers of 2026, https://www.nytimes.com/wirecutter/..., nytimes.com |
| `snippet`, `date` | "Over the years, we've tried nearly every method...", Mar 20, 2026 |
| `content` | page text: `# Title`, meta description, headings as `##`, lists as `- `, without menus, scripts and footers |
| `contentStatus`, `contentLength` | `ok`, `empty`, `not_html`, `http_403`, ...; full length before the cut |
| `status`, `scrapedAt` | `ok` or `no_results` |

URLs are the real destinations: Bing's click-tracking redirect and tracking ids are removed.

## How to use it

- **Queries**: one per line. Search operators work: `site:github.com web scraper`, `"exact phrase"`, `-exclude`.
- **Search engine**: Bing (default), DuckDuckGo, or **Both engines** merged without duplicates (about 10-14 unique results per query).
- **Results per query**: up to 10 per engine (each engine serves its first results page), up to 20 with both.
- **Fetch page text**: opens every result and returns its text in `content`, cut at *Max characters*.
- **Market**: `en-US`, `en-GB`, `de-DE`, `fr-FR`, ...

## Pricing

Pay per event, cheaper on higher Apify plans:

| Event | Price |
|---|---|
| `search` | $0.001 per query that returned results ($1 per 1,000) |
| `page-content` | $0.0005 per result page whose text was returned ($0.50 per 1,000) |

Apify adds its standard tiny start event per run.

## Status, measured

| | |
|---|---|
| 20 queries on Bing | 20/20 with results, 7-16 per query |
| 5 queries, both engines, page text | 57 unique results, 48 page texts, 22 s |
| Pages that refuse plain requests | a few large publishers answer 403 (reported in `contentStatus`, not billed) |

## Honest limits

- **First results page only** (about 10 per engine). Neither engine pages further for a client without browsing history.
- **No JavaScript rendering.** Sites that build their text in the browser return little or no `content`.
- Bing and DuckDuckGo results differ from Google's.
- Use the results in line with each site's terms and the laws that apply to you.


<!-- seo:start -->
## What can you do with a web search API?

- Give an AI agent live web search with page text
- Track keyword rankings on Bing
- Collect URLs for research and lead generation

## How to get web search results through an API

1. Open the actor and click **Try for free** (an Apify account is free, no card needed).
2. Fill in **Search queries**.
3. Click **Start** and wait for the run to finish.
4. Download the results as JSON, CSV, Excel or HTML, or get them through the API, Zapier, Make, n8n or MCP.

## How much does the web search API cost?

It costs **$1 per 1,000 searches** on the free plan, less on paid Apify plans, and failed inputs cost nothing. Apify's free plan includes $5 of monthly credit, which covers about **5,000 searches** every month.

## Is it legal to scrape search results?

This actor only reads publicly available data and does not log in. Scraping public data is generally lawful, but results can include personal data protected by GDPR, CCPA and similar laws, and each website has its own terms. Use the data for legitimate purposes and ask a lawyer if you are unsure.

## Related scrapers

- [Website to Markdown](https://apify.com/sumitr_mardy/website-to-markdown)
- [Google News Scraper](https://apify.com/sumitr_mardy/google-news-scraper)

<!-- seo:end -->

## Use it from AI agents (MCP)

Hosted, with OAuth sign-in (Claude, Cursor, VS Code and others):

```json
{
    "mcpServers": {
        "web-search": {
            "url": "https://mcp.apify.com/?tools=sumitr_mardy/web-search-api"
        }
    }
}
```

With an API token instead of OAuth:

```json
{
    "mcpServers": {
        "web-search": {
            "url": "https://mcp.apify.com/?tools=sumitr_mardy/web-search-api",
            "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
        }
    }
}
```

Local stdio:

```json
{
    "mcpServers": {
        "web-search": {
            "command": "npx",
            "args": ["-y", "@apify/actors-mcp-server", "--actors", "sumitr_mardy/web-search-api"],
            "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN" }
        }
    }
}
```

Tip for agents: use `maxResults: 5` and `fetchContent: true` with `maxContentChars: 4000` to get grounded context in one call.

## Run it from code

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("sumitr_mardy/web-search-api").call(run_input={
    "queries": ["what is retrieval augmented generation"],
    "maxResults": 5,
    "fetchContent": True,
    "maxContentChars": 4000,
})
for r in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(r["position"], r["title"], r["url"])
    print(r["content"][:300])
```

cURL (waits for the run and returns the rows):

```bash
curl -X POST "https://api.apify.com/v2/acts/sumitr_mardy~web-search-api/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries":["best vpn 2026"],"maxResults":10}'
```

## Node.js

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("sumitr_mardy/web-search-api").call({
  "queries": [
    "best coffee maker 2026"
  ]
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## FAQ

**Why not Google?** Google requires a browser for its results; Bing and DuckDuckGo answer plain requests, which keeps this fast and cheap.

**Can I check my site's ranking?** Yes: search your keyword and look for your `domain` and its `position`.
