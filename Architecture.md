# Architecture

## Project layout

```
codemaster/
├── CLAUDE.md                    ← contributor instructions
├── audit.py                     ← accessibility static analysis
├── package.json
├── playwright.config.js
├── src/
│   ├── main.js                  ← Electron main process
│   ├── preload.js               ← context bridge (IPC)
│   └── renderer/
│       ├── index.html           ← single HTML shell
│       ├── styles/
│       │   └── main.css         ← all styles
│       ├── js/
│       │   └── app.js           ← all UI logic
│       └── data/                ← module content (one file per module)
│           ├── html-content.js
│           ├── css-content.js
│           └── ...
└── tests/
    ├── unit/
    │   └── modules.test.js      ← validates module/lesson shape
    └── e2e/
        └── accessibility.spec.js
```

---

## Main process (`src/main.js`)

Handles the Electron lifecycle: creating the browser window, registering IPC handlers, and managing auto-updates via `electron-updater`. It communicates with the renderer through the context bridge defined in `preload.js`.

## Preload (`src/preload.js`)

Exposes a minimal, controlled API to the renderer via `contextBridge.exposeInMainWorld`. This keeps Node.js APIs out of the renderer for security.

## Renderer (`src/renderer/`)

A single-page application with no framework and no build step. All content is loaded at startup via `<script>` tags in `index.html`. `app.js` holds all UI logic and reads from the module data objects attached to `window`.

### Module data (`src/renderer/data/`)

Each file exports one module object and assigns it to a `window.<name>Module` global. The module object contains the module metadata and all lesson content (text, quiz questions, exercises). No DOM manipulation happens in these files.

### App logic (`src/renderer/js/app.js`)

All DOM manipulation lives here. Key responsibilities:

- Building and rendering the home screen, module overview, and lesson views
- Managing navigation state
- Search indexing and results rendering
- Bookmark read/write (localStorage)
- Font size preference (localStorage)
- Quiz and exercise evaluation
- Code execution IPC calls (Python, SQL, PowerShell)
- Screen reader announcements via `announce()`
- Focus management between views
- Modal open/close with focus trapping
- Auto-update UI

---

## State

Application state is kept in a single `state` object:

```js
let state = {
  activeModuleId: null,
  currentLessonIndex: -1,  // -1 = module intro screen
  completedLessons: {},    // { moduleId: Set<number> }
};
```

Persistent state (bookmarks, font size, completed lessons) is stored in `localStorage`.

---

## IPC channels

| Channel | Direction | Purpose |
|---------|-----------|---------|
| `run-python` | renderer → main | Execute Python code |
| `run-sql` | renderer → main | Execute SQL query |
| `run-powershell` | renderer → main | Execute PowerShell script |
| `check-for-updates` | renderer → main | Trigger update check |
| `download-update` | renderer → main | Start update download |
| `install-update` | renderer → main | Restart and install |
| `update-available` | main → renderer | Notify of available update |
| `update-progress` | main → renderer | Download progress percentage |
| `update-downloaded` | main → renderer | Download complete |

---

## Design decisions

**No framework.** CodeMaster uses vanilla HTML, CSS, and JavaScript. This keeps the app small, eliminates build tooling, and makes every line of UI code readable without framework knowledge.

**Single HTML file.** All views are rendered dynamically by `app.js` into a single `<main>` element. This avoids page navigations and makes focus management predictable.

**Content in separate files.** Module content is kept entirely in `data/` files, separate from UI logic. This makes it easy to add or edit content without touching `app.js`.
