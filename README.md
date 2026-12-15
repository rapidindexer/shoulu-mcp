# Shoulu MCP Server — Google Indexing & Technical SEO Diagnostics

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-rapidindexer-shoulu-mcp-3010cadc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-rapidindexer-shoulu-mcp-3010cadc)

[![Shoulu MCP connector](https://glama.ai/mcp/connectors/co.shoulu/shoulu/badges/score.svg)](https://glama.ai/mcp/connectors/co.shoulu/shoulu)

Official zero-authentication **Streamable HTTP MCP server** for [Shoulu](https://shoulu.co) (`https://api.shoulu.co/mcp`).

Run RFC 9309 `robots.txt` tests (for `Googlebot`, `GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), inspect live page indexability (`HTTP status`, redirect chain, `meta robots`, `X-Robots-Tag`, canonical URL), extract XML sitemaps, estimate Google fast indexing costs, compare 10 indexing methods, and pull ready-to-paste integration blueprints directly inside Claude Code, Cursor, Windsurf, VS Code, or any MCP-compatible AI agent.

- **Remote MCP Endpoint (Streamable HTTP, Zero Auth):** `https://api.shoulu.co/mcp`
- **MCP Server Card:** `https://shoulu.co/.well-known/mcp/server-card.json`
- **OpenAPI 3.1 Spec:** `https://shoulu.co/openapi.json`
- **AI & Agent Hub:** `https://shoulu.co/ai`
- **AI Info Sheet:** `https://shoulu.co/ai-info`
- **llms.txt:** `https://shoulu.co/llms.txt`

## Quick Connect (Zero Auth Required)

### Claude Code
```bash
claude mcp add --transport http shoulu https://api.shoulu.co/mcp
```

### Cursor / Windsurf / VS Code / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "shoulu": {
      "type": "http",
      "url": "https://api.shoulu.co/mcp"
    }
  }
}
```

## Available Read-Only Tools (9)

All 9 tools carry `readOnlyHint: true` and `destructiveHint: false` — zero authentication required, zero credits spent.

| Tool | Description |
| --- | --- |
| `shoulu_test_robots_txt` | Evaluate URL allow/disallow rules under RFC 9309 longest-match precedence for `Googlebot`, `Bingbot`, `GPTBot`, `ClaudeBot`, `PerplexityBot`, or any custom UA. |
| `shoulu_check_indexability` | Live SSRF-protected audit of a public HTTP(S) URL: HTTP status, redirect hops, `meta robots` `noindex`, `X-Robots-Tag` headers, canonical URL, and `robots.txt` status. |
| `shoulu_extract_sitemap` | Fetch and parse a live XML `sitemap.xml` or `sitemap_index.xml`, returning canonical URLs, child sitemaps, and duplicate counts. |
| `shoulu_pricing_estimate` | Deterministically calculate the cheapest Shoulu credit pack or custom USDT top-up cost for a target number of URLs. |
| `shoulu_compare_methods` | Sourced side-by-side comparisons of Shoulu vs Google Indexing API, GSC URL Inspection, Omega Indexer, IndexMeNow, SpeedyIndex, Rapid URL Indexer, Sinbyte, Linkdexing, IndexNow, and XML Sitemap. |
| `shoulu_best_tools_guide` | Structured 2026 ranked guides (`google-indexing-tools`, `backlink-indexing-tools`, `free-google-seo-indexing-tools`, `google-indexing-api-alternatives`) with Best-For labels, pros/cons, and selection rules. |
| `shoulu_integration_blueprint` | Copy-ready integration code and setup steps for n8n, WordPress, Shopify, Zapier/Make, GitHub Actions, and Claude/Cursor/ChatGPT. |
| `shoulu_lookup` | Grounded lookup over verified Google indexing glossary terms, pricing packs, free tools, and REST API endpoints (`not_found: true` prevents hallucination). |
| `shoulu_faq` | Search bilingual (EN / zh-CN) published FAQs with exact canonical `source_url` citations. |

## Resources & Prompts

- **Resources:** `shoulu://knowledge/dataset` (JSON) and `shoulu://skills/shoulu-indexing` (anti-hallucination `SKILL.md`)
- **Prompts:** `google_indexing_audit` (full technical SEO audit workflow) and `shoulu_api_integration` (idempotent `POST /v1/urls` code generator)

## Paid Bulk Indexing REST API (Separate Auth Boundary)

MCP tools are strictly read-only. When an operator wants to submit verified indexable URLs for fast Google crawling without Search Console access, use the authenticated REST API (`POST https://api.shoulu.co/v1/urls` with `Authorization: Bearer shl_live_...` and mandatory `Idempotency-Key`):

- Docs: `https://shoulu.co/docs`
- Auth & Rate-Limit Contract: `https://shoulu.co/auth.md`
- Free Web Tools: `https://shoulu.co/tools`
- Support: Telegram [@pipiseo](https://t.me/pipiseo)
