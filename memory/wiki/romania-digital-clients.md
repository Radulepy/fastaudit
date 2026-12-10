# Romania Digital Clients Research

## Overview

Daily automation that researches Romanian digital services companies across multiple sectors, outputting structured JSON files with verified contact information.

## Location

- **Workspace**: `/Users/radulepadatu/.nanobot/workspace/place/romania-digital-clients/`
- **Cron Job ID**: `e3ac68a6`
- **Schedule**: Every day at 7:00 AM Europe/Berlin

## Research Scope

### Sectors Covered

The automation researches companies across these sectors:

1. Website development
2. SEO services
3. Mobile app development
4. E-commerce solutions
5. Social media management
6. IT consulting
7. Marketing agencies
8. Web design
9. App development
10. Cloud services
11. Cybersecurity
12. Data analytics
13. Digital transformation

### Target Profile

- **Focus**: Medium-to-small Romanian B2B clients needing IT services
- **Exclusions**: Big corps like Lidl, Carrefour, P&G
- **Priority Targets**: Businesses with outdated websites (e.g., Voltex.voltex.ro) and those needing digital transformation/automation

### Database Approach

Due to DuckDuckGo rate limiting and Romanian query limitations, the system uses a pre-populated database of 13 Romanian tech companies with verified emails:
- Local agencies
- International firms operating in Romania
- All entries have verified email addresses

## Output Files

After each run, the following files are generated:

- `clients_YYYY-MM-DD.json` — Daily client list for that date
- `all_clients.json` — Cumulative database of all researched clients
- `research_summary.json` — Summary of research findings

## Technical Details

### Search Library

Uses `duckduckgo-search` library (replaced from `ddgs` due to SSL incompatibility with LibreSSL 2.8.3 on macOS).

### Rate Limiting

DuckDuckGo imposes rate limits, causing delays during research sessions (~10+ minutes for full scan across 7 categories × 6 cities).

## When to Consult

- Working on Romania digital client outreach campaigns
- Reviewing daily research outputs
- Adding new companies to the pre-populated database
- Debugging research automation issues
- Planning targeted email outreach to Romanian businesses

---

*See [`memory/wiki/index.md`](index.md) for the full wiki index.*
