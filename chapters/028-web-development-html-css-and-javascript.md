# Chapter 028: Web Development with HTML, CSS, and JavaScript

## Learning goals

VS Code is a flexible editor for frontend work. It provides built-in HTML, CSS, JavaScript, and TypeScript language features, while extensions add project-specific tools. This chapter walks through a small static website, explains how to organize files, use editor support, preview changes, debug browser code, and check basic accessibility. A complete web workflow also needs a browser and, for many projects, a build tool or framework.

## 1. Create a small web project

Make a project folder and add a simple structure:

```text
hello-site/
  index.html
  styles.css
  app.js
```

Open the project folder in VS Code. Opening the folder gives the editor a workspace context and makes relative paths, search, Git, and workspace settings useful. Keep filenames simple and use lowercase names with hyphens where helpful.

Start with HTML, which describes the page structure:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My first page</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <main>
      <h1>Hello, web</h1>
      <p id="message">This page is a small project.</p>
      <button id="change-message" type="button">Change message</button>
    </main>
    <script src="app.js" defer></script>
  </body>
</html>
```

The `lang`, character encoding, viewport, title, semantic `main`, and button type help browsers and assistive technologies interpret the page. The stylesheet and script paths are relative to the HTML file.

## 2. Use HTML language support

VS Code understands HTML and offers completion, tag matching, and formatting. Type an opening tag and use completion to add the structure. Hover over elements and use **Go to Definition** or **Peek Definition** when supported. Emmet can expand abbreviations such as `ul>li*3`; inspect the generated markup before using it.

Use semantic elements based on meaning. A `<button>` represents an action, while an `<a>` navigates to a URL. Headings should outline the content. Add `alt` text to meaningful images and empty alt text to decorative images. An editor can detect some syntax issues but cannot judge whether the content is accessible or understandable.

## 3. Add CSS

CSS controls presentation. VS Code provides property completion, color previews, and navigation between HTML and stylesheets in many common cases.

```css
:root {
  font-family: system-ui, sans-serif;
  color: #1e293b;
  background: #f8fafc;
}

main {
  max-width: 42rem;
  margin: 4rem auto;
  padding: 1.5rem;
}

button {
  padding: 0.6rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  background: #155eef;
  color: white;
}

button:focus-visible {
  outline: 3px solid #f59e0b;
  outline-offset: 3px;
}
```

Keep styles understandable and use responsive units where appropriate. A visible keyboard focus indicator helps people navigate with a keyboard. Always inspect the page at narrow and wide widths; a style that looks good on one screen may overflow on another.

## 4. Add JavaScript behavior

JavaScript can respond to user actions. Keep behavior separate from the markup where possible:

```js
const button = document.querySelector("#change-message");
const message = document.querySelector("#message");

