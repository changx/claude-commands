---
allowed-tools: Bash(git add:*), Bash(git commit:*), Bash(git push:*)
description: Add all changes, commit and push to remote repo
argument-hint: [commit-message]
---

Add all changes, commit with message "$ARGUMENTS" and push to remote repository.

If no commit message is provided, use a default message "Update code via /cpu command".