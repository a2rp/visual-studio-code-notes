# Chapter 037: Capstone — From Setup to Shipping

## Project goal

In this capstone, you will build a small **Reading List** web app and practice the VS Code workflows from earlier chapters. The app will let a user add a book title, mark an item as read, and remove it. You will create a project folder, edit HTML/CSS/JavaScript, run it locally, test the key behavior, debug a deliberate bug, document the project, review changes in Git, and prepare a pull request description.

The project is intentionally small and uses browser storage. It is a learning example, not a secure multi-user data service. The stored list belongs to the current browser profile and is not synchronized between users.

## 1. Prepare the workspace

Create this structure:

```text
reading-list/
  index.html
  styles.css
  app.js
  README.md
```

Open the `reading-list` folder in VS Code. Confirm Explorer shows the project root. If this is a new Git project, initialize Git in this folder only. Before trusting a project you did not create, inspect its scripts and workspace configuration. In this capstone there are no external dependencies or tasks yet.

Create a Git branch such as `feature/reading-list`. Use the Source Control view or integrated terminal. Make small commits as you finish meaningful pieces rather than one large commit at the end.

## 2. Build the HTML structure

Add this to `index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Reading List</title>
    <link rel="stylesheet" href="styles.css">
    <script src="app.js" defer></script>
  </head>
  <body>
    <main class="container">
      <h1>Reading List</h1>
      <form id="book-form">
        <label for="book-title">Book title</label>
        <div class="form-row">
          <input id="book-title" name="title" required maxlength="100">
          <button type="submit">Add book</button>
        </div>
      </form>
      <p id="status" role="status" aria-live="polite"></p>
      <ul id="book-list" aria-label="Books to read"></ul>
    </main>
  </body>
</html>
```

The label is connected to the input by `for` and `id`. The form supports keyboard submission. The live status region can announce feedback to assistive technology. Use semantic HTML rather than clickable generic elements.

## 3. Style the interface

Add a simple responsive style to `styles.css`:

```css
:root {
  font-family: system-ui, sans-serif;
  color: #172033;
  background: #f4f7fb;
}

body { margin: 0; }
.container { max-width: 42rem; margin: 3rem auto; padding: 1.5rem; }
.form-row { display: flex; gap: 0.5rem; }
input, button { font: inherit; padding: 0.65rem; }
input { flex: 1; min-width: 0; }
button { cursor: pointer; }
button:focus-visible, input:focus-visible {
  outline: 3px solid #a855f7;
  outline-offset: 2px;
}
.book-item { display: flex; align-items: center; gap: 0.75rem; margin: 0.75rem 0; }
.book-item.is-read .title { text-decoration: line-through; }
@media (max-width: 32rem) {
  .container { margin: 1rem auto; padding: 1rem; }
  .form-row { flex-direction: column; }
}
```

Format the file with the project's chosen formatter if one is installed. Inspect the diff afterward; avoid changing files unrelated to this project.

## 4. Implement behavior

Add this starter implementation to `app.js`:

```js
const form = document.querySelector("#book-form");
const input = document.querySelector("#book-title");
const list = document.querySelector("#book-list");
const status = document.querySelector("#status");
const storageKey = "reading-list-books";

function readBooks() {
  try {
    return JSON.parse(localStorage.getItem(storageKey) ?? "[]");
  } catch {
    return [];
  }
}

let books = readBooks();

function saveBooks() {
  localStorage.setItem(storageKey, JSON.stringify(books));
}

function renderBooks() {
  list.replaceChildren();

  for (const book of books) {
    const item = document.createElement("li");
    item.className = `book-item${book.read ? " is-read" : ""}`;

    const toggle = document.createElement("input");
    toggle.type = "checkbox";
    toggle.checked = book.read;
    toggle.setAttribute("aria-label", `Mark ${book.title} as read`);
    toggle.addEventListener("change", () => {
      book.read = toggle.checked;
      saveBooks();
      renderBooks();
    });

    const title = document.createElement("span");
    title.className = "title";
    title.textContent = book.title;

    const remove = document.createElement("button");
    remove.type = "button";
    remove.textContent = "Remove";
    remove.addEventListener("click", () => {
      books = books.filter((candidate) => candidate.id !== book.id);
      saveBooks();
      renderBooks();
      status.textContent = `Removed ${book.title}.`;
    });

    item.append(toggle, title, remove);
    list.append(item);
  }
}

form.addEventListener("submit", (event) => {
  event.preventDefault();
  const title = input.value.trim();
  if (!title) {
    status.textContent = "Enter a book title first.";
    input.focus();
    return;
  }

  books.push({ id: crypto.randomUUID(), title, read: false });
  saveBooks();
  renderBooks();
  form.reset();
  input.focus();
  status.textContent = `Added ${title}.`;
});

renderBooks();
```

This code uses DOM APIs to create elements and assigns the user-provided title with `textContent`. That avoids treating the title as HTML. `localStorage` can be unavailable in some browser contexts; a production app should handle storage errors explicitly. The `crypto.randomUUID()` API also depends on browser support and secure-context rules, so verify your target browsers.

## 5. Run and inspect the app