button.addEventListener("click", () => {
  message.textContent = "The button works!";
});
```

The `defer` attribute allows the browser to parse the document before running the script. The DOM selectors must match elements that exist in the HTML. If a click does nothing, inspect the browser console for an error, confirm the file path, and check that the event listener is attached.

VS Code provides JavaScript IntelliSense, syntax highlighting, and basic diagnostics. For TypeScript, install the appropriate tooling and configure the project. Linting and formatting usually come from project tools or extensions such as ESLint and Prettier; read the repository's configuration instead of applying a second formatter with conflicting rules.

## 5. Preview the site

For a static page, you can open `index.html` in a browser. A development server is often more representative and supports automatic reloads. Use a trusted local server extension or the command documented by the project. Framework projects commonly define commands such as `npm run dev`; install dependencies only after reviewing the project's package files.

VS Code does not need to bundle a specific browser preview feature for every project. Extensions can add preview panels, but a normal browser works well. If the app uses routes, modules, or fetch requests, opening the file directly may not behave like a server because browser security and URL handling differ. Run a local server for those cases.

## 6. Debug in the browser

Use the browser's developer tools to inspect the DOM, CSS, console, network requests, and runtime behavior. VS Code can also debug supported browser targets using configured launch options or its integrated browser feature. The correct setup depends on the browser, project, and VS Code version. When using a debugger, place breakpoints in the JavaScript source and confirm the source map points back to the file you edited.

Start with the browser console if a script fails. Read the first error and its line. Check the Network panel for missing `styles.css` or `app.js`. Check the Elements/Inspector panel to see whether the DOM changed. Distinguish browser errors from server errors; the editor Problems panel may not show runtime issues.

## 7. Project tools and extensions

Real frontend projects may use a package manager, bundler, framework, test runner, or CSS processor. These are project dependencies, not automatic VS Code features. Follow the project README and lockfile. Use the integrated terminal to run the documented scripts and use tasks for repeated commands.

Extensions can provide framework snippets, linting, previews, and browser workflows. Install extensions from trusted publishers and only when they solve a real need. Workspace recommendations can help a team agree on useful tools, but they should not be confused with application dependencies.

## 8. Accessibility and responsive checks

Test the page using only the keyboard: Tab to interactive controls, confirm focus is visible, and activate buttons with Enter or Space. Use headings in a logical order, label form fields, and ensure color contrast is sufficient. Do not communicate status only with color. Add text alternatives for images and avoid hiding focus outlines without a replacement.

Resize the browser or use responsive device emulation. Check that text remains readable, buttons remain usable, and content does not require horizontal scrolling at typical mobile widths. Tools can identify some problems, but manual keyboard and screen-reader checks still matter.

## Troubleshooting

### CSS or JavaScript file is missing

Inspect the Network panel and verify the relative path from `index.html`. Check spelling and capitalization. A server can be case-sensitive even if a local filesystem is not.

### Changes do not appear in the browser

Save the file, refresh the page, and check whether a development server is watching the correct folder. Clear cache only if necessary; first confirm that the browser loaded the expected URL.

### JavaScript selector returns `null`

Check the selector spelling and whether the element exists before the script runs. Use `defer`, place the script near the end of the body, or wait for the DOM to be ready.

### A formatter changes unexpected files

Inspect project formatter settings and format only the intended files. Do not apply global formatting to a repository without reviewing the diff.

## Exercises

1. Build the three-file page shown above and run it in a browser.
2. Change the button text and verify the updated message appears after clicking.
3. Add a second semantic section with a heading and an external link that opens safely.
4. Navigate the page with the keyboard and verify the focus ring is visible.
5. Break the script filename deliberately, use the Network panel to find the failure, then fix it.

## Exercise answers

1. Create `index.html`, `styles.css`, and `app.js` in the same folder and use the shown relative paths. Open the page directly for the simple example or serve the folder locally.
2. Change the string assigned to `message.textContent`, save, refresh, and click the button. The browser should show the new text without replacing the page.
3. Use a `<section>` with a heading. For an external link, use a meaningful URL and link label; if using `target="_blank"`, include `rel="noopener noreferrer"` and explain the new-tab behavior.
4. Press Tab from the browser address bar into the page. The button should receive a visible outline from `:focus-visible`; activate it with Enter or Space.
5. Change `app.js` in the script path to a nonexistent filename. The Network panel should show a failed request. Restore the correct path and reload.

## Challenge: accessible interactive card

Create a small page that displays a product card with a name, description, price, and “Add to cart” button. Use semantic HTML, responsive CSS, and a JavaScript click handler that updates a visible status message. Test keyboard access, focus visibility, browser console, and a narrow viewport.

### Challenge solution checklist

- The document has a title, language, viewport metadata, and a logical heading.
- The action is a real `<button>` with visible focus styling.
- The status message is understandable and updates without reloading the page.
- CSS adapts to a narrow width without clipping content.
- Browser console and Network panel show no relevant errors.
- Any images include suitable alternative text and all links describe their destination.

## Key takeaways

- VS Code helps edit web files, but the browser is essential for runtime inspection.
- Keep HTML structure, CSS presentation, and JavaScript behavior clear.
- Use the project’s own package scripts and formatter configuration.
- Test keyboard operation, focus, responsive layout, and browser errors.
- Extensions add workflows; review their permissions and trustworthiness.

## References

- [HTML in VS Code](https://code.visualstudio.com/docs/languages/html)
- [CSS in VS Code](https://code.visualstudio.com/docs/languages/css)
- [JavaScript in VS Code](https://code.visualstudio.com/docs/nodejs/working-with-javascript)
- [Browser debugging in VS Code](https://code.visualstudio.com/docs/nodejs/browser-debugging)
- [MDN Learn Web Development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
