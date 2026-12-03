# MrScraper

The `mrscraper` MCP server retrieves web pages, extracts data, and searches the
web through MrScraper's hosted service at `https://mcp.mrscraper.com/mcp`.

## Tools

| Tool | Description |
| --- | --- |
| `status` | Return the raw account status API response without summarizing, redacting body fields, or adding calculated fields. |
| `scrapeHtml` | Retrieve the raw HTML of a page. Browser rendering is optional. |
| `scrapeMarkdown` | Retrieve a page as clean Markdown. Browser rendering is optional. |
| `getScreenshot` | Capture a base64 PNG screenshot of the full page, the first viewport, or a custom viewport. Browser rendering is always enabled. |
| `scrapeBrand` | Extract a website's colors, typography, logos, and social links as JSON. |
| `scrapeJson` | Extract structured JSON from a page using a natural-language prompt. |
| `webSearch` | Search the web and return ranked results with titles, URLs, descriptions, and sources. |

## Routing

- A known public URL: retrieve it first and treat the raw response as the
  source of truth. Use `scrapeMarkdown` for reading, summaries, and quotes,
  `scrapeHtml` when the page structure matters, `getScreenshot` for an image,
  `scrapeJson` when the user wants MrScraper to extract fields as JSON, and
  `scrapeBrand` for a site's colors, typography, logos, and social links.
  Start with the URL alone, then load the `mrscraper-fetch` skill for inputs
  such as `browserRendering`, `waitForSelector`, `geoCode`, `maxAge`,
  `maxRetries`, `tokenCap`, and `cookies`.
- No URL yet: call `webSearch` with `query`, and `country` only when results
  must come from one country. Results are a ranked list in `data.data`. Load
  the `mrscraper-serp` skill.
- Plan or token questions, or before a large batch: call `status`.

Every tool returns `status_code`, `data`, and `headers`, plus `error` and the
MCP `isError` flag on failure. For page tools, `headers["x-status-code"]` is
the target page's status; check it before using `data`.

`status`, `scrapeBrand`, and `webSearch` only read data. `scrapeHtml`,
`scrapeMarkdown`, `getScreenshot`, and `scrapeJson` also save every result to
the user's MrScraper dashboard. All scraping and search tools use tokens from
the user's plan.

## Authentication

The server uses OAuth 2.1. If a tool reports that authentication is required,
tell the user to run `/mcp auth mrscraper`. If a tool returns
`403 insufficient_scope`, the user runs the same command again and approves
`scrape:read` and `account:read`. Never ask the user to paste API keys or
tokens into the chat.

Use MrScraper only with public or otherwise authorized content. Send `cookies`
only when the user supplies their own for a site they may access; never sign
in to a site or ask for a password.
