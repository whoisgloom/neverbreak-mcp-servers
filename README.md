# NeverBreak Data — Remote MCP Servers

Production-grade remote **Model Context Protocol (MCP)** servers over **Streamable HTTP** (`/mcp`), hosted on Apify Standby infrastructure. No local install, no third-party API keys, zero charge on errors, pay-per-call pricing (works with Apify's free $5/month developer credits).

## Remote MCP Servers

| Server | Streamable HTTP Endpoint | Tools | Store Page |
|---|---|---:|---|
| [SEC EDGAR Financials, XBRL & Insider Trading MCP](servers/sec-financials-mcp-server/README.md) | `https://neverbreak--sec-financials-mcp-server.apify.actor/mcp` | 5 tools | [Apify Store](https://apify.com/neverbreak/sec-financials-mcp-server) |
| [Domain, Tech Stack, DNS Security & WHOIS/RDAP MCP](servers/domain-tech-intel-mcp-server/README.md) | `https://neverbreak--domain-tech-intel-mcp-server.apify.actor/mcp` | 5 tools | [Apify Store](https://apify.com/neverbreak/domain-tech-intel-mcp-server) |
| [SEC EDGAR Filings Scraper & MCP Server](servers/sec-edgar-filings-mcp/README.md) | `https://neverbreak--sec-edgar-filings.apify.actor/mcp` | 3 tools | [Apify Store](https://apify.com/neverbreak/sec-edgar-filings) |
| [ATS Jobs Scraper & MCP (Greenhouse, Lever, Ashby)](servers/ats-jobs-mcp/README.md) | `https://neverbreak--ats-jobs-scraper.apify.actor/mcp` | 2 tools | [Apify Store](https://apify.com/neverbreak/ats-jobs-scraper) |
| [GDELT Global News & Brand Sentiment MCP Server](servers/gdelt-news-mcp/README.md) | `https://neverbreak--gdelt-news.apify.actor/mcp` | 2 tools | [Apify Store](https://apify.com/neverbreak/gdelt-news) |

## Quick Setup

All 5 servers use standard **Streamable HTTP** (`POST /mcp`) with an Apify Bearer token (`Authorization: Bearer <APIFY_TOKEN>`).

### Claude Code
```bash
claude mcp add --transport http sec-financials \
  https://neverbreak--sec-financials-mcp-server.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Cursor / VS Code / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "sec-financials": {
      "url": "https://neverbreak--sec-financials-mcp-server.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "domain-tech-intel": {
      "url": "https://neverbreak--domain-tech-intel-mcp-server.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "ats-jobs": {
      "url": "https://neverbreak--ats-jobs-scraper.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "sec-edgar-filings": {
      "url": "https://neverbreak--sec-edgar-filings.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "gdelt-news": {
      "url": "https://neverbreak--gdelt-news.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

## Server Details & Tool Catalog

- **[SEC EDGAR Financials, XBRL & Insider Trading MCP](servers/sec-financials-mcp-server/README.md)** — Audited US-GAAP XBRL financials, parsed Form 4 insider buys/sells, EFTS full-text search, and full fundamental dossiers.
- **[Domain, Tech Stack, DNS Security & WHOIS/RDAP MCP](servers/domain-tech-intel-mcp-server/README.md)** — Authoritative IANA RDAP/WHOIS, Cloudflare DoH DNS + SPF/DKIM/DMARC grading, live TLS & security headers, and 50+ tech stack + `llms.txt` detection.
- **[SEC EDGAR Filings Scraper & MCP](servers/sec-edgar-filings-mcp/README.md)** — 10-K, 10-Q, 8-K, Form 4, S-1, and 13F filings by ticker, CIK, or live daily stream.
- **[ATS Jobs Scraper & MCP](servers/ats-jobs-mcp/README.md)** — Detect Greenhouse, Lever, Ashby, and Workday boards from any domain and search live open roles with salaries and remote tags.
- **[GDELT Global News & Brand Sentiment MCP](servers/gdelt-news-mcp/README.md)** — Search global GDELT 2.0 15-minute news feeds and run brand sentiment risk snapshots.

## Official MCP Registry

All 5 servers are registered in the [Official Model Context Protocol Registry](https://registry.modelcontextprotocol.io) under `io.github.whoisgloom/*` via the `server.json` manifests in [`servers/`](servers/).

More data feeds & batch scrapers: **[apify.com/neverbreak](https://apify.com/neverbreak)**.
