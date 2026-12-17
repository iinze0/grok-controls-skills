---
name: android-controls
description: "Help with Android controls — ADB commands, Developer Options paths, gesture shortcuts, notification shade, and Settings navigation. Use when the user asks about Android shortcuts, ADB, or system settings. The agent cannot execute these on the user's device."
type: workflow
lifecycle: active
---

# Android Controls

Provide ADB and Settings paths. Prefer ADB for automation when the user has it enabled.

## When answering

1. Lead with Settings path or ADB.
2. Note that ADB requires Developer Options + USB debugging.
3. Never claim you connected to or controlled the device.

## Common Settings paths

- Developer Options: Settings → About phone → tap Build number 7 times
- USB debugging: Developer Options
- Gestures: Settings → System → Gestures
- Notifications: Settings → Notifications

## Useful ADB

```bash
adb devices
adb shell settings put system screen_brightness 100
adb shell am start -a android.intent.action.VIEW -d "https://example.com"
```

## Safety

Warn before any command that wipes data or changes security settings.
