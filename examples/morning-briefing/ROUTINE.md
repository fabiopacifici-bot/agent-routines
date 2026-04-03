---
name: morning-briefing
description: Daily morning briefing — AI digest, open todos, running services, overnight events. Delivered to Telegram.
version: 1.0.0
trigger:
  type: scheduled
  cron: "0 8 * * *"
  timezone: Europe/Berlin
  also: manual (/morning or /briefing)
tools:
  - exec
  - message
skills:
  - open-workspace-tracker
  - open-agentic-investor
---

# Morning Briefing Routine

Deliver a structured morning briefing to Fabio on Telegram every day at 08:00 CET.

## Steps

### 1. AI Digest
- Check if `~/.openclaw/media/digest_today_improved.html` was updated today
- If yes: send a 3-bullet summary of top AI news items from `~/.openclaw/media/digest_today.json`
- If no: note it wasn't generated yet

### 2. Open Todos — High Priority
- Run: `python scripts/tracker.py todo list --priority high --status open`
- Show only HIGH priority open todos (max 5)
- Flag anything overdue or stale (added >7 days ago, still open)

### 3. Running Services Check
- Check Fantasia: `curl -s http://localhost:8765/health` → report UP/DOWN
- Check AI feed watcher: `pgrep -f ai_feed_watcher` → running/dead
- Check Olly Voice: `curl -s http://localhost:8767/health` → UP/DOWN
- If anything is DOWN: alert and attempt restart per HEARTBEAT.md rules

### 4. Investor Snapshot
- Run: `cd repositories/open-agentic-investor && python snapshot.py --summary` (if available)
- Report: portfolio P&L delta since yesterday, any BUY/SELL signals

### 5. Overnight Journal
- Check `memory/$(date +%Y-%m-%d).md` for any entries written overnight by heartbeat
- Summarise in 1-2 lines if anything notable

### 6. Day Agenda
- List todos added yesterday or today (new, not yet started)
- Suggest top 3 focus items for the day based on priority + project

## Output Format

```
☀️ Morning Briefing — {date}

📰 AI Digest: {top 3 headlines}

🔴 High Priority Todos ({N} open):
- #{id} {title}

⚙️ Services: Fantasia {UP/DOWN} · Feed Watcher {UP/DOWN} · Voice {UP/DOWN}

📊 Investor: {P&L delta} · {signals if any}

📋 Today's Focus:
1. {top todo}
2. {second todo}
3. {third todo}
```

## Success Criteria
- Message delivered to Telegram before 08:15 CET
- All 5 sections present (gracefully skip if data unavailable)
- No uncaught errors — log failures to `scripts/routines.log`