Open `index.html` in a browser for this simple static example, or use a trusted local development server. Add a title, refresh the page, mark it read, remove it, and inspect browser storage. Use the browser developer tools' Console and Network panels to check for errors and missing files.

Try keyboard-only operation: Tab to the input, type a title, press Enter, and continue to the checkbox and Remove button. Confirm focus remains visible. Resize to a narrow viewport and ensure the form and list remain usable.

## 6. Debug a deliberate bug

Temporarily change `book.read = toggle.checked` to `book.read = !toggle.checked`. Set a breakpoint on that assignment and mark a book as read. Inspect `toggle.checked` and `book.read`. The stored value should match the checkbox state; the deliberate inversion makes it incorrect. Restore the correct assignment and rerun the scenario.

If the breakpoint does not bind, use the browser's developer tools or configure the VS Code browser debugger for your project. Verify the debugger is pointed at the page and source file you are editing.

## 7. Test the behavior

Use this manual test checklist:

| Scenario | Expected result |
|---|---|
| Add a title with leading/trailing spaces | Stored title is trimmed |
| Submit an empty title | Nothing is added; helpful message appears |
| Mark a book as read | Checkbox and styling update; state persists after refresh |
| Remove a book | Item disappears and stays gone after refresh |
| Add a title containing `<script>` text | Text is displayed as text; no script runs |

If you add a test framework, document installation and the exact test command. Do not claim that automated tests passed when you only performed manual checks.

## 8. Document and review the project

Write a `README.md` containing the purpose, prerequisites, how to run, key features, storage behavior, and limitations. Include a note that browser-local storage is not a backup or a shared database. Link to references for APIs such as `localStorage` and the DOM if useful.

Before committing, inspect Source Control. Check `git status`, read the diff, ensure no generated files or secrets are staged, and confirm the branch. A concise commit message could be `Build browser-based reading list`. If using GitHub, prepare a pull request description that lists features and manual verification.

## 9. Improvements to try

After the base project works, choose one enhancement:

- Add a filter for all, unread, and read books.
- Add a clear-completed action with confirmation.
- Sort items alphabetically.
- Add a character counter and friendly validation.
- Add unit tests for pure helper functions.
- Add an empty-state message when the list contains no items.

Implement one enhancement at a time and run the checklist after each. Keep the simple application understandable before adding a framework.

## Exercises

1. Build the page and add one book. Refresh the page and confirm it remains.
2. Mark the book read, then remove it. Verify status messages and persistence.
3. Try a title containing HTML tags and verify it is rendered as plain text.
4. Use the debugger to inspect the book object after a checkbox change.
5. Write a README and prepare a focused commit with only project files.

## Exercise answers

1. Submit a non-empty title. The list should update, and the value should be serialized under `reading-list-books` in the browser's local storage.
2. The checkbox should reflect the read state after refresh. Removing the item should update the list and storage and show a status message.
3. Because the implementation uses `textContent`, a string such as `<b>Novel</b>` should appear literally rather than becoming markup.
4. Pause in the change listener. `toggle.checked` should be the new boolean; after assignment, `book.read` should match it. `renderBooks` then rebuilds the list.
5. README should state setup, run steps, features, and limitations. Review `git diff --cached` before committing to verify only intended files are included.

## Challenge: finish and ship one enhancement

Implement a filter that displays all books, unread books, or read books. Add accessible buttons or a labeled select control, update the list when the filter changes, and preserve the underlying data. Test each filter with a mixed list, inspect keyboard use, update the README, and create a small commit.

### Challenge solution outline

Keep a `currentFilter` value such as `"all"`, `"unread"`, or `"read"`. In `renderBooks`, derive a visible array from `books` without deleting any item: show every book for `all`, `!book.read` for `unread`, and `book.read` for `read`. Add a labeled control with those options and update `currentFilter` on its `change` event before calling `renderBooks()`. Test the three cases with at least one read and one unread book. Confirm filtering does not alter local storage and that the control works from the keyboard.

## Capstone completion checklist

- The project folder opens cleanly in VS Code and files are organized.
- HTML has semantic elements and connected labels.
- CSS works on narrow and wide screens and exposes keyboard focus.
- JavaScript adds, toggles, removes, and persists items.
- User text is inserted safely as text, not interpreted as HTML.
- Browser console is clear and manual scenarios pass.
- README explains setup, storage, and limitations.
- Git diff contains only intended changes and commits are focused.

## Key takeaways

- A complete workflow includes environment setup, implementation, verification, documentation, and source control.
- Use the browser for runtime behavior and VS Code's debugger for execution state.
- Keep user input safe, test edge cases, and communicate storage limitations.
- Small, reviewed changes are easier to debug and collaborate on.

## References

- [HTML in VS Code](https://code.visualstudio.com/docs/languages/html)
- [JavaScript in VS Code](https://code.visualstudio.com/docs/nodejs/working-with-javascript)
- [Debug code with VS Code](https://code.visualstudio.com/docs/debugtest/debugging)
- [Testing in VS Code](https://code.visualstudio.com/docs/debugtest/testing)
- [Git source control in VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [MDN: localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
