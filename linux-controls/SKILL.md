---
name: linux-controls
description: "Help with Linux system controls — keyboard shortcuts, common distro paths, systemd, package managers, desktop environments (GNOME/KDE), and shell one-liners. Use when the user asks about Linux shortcuts, how to control apps, change settings, or write bash/systemd commands. Targets common distros. The agent cannot execute these on the user's machine."
type: workflow
lifecycle: active
---

# Linux Controls

Give exact steps for common distros (Ubuntu/Fedora/Arch). Prefer package manager + systemd + shell. Do not invent DE-specific menu names.

## When answering

1. Lead with fastest method (shortcut or command).
2. Note distro differences when relevant.
3. Prefer non-interactive commands.
4. Never claim you ran anything on the user's machine.

## Common paths & tools

- Settings (GNOME): `gnome-control-center`
- Settings (KDE): System Settings
- Package managers: `apt`, `dnf`, `pacman`, `zypper`
- Services: `systemctl status/start/enable`
- Logs: `journalctl -u <service>`

## Open an app

```bash
gtk-launch discord || xdg-open discord
```

## Window management (common)

- Switch windows: Alt+Tab
- Virtual desktops: Ctrl+Alt+Arrow (varies)
- Fullscreen: F11

## Safety

Do not suggest disabling SELinux/AppArmor or adding passwordless sudo unless explicitly requested with risks noted.
