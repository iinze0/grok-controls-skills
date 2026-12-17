---
name: vscode-controls
description: "Help with VS Code — keybindings, Command Palette workflows, settings.json snippets, and common extension commands. Use when the user asks about VS Code shortcuts or configuration. The agent cannot control the user's editor."
type: workflow
lifecycle: active
---

# VS Code Controls

Provide exact keybindings and settings.json snippets.

## When answering

1. Lead with Command Palette or shortcut.
2. Give settings.json when config is needed.
3. Never claim you changed the user's settings.

## Key shortcuts (default)

- Command Palette: Ctrl+Shift+P (Cmd+Shift+P)
- Quick Open: Ctrl+P
- Terminal: Ctrl+`
- Toggle Sidebar: Ctrl+B

## settings.json examples

```json
{
  "editor.formatOnSave": true,
  "files.autoSave": "afterDelay"
}
```

## Useful commands

- Preferences: Open Settings (JSON)
- Developer: Reload Window
