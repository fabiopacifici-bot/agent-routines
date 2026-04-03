---
name: end-of-session
description: End of session housekeeping — journal today's work, check git status across workspaces and repos, commit pending changes, update mental map.
version: 1.0.0
trigger:
  type: manual
  command: /end-session
  also: /session-end, /wrap-up
tools:
  - exec
  - message
skills:
  - open-workspace-tracker
  - github
---

# End of Session Routine

Run at the end of every session. Journals work, commits pending changes, updates the mental map.

## Steps

### 1. Journal Today's Work
- Run: `python scripts/tracker.py journal today` to see what's already logged
- Add any missing entries for work done in this session that wasn't auto-journalled
- Format: brief, factual, project-tagged

### 2. Check Workspace Git Status
- Run: `git -C /home/pacificDev/.openclaw/workspace status --short`
- If changes: show diff summary, ask Fabio for approval before committing
- **Never commit workspace/ without explicit Fabio approval**

### 3. Check All Repositories
For each repo under `repositories/` with uncommitted changes:
- Run: `git -C <repo_path> status --short`
- If changes exist: commit with descriptive message
- `repositories/*` → Olly commits autonomously (no approval needed)
- Log each commit to journal

### 4. Check Agent Workspaces
For each `workspace-*/` directory that has a git repo:
- Run: `git -C /home/pacificDev/.openclaw/workspace-<name> status --short`
- If changes: show summary, commit if it's the agent's own work files
- Agent workspace changes always require **Fabio approval**

### 5. Update Mental Map
- Run: `cd repositories/mental-map && node src/auto-enrich.js && node src/export.js`
- Report: nodes added, links added

### 6. Update Tracker Status
- Run: `python scripts/tracker.py status` 
- Report: open todos, journal entries today, active ideas

### 7. Session Summary to Telegram
Send a brief end-of-session summary:
```
🔚 Session wrap-up — {date}

📝 {N} journal entries logged
💾 {N} repos committed: {list}
🧠 Mental map: {nodes} nodes · {links} links
📋 Open todos: {N} ({N} high priority)

Key work: {2-3 bullet summary}
```

## Output Format
Concise. One message to Telegram. No verbose output.

## Success Criteria
- All uncommitted repo changes committed (with approval where required)
- Today's journal complete
- Mental map up to date
- Session summary delivered to Telegram

## Notes
- Skip workspace/ commits unless Fabio explicitly approves
- Skip repos with no changes
- If a commit fails (conflict, detached HEAD), report and skip — don't block
