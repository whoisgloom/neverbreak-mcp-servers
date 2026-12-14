# ATS Jobs Scraper & MCP (Greenhouse, Lever, Ashby)

Detect company ATS boards and search live open jobs on Greenhouse, Lever, Ashby & Workday.

- **Remote MCP Endpoint (Streamable HTTP):** `https://neverbreak--ats-jobs-scraper.apify.actor/mcp`
- **Apify Store Page (Batch + MCP):** https://apify.com/neverbreak/ats-jobs-scraper
- **Authentication:** `Authorization: Bearer <APIFY_TOKEN>` ([get a free Apify API token](https://console.apify.com/settings/integrations) with $5/month free credit)
- **Billing:** Pay-per-tool-call (zero charge on errors; no subscription)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http ats-jobs-mcp https://neverbreak--ats-jobs-scraper.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Cursor / VS Code / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "ats-jobs-mcp": {
      "url": "https://neverbreak--ats-jobs-scraper.apify.actor/mcp",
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
| `detect_company_ats` | $0.005 | Auto-detect Greenhouse, Lever, Ashby or Workday career boards from any domain |
| `search_company_jobs` | $0.015 | Search live open roles with title, team, location, remote tag, salary & apply link |
