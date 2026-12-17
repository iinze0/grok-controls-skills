---
name: git-controls
description: "Help with Git workflows — common commands, interactive rebase sequences, hook examples, and safe recovery. Use when the user asks about Git operations or recovery. The agent cannot run Git on the user's machine."
type: workflow
lifecycle: active
---

# Git Controls

Provide exact, safe Git commands. Prefer non-destructive options first.

## When answering

1. Lead with the safest command.
2. Show how to undo if applicable.
3. Never claim you ran Git commands on the user's repo.

## Common safe patterns

```bash
git status
git log --oneline -10
git restore --staged <file>
git stash push -m "wip"
```

## Recovery

- Unstage: `git restore --staged`
- Discard uncommitted: `git restore`
- Soft reset: `git reset --soft HEAD~1`
- Reflog: `git reflog`

## Safety

Always warn before force push or hard reset.
