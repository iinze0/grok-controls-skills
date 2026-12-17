---
name: remote-access
description: "Help with remote access setup — SSH, WinRM, Tailscale, and RDP checklists with security notes. Use when the user asks about remote control or access. The agent cannot connect to the user's machines."
type: workflow
lifecycle: active
---

# Remote Access

Provide setup checklists with security emphasis.

## When answering

1. Lead with the secure option (Tailscale/SSH key).
2. List prerequisites and firewall notes.
3. Never claim you connected to the machine.

## Options

- SSH (keys preferred)
- Tailscale / WireGuard
- Windows RDP (with NLA)
- WinRM (HTTPS)

## Security checklist

- Use key auth or strong auth
- Restrict source IPs when possible
- Disable password auth for SSH when ready
- Keep the service updated

## Safety

Do not provide steps for unauthorized access.
