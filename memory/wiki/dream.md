# Dream Agent Knowledge Consolidation

## Purpose

Dream is a special agent that reviews conversation history and consolidates knowledge into memory files. It operates on the principle of **consolidation, not duplication** - ensuring each fact exists in one place only.

## When Dream Runs

- Periodic knowledge consolidation sessions
- After major project changes or migrations
- When duplicate/fragmented records accumulate in history

## What Dream Does

### Consolidates History into Memory

Dream reads the conversation history (history.jsonl) and extracts:
- **Permanent facts**: User identity, preferences, hardware
- **Durable knowledge**: Project constraints, decisions, architecture
- **Ephemeral state**: Active tasks, current objectives, recent completions

### Where Information Belongs

| Location | What Goes Here |
|----------|-----------------|
| `SOUL.md` | Standing rules for agent behavior across all tasks |
| `USER.md` | User identity, preferences, communication style |
| `MEMORY.md` | Stable facts needed across unrelated tasks |
| `memory/wiki/` | Project-specific knowledge and domain details |
| History | Routine progress, one-off incidents, reference material |

### Memory Tag System

Dream uses tags to classify information:

- **[permanent]**: User identity, preferences, standing rules (unless corrected)
- **[durable]**: Project knowledge that remains true while active
- **[ephemeral]**: Active state needed to resume work across conversations
- **[correction]**: Replaces older conflicting fact at same scope
- **[skip]**: Audit-only; do not save

### Tag Removal

Dream **always strips bracketed tags** before saving to memory files. Tags are only for Dream's internal processing.

## Memory File Structure

### SOUL.md
- Core principles for agent behavior
- How the agent should communicate and act
- Standing rules that apply across all tasks

### USER.md
- User identity (name, hardware, language)
- Communication preferences (style, response length, technical level)
- Work context (role, tools, topics of interest)
- Special instructions for this workspace

### MEMORY.md
- Facts needed across unrelated tasks
- Project summaries and automation systems
- Notification system configuration
- Known issues and blockers

### memory/wiki/
- Project-specific knowledge (fastaudit.md, rider-info.md, etc.)
- Domain expertise (skills documentation)
- Decision records and architecture notes

## Dream's Workflow

1. **Read history**: Load all pending records from history.jsonl
2. **Classify facts**: Determine permanence and scope for each fact
3. **Consolidate**: Merge duplicate information into single source of truth
4. **Update memory**: Write consolidated facts to appropriate files
5. **Verify links**: Ensure relative Markdown links are correct
6. **Report completion**: Confirm changes or state none were needed

## Example Consolidation

**Before (fragmented in history)**:
- Record 1: "iMessage outgoing NOT functional"
- Record 2: "iMessage notifications blocked - no macOS API"
- Record 3: "Must use email/Slack/Discord alternative"

**After (consolidated in MEMORY.md)**:
```
- **iMessage integration**: Outgoing iMessage notifications NOT functional 
  - no macOS Messages API integration available in nanobot harness
  - Incoming iMessage works (phone → nanobot)
  - Automated tasks deliver to radulepa@gmail.com via email
  - User must choose alternative notification channel 
    (email/Slack/Discord/Telegram) or install iMessage bridge app
```

## Current State (as of Dec 2026)

### Active Projects

1. **FastAudit**: Weekly blog automation, 15+ skills integrated
2. **Rider-Info**: Medical QR platform for adventure riders
3. **KronGarage**: Brașov self-storage facility with competitor research
4. **Portfolio**: 36 holdings tracked with daily research cron jobs
5. **Romania Digital Clients**: Daily B2B lead research automation

### Known Issues

- European tickers (IUSA, P911, VOW3, H2O, WINE) return 404 from Yahoo Finance
- DuckDuckGo web searches return 302 redirects for AI stocks/semiconductors
- Romania digital clients research rate-limited by DuckDuckGo
- iMessage outgoing notifications not functional (no macOS API)

### Automation Cadence

| Job ID | Name | Schedule | Purpose |
|--------|------|----------|---------|
| fastaudit-weekly-blog | FastAudit blog | Mon 9:00 AM CET | Weekly blog posts |
| a9ca440c | KronGarage competitor research | Weekly | Brașov garage market intel |
| portfolio-morning-research | Portfolio morning | Daily 10:00 AM CET | Stock price tracking |
| portfolio-evening-research | Portfolio evening | Daily 8:00 PM CET | Stock price tracking |
| romania-daily-client-research (e3ac68a6) | Romania clients | Daily 7:00 AM CET | B2B lead research |

## Notes for Future Dream Sessions

- Always check existing memory files before adding new facts
- Remove duplicate entries from history when consolidating
- Keep ephemeral state in topic-specific notes, not resident memory
- Strip all bracketed tags ([permanent], [durable], etc.) before saving
- Verify relative Markdown links are correct after edits

---

*This page documents the Dream agent's role and knowledge consolidation process.*
