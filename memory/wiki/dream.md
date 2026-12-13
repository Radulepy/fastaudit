# Dream Agent

## Purpose

Dream is a background knowledge consolidation agent that reviews conversation history and updates memory files to maintain accurate, non-redundant long-term knowledge across sessions.

## When It Runs

- Periodically during active nanobot sessions
- After significant project changes or configuration updates
- When conversation history contains duplicate or outdated facts

## What It Does

1. **Reads conversation history** from `/Users/radulepadatu/.nanobot/workspace/memory/history.jsonl`
2. **Consolidates knowledge** by identifying:
   - Duplicate entries across MEMORY.md, SOUL.md, USER.md
   - Outdated or superseded facts
   - Facts that don't belong in long-term memory (routine progress, one-off incidents)
3. **Updates memory files** with focused edits:
   - Removes duplicates while preserving essential context
   - Adds new standing rules when needed
   - Updates wiki index with new domain knowledge pages
4. **Verifies changes** before reporting completion

## What It Saves (and What Not To Save)

### ✅ Save to Memory
- Standing facts about user identity, preferences, and hardware
- Project constraints, decisions, and their rationale
- Domain-specific rules that apply across tasks
- Stable automation configurations and cron job details

### ❌ Leave in History
- Routine progress updates (e.g., "cron job completed successfully")
- One-off incidents or temporary states
- Readily available reference material
- Session-specific ephemeral data

## Memory File Responsibilities

| File | What Goes Here |
|------|-----------------|
| `SOUL.md` | Standing rules for agent behavior across all tasks |
| `USER.md` | User identity, preferences, communication style |
| `MEMORY.md` | Stable facts needed across tasks (not routine progress) |
| `wiki/` | Project-specific knowledge and domain details |

## Example Consolidation

**Before (duplicate entries):**
```
[durable] Portfolio holdings.json contains 36 assets...
[durable] European tickers IUSA/P911/VOW3/H2O/WINE return 404...
[durable] Portfolio holdings.json contains 36 assets...
[durable] European tickers IUSA/P911/VOW3/H2O/WINE return 404...
```

**After (consolidated):**
```
[durable] Portfolio holdings.json contains 36 assets (27 USD, 4 EUR, 5 RON) in /Users/radulepadatu/.nanobot/workspace/place/portfolio/
[durable] European tickers IUSA/P911/VOW3/H2O/WINE return 404 from Yahoo Finance; web searches for AI stocks/semiconductors/energy/housing return 302 redirects
```

## Consult This Page When

- Dream agent is running and you want to understand its purpose
- You need to know what facts belong in long-term memory vs. history
- You're reviewing memory files and want the consolidation rules

---

*This page documents the Dream agent's role in maintaining accurate, non-redundant knowledge across nanobot sessions.*
