---
name: bash-controls
description: "Help with Bash — common idioms, process management, text processing pipelines, and safety patterns. Use when the user asks for shell one-liners or scripting tips. The agent cannot run these on the user's machine."
type: workflow
lifecycle: active
---

# Bash Controls

Provide safe, idiomatic Bash.

## When answering

1. Lead with a complete one-liner or short script.
2. Prefer pure Bash or common tools (grep, awk, sed).
3. Never claim you executed it on the user's machine.

## Patterns

```bash
# Process list
ps aux | grep -v grep | grep process

# Find large files
find . -type f -size +100M -exec ls -lh {} \;

# Safe loop
while IFS= read -r line; do
  echo "$line"
done < file.txt
```

## Safety

Quote variables. Avoid `eval` and unquoted expansions unless necessary.
