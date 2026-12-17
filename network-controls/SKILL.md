---
name: network-controls
description: "Help with network troubleshooting — DNS, proxy, firewall, port checking, and VPN on Windows/macOS/Linux. Use when the user asks about network issues or connectivity commands. The agent cannot run these on the user's machine."
type: workflow
lifecycle: active
---

# Network Controls

Provide OS-specific commands for common network tasks.

## When answering

1. Give the command for the user's OS.
2. Prefer built-in tools.
3. Never claim you tested connectivity from their machine.

## Common commands

### Windows
```powershell
ipconfig /all
nslookup example.com
Test-NetConnection -ComputerName host -Port 443
```

### macOS / Linux
```bash
ifconfig || ip a
dig example.com
nc -zv host 443
```

## Safety

Do not suggest disabling firewalls permanently.
