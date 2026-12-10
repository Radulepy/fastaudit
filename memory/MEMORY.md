# Long-term Memory

This file stores important information that should persist across sessions.

## User Information

- **Hardware**: Mac Mini M4 with 24GB RAM
- **Workspace**: Uses a "place" folder at `/Users/radulepadatu/.nanobot/workspace/place/` for organizing multiple projects individually
- **Devices**: Proxmark3 Easy device connected to Mac Mini M4 (serial port driver/enumeration may be needed)

## Preferences

- Skills are installed from the rsc-harness repository (273 skills cloned to `skills/`)
- Prefers cloning skills from GitHub rather than installing one-by-one
- Communication style: casual, brief and concise responses, expert technical level

## Project Context

- **place workspace**: A dedicated folder structure where each project gets its own subfolder with isolated dependencies and configurations. See `/Users/radulepadatu/.nanobot/workspace/place/README.md` for usage instructions.
- **FastAudit project**: Cloned at `/Users/radulepadatu/.nanobot/workspace/fastaudit` with Next.js client and Express server repos. Blog automation runs weekly cron job (fastaudit-weekly-blog) every Monday 9:00 AM Europe/Berlin. Git configured as "Nano Bot" <radulepa@gmail.com>. Blog published at https://www.fastaudit.eu/blog/ with AI website audit tool guide (commit 28a61a7). Error logging system in place at `/Users/radulepadatu/.nanobot/workspace/fastaudit/logs/`. 15+ skills integrated into blog workflow: competitor-watch, market-research, customer-research, article-writing, seo-geo, accessibility, social-publisher, etc.
- **Blog research scope**: Covers both US and Europe companies/individuals/interests for visibility across EU and US markets.
- **Rider-Info project**: Medical emergency QR platform for adventure riders at `/Users/radulepadatu/.nanobot/workspace/rider-info`. B2C subscription model (39-59 RON/month), target markets Romania/EU/US, technical stack React+TypeScript+Vite client + PHP server, GDPR-compliant. Landing pages: rider-info.ro (Romanian) and rider-info.com (international). Server cloned at `/Users/radulepadatu/.nanobot/workspace/rider-id-server` with Node.js + Express REST API, TypeScript, MySQL database, JWT authentication, Stripe payments, Resend email notifications.
- **KronGarage project**: Private garage/self-storage rental facility in Brașov, Romania (Stupini/airport road area) with ~1,100 m² land target (~€95k), 24–28 units (~18–19.5 m² each), €150/month rent target, single-hall no-phasing constraint. Handwritten notes ingested covering alternative container-style concepts, cost breakdowns (CapEx/OpEx tables), competitor intelligence from Getra/Cristian/Stupini (350–700 RON pricing), add-on ideas (self-wash €10–15k, solar extraction fans, air duct dehumidification), vendor references (Imosteel, Frisomat, Mitifer, JD365.ro), and layout options (L-shape vs island).
- **KronGarage competitor research**: Weekly cron job (id: a9ca440c) runs competitor research on Brașov and Romania garage facilities with iMessage conclusion summary after each run.
- **Portfolio monitoring system**: Created at `/Users/radulepadatu/.nanobot/workspace/place/portfolio/` with holdings.json containing 36 assets (27 USD, 4 EUR, 5 RON). Stock price tracking skill installed from NousResearch/hermes-agent/optional-skills/finance/stocks. Daily research cron jobs: portfolio-morning-research at 10:00 AM CET and portfolio-evening-research at 8:00 PM Europe/Berlin. Research script at `place/portfolio/research_daily.py` analyzes all holdings for buy opportunities on dips (>5% down) and new tech/energy/AI investment candidates. Uses yfinance for Yahoo Finance price data and DuckDuckGo for web searches.
- **Portfolio research issues**: European tickers (IUSA, P911, VOW3, H2O, WINE) return 404 errors from Yahoo Finance; some web searches return 302 redirects when accessed via DuckDuckGo.

## Notification System

- **iMessage integration**: Outgoing iMessage notifications NOT functional - no macOS Messages API integration available in nanobot harness. Incoming iMessage works (phone → nanobot). Automated tasks currently deliver to `radulepa@gmail.com` via email instead of iMessage. User must choose alternative notification channel (email/Slack/Discord/Telegram) or install iMessage bridge app for outgoing messages.

- **Notification principle**: SMS notifications ONLY for meaningful alerts (>5% stock moves, actionable insights) to avoid notification spam. Routine updates and stable market conditions do not trigger SMS.

- **Portfolio research automation**: Sends SMS for buy/sell signals >5% and high volatility >8%. Morning (10 AM CET) and evening (8 PM Europe/Berlin) runs analyze 36 holdings (27 USD, 4 EUR, 5 RON). European tickers IUSA/P911/VOW3/H2O/WINE return 404 from Yahoo Finance; web searches for AI stocks/semiconductors/energy/housing return 302 redirects.

- **FastAudit blog automation**: Weekly cron job (fastaudit-weekly-blog) runs every Monday 9:00 AM Europe/Berlin. Sends tiny SMS "completed successfully" + blog URL link when publication completes.

- **KronGarage competitor research**: Weekly cron job (id: a9ca440c) sends iMessage summaries with actionable market insights after each run.

- **KronWeb email automation**: nano@kronweb.ro configured with IMAP/SMTP authentication (mail.kronweb.ro:993/465 SSL); spam score optimized with SPF, DMARC headers; DKIM pending; footer script `~/nanobot/email-footer.py` with branding; config at `~/.nanobot/config.json`

- **Romania Digital Clients research**: Daily automation (romania-daily-client-research, job ID: e3ac68a6) runs every day at 7:00 AM Europe/Berlin from `/Users/radulepadatu/.nanobot/workspace/place/romania-digital-clients/`; outputs `clients_YYYY-MM-DD.json`, `all_clients.json`, `research_summary.json`; uses DuckDuckGo for web searches; database includes 13 pre-populated Romanian tech companies with verified emails

- **FastAudit blog repository**: GitHub repo at https://github.com/Radulepy/fastaudit.git with Next.js client + Express server deployed on Vercel; navbar component properly rendered on all blog post pages

## Important Notes

*This file is automatically updated by nanobot when important information should be remembered.*

---

See [`memory/wiki/index.md`](wiki/index.md) for project-specific knowledge, decisions, and domain details.

## Recent Activity Log

- **2026-12-10 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance; web searches for AI stocks/semiconductors/energy/housing returned 302 redirects
- **2026-12-09 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance; web searches for AI stocks/semiconductors/energy/housing returned 302 redirects
- **2026-12-01 20:00 CET**: portfolio-evening-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance; web searches for AI stocks/semiconductors/energy/housing returned 302 redirects
- **2026-12-01 10:00 CET**: portfolio-morning-research executed; 36 holdings analyzed (27 USD, 4 EUR, 5 RON); European tickers IUSA/P911/VOW3/H2O/WINE returned 404 from Yahoo Finance; web searches for AI stocks/semiconductors/energy/housing returned 302 redirects
