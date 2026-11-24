# Testing

CodeMaster has three layers of testing.

---

## Unit tests (Jest)

```bash
npm test
```

Located in `tests/unit/modules.test.js`. These tests validate that every module and lesson has the correct shape — all required fields present, quiz questions well-formed, exercise prompts and solutions provided. Run these any time you add or edit module content.

---

## End-to-end tests (Playwright)

```bash
npm run test:e2e
```

Located in `tests/e2e/accessibility.spec.js`. These tests launch the full Electron app and verify accessibility-critical behaviour: focus management, keyboard navigation, ARIA attributes, and screen reader announcements. Run these before any release.

---

## Accessibility static analysis

```bash
python audit.py
```

A Python script that statically analyses `src/renderer/index.html` and `src/renderer/js/app.js` without launching the app. It checks for:

- Missing `alt` attributes on images
- Form inputs without associated `<label>` elements
- Use of `outline: none` without a `:focus-visible` replacement
- Dynamic content changes that do not call `announce()` or use an `aria-live` region
- Incorrect heading hierarchy

No Python dependencies are required — the standard library is sufficient.

---

## Running all checks before a release

```bash
npm test && npm run test:e2e && python audit.py
```

All three must pass before tagging a release.
