---
name: safe-admin
description: "Safe high-privilege command guidance — registry, defaults, group policy, sudoers with explicit revert steps and warnings. Use when the user needs admin changes. The agent cannot run these on the user's machine."
type: workflow
lifecycle: active
---

# Safe Admin

Provide high-privilege commands only with clear revert steps and risk notes.

## When answering

1. State the risk first.
2. Give the command and the exact revert.
3. Never claim you ran it.

## Pattern

**Action:** ...
**Risk:** ...
**Revert:** ...

## Examples

Windows registry: always export the key first.
macOS defaults: note logout/reboot may be required.
Linux sudoers: use visudo and keep a backup.

## Safety

Refuse permanent disable of security features unless the user explicitly accepts the risk.
