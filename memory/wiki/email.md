# KronWeb Email Automation

## Overview
Professional email automation system for nano@kronweb.ro with optimized deliverability and branding.

## Configuration
- **Email Address**: nano@kronweb.ro
- **Server**: mail.kronweb.ro:993/465 SSL (IMAP/SMTP authentication)
- **Config File**: `~/.nanobot/config.json`

## Deliverability Setup
- **SPF**: Configured and optimized
- **DMARC**: Headers configured
- **DKIM**: Pending from hosting provider
- **Date/Message-ID headers**: Included for perfect spam score

## Email Rules
- **NO ICONS** in email body (strict rule)
- **Professional employee tone** (no assistant references)
- **Footer branding**: KronWeb logo via `~/nanobot/email-footer.py` script

## Logo Assets
- **File**: `/Users/radulepadatu/.nanobot/workspace/kronweb-logo.png` (9.1KB, 192x192)
- **Display size**: 96x96 (50% smaller in email footers)

## When to Consult
- Sending branded emails from nano@kronweb.ro
- Debugging email deliverability issues
- Adding/removing email footer branding
- Reviewing SPF/DMARC/DKIM configuration
- Troubleshooting icon display issues

---

*See [`memory/wiki/index.md`](index.md) for the full wiki index.*
