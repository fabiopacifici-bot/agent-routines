---
name: weekly-recap
description: Weekly summary of completed work, active projects, ideas logged, and upcoming priorities. Delivered every Monday morning.
version: 1.0.0
trigger:
  type: scheduled
  cron: "0 9 * * 1"
  timezone: Europe/Berlin
  also: manual (/weekly-recap)
tools:
  - exec
  - message
skills:
  - open-workspace-tracker
---

# Weekly Recap Routine

Every Monday at 09:00 CET, deliver a structured weekly summary covering the past 7 days.

## Steps

### 1. Completed Todos (last 7 days)
- Run: `python scripts/tracker.py todo list --status done` and filter by last 7 days
- Group by project
- Count total completed

### 2. Journal Summary
- Read `memory/` files for the past 7 days
- Extract key decisions, shipped features, blockers resolved
- Summarise in 3-5 bullets

### 3. Active Projects Status
- For each active project in tracker: last activity date, open todos count, any blockers
- Flag projects with no activity in 7+ days as STALE

### 4. Ideas Logged
- Run: `python scripts/tracker.py idea list --status raw` filtered to last 7 days
- List new ideas (max 5, most recent)

### 5. Open High Priority Todos
- Run: `python scripts/tracker.py todo list --priority high --status open`
- These carry over from last week — highlight if any are >7 days old

### 6. Week Ahead
- List todos added this week not yet started
- Suggest top 3 focus items based on priority + project momentum

### 7. Services & Infrastructure Health
- Quick check: all services running (Fantasia, Feed Watcher, Voice, Investor heartbeat)
- Any cron jobs that haven't fired this week

## Output Format

```
📅 Weekly Recap — {week of date}

✅ Completed ({N} tasks):
  [{project}]: {task}, {task}

📝 Key moments this week:
  - {highlight}
  - {highlight}

🔄 Active Projects:
  - {project}: {status} · {N} open todos
  - {project}: ⚠️ STALE (no activity {N}d)

💡 New Ideas ({N}): {titles}

🔴 Carrying forward (high priority):
  #{id} {title} — {age}d old

📋 Week Ahead — Top 3:
  1. {todo}
  2. {todo}
  3. {todo}
```

## Success Criteria
- Delivered by 09:15 Monday
- Covers all 7 sections (skip gracefully if no data)
- Stale projects flagged
