# GDELT Global News & Brand Sentiment MCP Server

Search global GDELT 2.0 news and brand sentiment risk snapshots by keyword, country & tone.

- **Remote MCP Endpoint (Streamable HTTP):** `https://neverbreak--gdelt-news.apify.actor/mcp`
- **Apify Store Page (Batch + MCP):** https://apify.com/neverbreak/gdelt-news
- **Authentication:** `Authorization: Bearer <APIFY_TOKEN>` ([get a free Apify API token](https://console.apify.com/settings/integrations) with $5/month free credit)
- **Billing:** Pay-per-tool-call (zero charge on errors; no subscription)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http gdelt-news-mcp https://neverbreak--gdelt-news.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Cursor / VS Code / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "gdelt-news-mcp": {
      "url": "https://neverbreak--gdelt-news.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Available Tools

| Tool | Price / Call | Description |
|---|---:|---|
| `search_global_news` | $0.01 | Search global GDELT 2.0 15-minute news feeds by keyword, domain, language & theme |
| `brand_risk_snapshot` | $0.02 | Compute tone, sentiment & risk-signal breakdown for any brand or topic |
