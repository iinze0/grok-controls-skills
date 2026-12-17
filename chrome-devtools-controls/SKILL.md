---
name: chrome-devtools-controls
description: "Help with Chrome DevTools — keyboard shortcuts, Console snippets, Network/Performance panels, and chrome:// URLs. Use when the user asks about DevTools shortcuts or debugging workflows. The agent cannot control the user's browser."
type: workflow
lifecycle: active
---

# Chrome DevTools Controls

Provide exact shortcuts and useful console snippets.

## When answering

1. Lead with shortcut.
2. Offer Console one-liners when relevant.
3. Never claim you opened DevTools on the user's machine.

## Key shortcuts

- Open DevTools: F12 or Ctrl+Shift+I (Cmd+Option+I on Mac)
- Command Menu: Ctrl+Shift+P
- Console: Ctrl+Shift+J
- Elements: Ctrl+Shift+C

## Useful chrome:// URLs

- chrome://flags
- chrome://net-internals
- chrome://inspect

## Console examples

```js
document.querySelectorAll('a').forEach(a => console.log(a.href))
```
