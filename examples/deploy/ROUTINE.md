---
name: deploy
description: Review, commit, and push changes in a repository. Diff → approve → commit → push.
version: 1.0.0
trigger:
  type: manual
  command: /deploy [repo]
tools:
  - exec
  - message
skills:
  - github
---

# Deploy Routine

Safe deploy flow: always show diff, always confirm before pushing.

## Steps

### 1. Identify Target Repo
- If `[repo]` argument provided: use that path under `repositories/`
- If not: list repos with uncommitted changes and ask Fabio to pick

### 2. Status Check
- Run: `git status` in target repo
- Run: `git diff --stat` for a summary
- Report: branch name, modified files, untracked files

### 3. Show Diff
- Run: `git diff` for staged/unstaged changes
- If diff is large (>100 lines): summarise by file, offer to show full diff

### 4. Wait for Approval
- Send diff summary to Fabio on Telegram
- Ask: "Commit and push? Reply 'go' to proceed or describe changes to make first."
- **Do not proceed without explicit approval**

### 5. Commit
- Stage all relevant changes: `git add -A` (or selective if instructed)
- Commit with descriptive message: summarise what changed in 1 line
- Run tests if available: `npm test` / `pytest` / `php artisan test`

### 6. Push
- Run: `git push origin <branch>`
- Report: commit hash, branch, remote URL

### 7. Post-deploy Check
- Confirm push succeeded
- Note any open PRs or review requests
- Log to `memory/YYYY-MM-DD.md`

## Output Format

```
🚀 Deploy — {repo} @ {branch}
Commit: {hash} — "{message}"
Files changed: {N}
Pushed to: {remote}/{branch}
✅ Done
```

## Rules
- **Never push `workspace/` repo without explicit Fabio approval** (per MEMORY.md)
- Always show diff before committing
- Never force push unless explicitly instructed
- If tests fail: stop and report, do not push

## Success Criteria
- Commit hash confirmed on remote
- No failed tests
- Fabio notified on Telegram
