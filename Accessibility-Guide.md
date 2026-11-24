# Accessibility Guide

Accessibility is a first-class requirement in CodeMaster, not an afterthought. The app is designed to work correctly with keyboard navigation and screen readers out of the box.

---

## Keyboard navigation

Every interactive element in CodeMaster is reachable and operable by keyboard alone. There are no mouse-only interactions.

- **Tab / Shift+Tab** — move focus through all interactive elements in reading order.
- **Enter / Space** — activate buttons and links.
- **Escape** — close modals and dismiss dropdowns.
- **Ctrl+Enter** — run code in executable exercises (Python, SQL, PowerShell).
- **Arrow keys** — navigate within grouped controls such as quiz options.

The first focusable element on every screen is a **Skip to main content** link, allowing keyboard users to bypass the header and jump directly to the lesson content.

---

## Screen reader support

CodeMaster uses the following patterns to ensure screen reader users receive accurate and timely information:

| Pattern | Purpose |
|---------|---------|
| `aria-live="assertive"` announcer | Announces state changes (quiz results, exercise feedback, navigation) |
| `aria-live="polite"` regions | Announces non-urgent updates (search result count, text size changes) |
| `role="dialog"` + `aria-modal="true"` | Marks modals and traps focus within them |
| `aria-label` on icon-only buttons | Provides a text name for buttons with no visible label |
| `aria-expanded` | Reflects open/closed state of collapsible regions |
| `aria-controls` | Associates controls with the regions they affect |
| Focus management | When a new view loads, focus moves to the `<h1>` or first logical heading |

---

## Focus management

When navigating between screens, CodeMaster moves focus to the top heading of the new view. This ensures screen reader users are oriented immediately when content changes.

Modals trap focus — Tab and Shift+Tab cycle only within the modal while it is open. Focus returns to the trigger element when the modal closes.

---

## Visual design

- Focus indicators are always visible — `outline: none` is never used without a `:focus-visible` replacement.
- Text size is adjustable from the header toolbar (A- / A+), with the preference saved between sessions.
- Color contrast meets WCAG AA requirements throughout the app.

---

## Running the accessibility audit

```bash
python audit.py
```

`audit.py` performs static analysis of `index.html` and `app.js`, checking for:

- Missing `alt` attributes on images
- Inputs without associated labels
- Use of `outline: none` without a focus replacement
- Dynamic content not using `aria-live` or the `announce()` function
- Incorrect heading hierarchy

Run this after any change to the HTML or significant changes to `app.js`.
