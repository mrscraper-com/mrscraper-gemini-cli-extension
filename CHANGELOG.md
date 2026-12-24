# Changelog

## 0.2.0 - 2026-12-24

- Updated for MrScraper MCP server 0.8.0, which follows the MrScraper
  Standard Service Reference v1.3. The server's seven tools (`status`,
  `scrapeHtml`, `scrapeMarkdown`, `getScreenshot`, `scrapeBrand`,
  `scrapeJson`, `webSearch`) replace `scraperAPI`, `webSearch`, and `status`.
- Skills: identical to the MrScraper Antigravity 0.7.0 plugin. They list each
  tool's inputs with the v1.3 descriptions and defaults, add `tokenCap`, and
  describe web search instead of Google search. `mrscraper-serp` is now
  `mrscraper-web-search`.
- `GEMINI.md`: the seven tools with their v1.3 descriptions, routing for
  each page tool, which tools only read data, and which save every result to
  the MrScraper dashboard.
- Commands: `/mrscraper:fetch` picks the page tool that matches the request,
  `/mrscraper:search` lists the web search results, and
  `/mrscraper:status` reads the raw account status.
- Manifest: the server uses `url` with `type: "http"`, because Gemini CLI
  deprecated `httpUrl`.
- README: the seven tools, the `scrape:read` scope for all six scraping and
  search tools, and Gemini CLI's account requirements.

## 0.1.0 - 2026-10-16

- First release of the MrScraper extension for Gemini CLI.
- Hosted MCP server `https://mcp.mrscraper.com/mcp` (Streamable HTTP, OAuth 2.1
  with dynamic client registration) exposing `scraperAPI`, `webSearch`, and
  `status`.
- Skills: `mrscraper`, `mrscraper-fetch`, and `mrscraper-serp`.
- Commands: `/mrscraper:fetch`, `/mrscraper:search`, and `/mrscraper:status`.
- `GEMINI.md` context with tool routing guidance.
