# SEC EDGAR Financials, XBRL & Insider Trading MCP

Audited SEC EDGAR XBRL financials, Form 4 insider trades & EFTS search via Streamable HTTP.

- **Remote MCP Endpoint (Streamable HTTP):** `https://neverbreak--sec-financials-mcp-server.apify.actor/mcp`
- **Apify Store Page (Batch + MCP):** https://apify.com/neverbreak/sec-financials-mcp-server
- **Authentication:** `Authorization: Bearer <APIFY_TOKEN>` ([get a free Apify API token](https://console.apify.com/settings/integrations) with $5/month free credit)
- **Billing:** Pay-per-tool-call (zero charge on errors; no subscription)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http sec-financials-mcp-server https://neverbreak--sec-financials-mcp-server.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Cursor / VS Code / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "sec-financials-mcp-server": {
      "url": "https://neverbreak--sec-financials-mcp-server.apify.actor/mcp",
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
| `resolve_company` | $0.005 | Resolve ticker or company name to official SEC CIK, SIC, and metadata |
| `search_sec_filings_fulltext` | $0.015 | Full-text search across SEC EDGAR filings via EFTS |
| `get_financial_statements` | $0.02 | Audited US-GAAP revenue, net income, balance sheet & cash flow from XBRL |
| `get_insider_trades` | $0.02 | Parsed Form 4 insider buys/sells with executive names, shares & prices |
| `company_fundamental_dossier` | $0.05 | Complete due-diligence dossier combining financials, filings & insider activity |
