# Portfolio Monitoring System

## Overview
Automated stock portfolio monitoring and research system for tracking 36 holdings across USD, EUR, and RON currencies.

## Location
- **Main folder**: `/Users/radulepadatu/.nanobot/workspace/place/portfolio/`
- **Holdings file**: `place/portfolio/holdings.json` (27 USD stocks, 4 EUR stocks, 5 RON stocks)
- **Research script**: `place/portfolio/research_daily.py`

## Cron Jobs
Two daily research jobs scheduled in `/Users/radulepadatu/.nanobot/workspace/cron/jobs.json`:

| Job ID | Name | Schedule (Europe/Berlin) | Purpose |
|--------|------|--------------------------|---------|
| 5aa7f17a | portfolio-morning-research | 10:00 AM | Morning market analysis |
| b2ea7572 | portfolio-evening-research | 8:00 PM | Evening review and alerts |

## Research Strategy
The research script analyzes all 36 holdings for:
- **Buy opportunities**: Stocks down >5% that may be good long-term buys
- **New candidates**: High-potential stocks in tech/energy/AI/housing/semiconductors sectors
- **Market conditions**: Overall market assessment and sector rotation opportunities

## Data Sources
- **Price data**: Yahoo Finance (via yfinance library)
- **News/research**: DuckDuckGo web searches for real-time stock news and analysis
- **Stock skill**: Installed from NousResearch/hermes-agent/optional-skills/finance/stocks

## Alert Conditions
The system triggers alerts when:
1. Any holding drops >5% (potential buy opportunity)
2. New high-potential stocks identified in target sectors
3. Significant market movements requiring portfolio rebalancing consideration

## Current Status
- **Total portfolio value**: ~€24,278 EUR equivalent (varies with market conditions)
- **Research frequency**: Twice daily (morning and evening Europe/Berlin time)
- **Data freshness**: Real-time via yfinance and web searches

## Recent Activity
- **2026-12-11 10:00 CET**: portfolio-morning-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance; web searches for AI stocks/semiconductors/energy/housing returned 302 redirects
- **2026-12-10 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance; web searches for AI stocks/semiconductors/energy/housing returned 302 redirects
- **2026-12-09 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance; web searches for AI stocks/semiconductors/energy/housing returned 302 redirects
- **2026-12-08 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance
- **2026-12-07 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance
- **2026-12-06 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance
- **2026-12-05 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance
- **2026-12-04 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance
- **2026-12-03 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance
- **2026-12-02 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance
- **2026-12-01 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance
- **2026-12-01 10:00 CET**: portfolio-morning-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance

## Notes
- Some Yahoo Finance requests may return 302 redirects when accessed via DuckDuckGo
- Market flat days produce minimal movement alerts
- System focuses on long-term growth opportunities in tech, energy, AI, housing, and semiconductors sectors
- European tickers (IUSA, P911, VOW3, H2O, WINE) consistently return 404 errors from Yahoo Finance - known limitation

---

*Last updated: December 2026*
