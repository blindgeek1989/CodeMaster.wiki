# Adding Modules and Lessons

## Adding a lesson to an existing module

1. Open the relevant content file in `src/renderer/data/`, for example `src/renderer/data/html-content.js`.
2. Add a new object to the `lessons` array following the shape below.
3. Run `npm test` — the unit tests validate that all lessons have the required fields.

### Lesson shape

```js
{
  id: 'unique-lesson-id',
  title: 'Lesson Title',
  content: 'Lesson body text. Plain text only.',
  quiz: [
    {
      question: 'What does HTML stand for?',
      options: ['HyperText Markup Language', 'High-Tech Modern Language', 'HyperText Modern Links', 'None of the above'],
      answer: 'HyperText Markup Language'
    }
  ],
  exercise: {
    prompt: 'Create a paragraph element containing the text "Hello, world!"',
    starterCode: '<!-- Write your answer here -->',
    solution: '<p>Hello, world!</p>'
  }
}
```

All four top-level fields (`id`, `title`, `content`, `quiz`, `exercise`) are required. The `quiz` array must contain at least one question. Each quiz question must have `question`, `options` (array of strings), and `answer` (must match one of the options exactly).

---

## Adding a new module

1. Create `src/renderer/data/<name>-content.js` following the module shape below.
2. Assign the module to `window.<camelCaseName>Module` at the bottom of the file.
3. Add a `<script>` tag for the new file in `src/renderer/index.html`.
4. Register the module in `src/renderer/js/app.js`:
   - Add an entry to the `MODULES` object.
   - Add an entry to the `MODULE_DEFS` array with an `id`, `icon`, `label`, `category`, and optional `prereqs`.

### Module shape

```js
const myModule = {
  id: 'my-module',
  title: 'My Module',
  description: 'A short description shown on the module overview screen.',
  objectives: [
    'Understand X',
    'Be able to do Y'
  ],
  goals: [
    'Build Z by the end of this module'
  ],
  lessons: [
    // lesson objects here
  ]
};

window.myModule = myModule;
```

### MODULE_DEFS entry

```js
{ id: 'my-module', icon: '🔧', label: 'My Module', prereqs: ['html'], category: 'intermediate' }
```

`category` must be one of: `'beginner'`, `'intermediate'`, `'advanced'`.  
`prereqs` is optional. If present, it must be an array of existing module IDs.

---

## Code style rules

- Vanilla JS only — no frameworks, no build step.
- Use `const` for values that do not change, `let` otherwise, never `var`.
- No `innerHTML` with dynamic content — use `textContent` or `createElement`.
- Module content files must not contain any DOM manipulation — that belongs in `app.js`.
