# Domain, Tech Stack, DNS Security & WHOIS/RDAP MCP

Zero-key domain intelligence: RDAP/WHOIS, DNS/SPF/DMARC audits, TLS headers & 50+ tech stack.

- **Remote MCP Endpoint (Streamable HTTP):** `https://neverbreak--domain-tech-intel-mcp-server.apify.actor/mcp`
- **Apify Store Page (Batch + MCP):** https://apify.com/neverbreak/domain-tech-intel-mcp-server
- **Authentication:** `Authorization: Bearer <APIFY_TOKEN>` ([get a free Apify API token](https://console.apify.com/settings/integrations) with $5/month free credit)
- **Billing:** Pay-per-tool-call (zero charge on errors; no subscription)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http domain-tech-intel-mcp-server https://neverbreak--domain-tech-intel-mcp-server.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Cursor / VS Code / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "domain-tech-intel-mcp-server": {
      "url": "https://neverbreak--domain-tech-intel-mcp-server.apify.actor/mcp",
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
| `lookup_rdap_whois` | $0.005 | Authoritative IANA RDAP/WHOIS registrar, dates, and status lookup |
| `audit_dns_and_email_security` | $0.005 | Cloudflare DoH DNS records + SPF, DKIM & DMARC email security grading |
| `inspect_tls_and_security_headers` | $0.01 | Live TLS certificate chain, expiry & HTTP security headers audit |
| `detect_tech_stack` | $0.015 | Fingerprint 50+ frameworks, CDNs, analytics, robots.txt & llms.txt |
| `full_domain_dossier` | $0.035 | All-in-one domain intelligence, security posture & tech stack dossier |
