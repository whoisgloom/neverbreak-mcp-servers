# SEC EDGAR Filings Scraper & MCP Server

Official SEC EDGAR 10-K, 10-Q, 8-K, Form 4 & 13F filings by ticker, CIK or form via MCP.

- **Remote MCP Endpoint (Streamable HTTP):** `https://neverbreak--sec-edgar-filings.apify.actor/mcp`
- **Apify Store Page (Batch + MCP):** https://apify.com/neverbreak/sec-edgar-filings
- **Authentication:** `Authorization: Bearer <APIFY_TOKEN>` ([get a free Apify API token](https://console.apify.com/settings/integrations) with $5/month free credit)
- **Billing:** Pay-per-tool-call (zero charge on errors; no subscription)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http sec-edgar-filings-mcp https://neverbreak--sec-edgar-filings.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Cursor / VS Code / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "sec-edgar-filings-mcp": {
      "url": "https://neverbreak--sec-edgar-filings.apify.actor/mcp",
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
| `resolve_company_cik` | $0.005 | Resolve stock tickers or company names to zero-padded SEC CIKs |
| `search_sec_filings` | $0.01 | Query company filings (10-K, 10-Q, 8-K, Form 4, S-1, 13F) by date & form |
| `get_latest_sec_filings` | $0.01 | Fetch the latest SEC EDGAR filings stream across public companies |
