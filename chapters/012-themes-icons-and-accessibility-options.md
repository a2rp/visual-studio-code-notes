# Chapter 012: Themes, Icons, and Accessibility Options

Themes change how VS Code looks; they do not change what your program does. Color themes adjust editor and interface colors, while file icon themes change the symbols used for files and folders. A comfortable visual setup can reduce eye strain and make code easier to scan. Accessibility settings can improve readability, contrast, motion, and keyboard use. This chapter introduces safe customization and distinguishes visual preference from code behavior.

## Learning goals

You will learn to choose a color theme, distinguish color themes from file icon themes, install and evaluate a theme extension, use editor zoom and font settings, test contrast and syntax colors, and find accessibility options without changing project files.

## 1. Color theme versus file icon theme

A **color theme** defines colors for the workbench and editor tokens such as keywords, strings, comments, and diagnostics. A **file icon theme** changes the icons shown next to filenames in Explorer and tabs. These are separate choices. You may choose a dark color theme and a different icon theme—or no file icon theme at all.

Open the Command Palette and search **Preferences: Color Theme**. Use the arrow keys to preview themes before selecting one. To change file icons, search **Preferences: File Icon Theme**. The exact command names are discoverable through the palette and current documentation.

### Example: compare the same source in two themes

Open a JavaScript file that contains a keyword, a string, a comment, and an error diagnostic. Preview a light theme and a dark theme. Notice whether the syntax categories are easy to distinguish and whether selected text, warnings, and cursor position remain visible. Switch back if the preview is harder to read. The file itself does not change when you switch themes.

## 2. Install a theme extension thoughtfully

Many themes are distributed as extensions from the Visual Studio Marketplace. Search the Extensions view for a color theme, read its description and publisher, and inspect its update history and user feedback. Install a well-maintained theme from a publisher you trust. Then choose it from Preferences: Color Theme.

Extensions are executable software that can run in the editor environment. A theme usually focuses on appearance, but still evaluate the publisher and the extension's access according to your organization's policy. Avoid installing multiple themes that solve the same need; disable or uninstall themes you no longer use.

### Example: evaluate a theme in a project

Use a practice project rather than a critical production file. Preview the theme with several file types: source code, Markdown, JSON, and a file with diagnostic squiggles. Confirm comments are not too dim, strings are distinct, and selection highlights are visible. If syntax color looks plain, language support may be missing; a theme cannot add language intelligence by itself.

## 3. File icons and product icons

File icon themes help recognize types such as folders, Markdown files, images, or source files. They are a visual aid, not a reliable substitute for reading file extensions. Product icons affect interface controls such as buttons and view icons, where supported. These themes may be built in or provided by extensions. If icons are confusing or visually noisy, return to a simpler theme from the palette.

### Example: identify a file by both icon and name

Create `README.md`, `app.js`, and `settings.json`. In Explorer, notice their icons under the current file icon theme. Then choose a different file icon theme and compare. The names and file contents remain the source of truth; icons may be missing or misleading for uncommon extensions.

## 4. Editor font, zoom, and readability

Use Settings to adjust editor font size (`editor.fontSize`), line height, font family, and zoom. Font settings are usually personal User preferences. A larger font or line height can improve comfort, especially on a projector or high-density display. `Ctrl++`/`Cmd++` may zoom the whole workbench, depending on keybindings; changing editor font size is more targeted. Search Settings for the exact option rather than guessing.

### Example: make code readable on a small screen

Open Settings, search `editor.fontSize`, and increase it a little. Then search `editor.lineHeight` if lines still feel cramped. Compare the editor with the Terminal and Settings view: font-size settings may affect different regions differently. Use the workbench zoom control if the whole interface needs adjustment. Reset a setting from its gear menu if you lose your preferred value.

## 5. Contrast and syntax colors

Good contrast helps users distinguish content from background, but maximum contrast is not always comfortable. Look at the editor, menus, selected text, cursor, disabled controls, error/warning colors, and terminal. If you use syntax highlighting, ensure similar tokens remain distinguishable without relying only on color. Other visual cues—font style, underlines, labels, and structure—can help.

Some themes offer high-contrast variants. Operating-system accessibility settings may also influence VS Code. Consult the current [Accessibility documentation](https://code.visualstudio.com/docs/editor/accessibility) for available screen-reader and editor options. Test your setup in the actual environment where you work, rather than judging a screenshot alone.

## 6. Minimap, rulers, and visual guides

The minimap shows a compact preview of a file. It can help scan a long file but may be distracting or too small to read. Toggle it with the `editor.minimap.enabled` setting. Rulers add vertical guides at chosen columns; indentation guides and bracket-pair guides help show structure. Search settings by name, and enable only visual guides that solve a problem for you.

### Example: use a ruler for long lines

In Settings JSON, you might add:

```json
{
  "editor.rulers": [80, 100],
  "editor.minimap.enabled": false
}
```

This displays vertical rulers and hides the minimap. Rulers are visual reminders, not strict line-length enforcement. A formatter or linter can enforce a project's style if configured separately.

## 7. Color is not the only signal

Color themes should not be the only way to understand state. Problems should have descriptions and locations, not only red squiggles. Source Control should show text labels and diffs, not just color. If a diagnostic is difficult to see, adjust the theme or use accessibility features. For screenshots, teaching materials, or pair programming, choose a theme that remains clear at the size and contrast of the display.

## 8. Accessibility options

VS Code includes options for screen readers, keyboard navigation, high contrast, editor focus, and reduced motion, with details that can change over time. Settings such as `editor.accessibilitySupport` can influence editor behavior. The Status Bar may indicate screen-reader mode. Use the Command Palette to search accessibility commands or review the official accessibility documentation.

### Example: test keyboard access

Close the mouse for a minute. Use `Tab` and `Shift+Tab` to move focus through the window, the Command Palette to open a view, and arrow keys to select an item. Notice whether the focused control is visible. If you use a screen reader, enable or confirm screen-reader support according to the documentation for your platform and assistive technology.

## 9. Keep customizations manageable

Use a small number of intentional changes. If the editor becomes visually confusing, reset the theme first, then review font, zoom, and guides separately. Profiles can keep visual settings for a presentation or class apart from everyday work. A theme choice is usually personal; avoid committing a theme preference as a workspace setting unless the team has a clear reason.

## Common mistakes

- **Thinking a theme installs a compiler or language service:** themes change appearance only.
- **Confusing file icon theme with color theme:** they control different visuals.
- **Installing many appearance extensions:** keep the extensions you use and trust.
- **Making the font small to fit more code:** readability is more important than the number of visible lines.
- **Treating a ruler as an enforced limit:** it only marks a visual column.
- **Assuming red/green color is enough:** keep labels, text, and diagnostics understandable without color alone.
- **Committing personal visual settings to a shared workspace:** use User settings unless the project specifically needs them.

## Exercises

### Exercise 1: identify the theme type

Which theme changes syntax colors? Which changes file icons in Explorer?

### Exercise 2: inspect the preview

Name four elements you should check when deciding whether a theme is readable.

### Exercise 3: visual or enforced?

Does an editor ruler at column 100 prevent someone from typing past column 100?

### Exercise 4: choose settings scope

You prefer a larger font in every project. Should you normally put it in User settings or Workspace settings?

## Exercise answers

### Answer 1

A color theme changes syntax and workbench colors. A file icon theme changes file and folder icons in Explorer.

### Answer 2

Check comments, strings, selected text, error/warning diagnostics, cursor visibility, menus, and terminal contrast. Any four of these are acceptable.

### Answer 3

No. A ruler is a visual guide. A linter or formatter would be needed for enforcement.

### Answer 4

Use User settings because the preference should apply across projects. Use Workspace settings for a deliberate project-wide convention.

## Challenge: build a readable teaching profile

Create a profile named `Teaching`. Choose a theme with clear contrast, increase editor font size, enable a ruler, and test it with source code, Markdown, and a terminal. Confirm you can see the cursor and selected text, and navigate the UI by keyboard. Then switch back to your normal profile and verify that the teaching appearance does not affect unrelated work.

### One possible solution

Use the Profiles editor to create `Teaching`. Use Preferences: Color Theme to preview a built-in theme, and choose one that clearly separates code tokens and diagnostics. Set `editor.fontSize` to a comfortable value and `editor.rulers` to `[80]` in that profile's settings. Open sample source and Markdown files, toggle the integrated terminal, and check contrast and focus indicators. Use keyboard navigation to move among views. Switch to Default Profile and confirm its previous appearance remains. The exact theme and font size are personal choices; visible focus, readable text, and separation of diagnostics are the goals.

## Key takeaways

- Color themes, file icon themes, and product icon themes control different visual layers.
- Font, contrast, focus, and accessibility options should make the editor usable, not merely decorative.
- Rulers and minimaps are visual aids; they do not change or enforce code rules.
- Keep personal appearance preferences in your profile or User settings.

## References

- [Color Themes](https://code.visualstudio.com/docs/configure/themes)
- [User Interface](https://code.visualstudio.com/docs/editing/getting-started/userinterface)
- [Accessibility in VS Code](https://code.visualstudio.com/docs/editor/accessibility)
- [User and Workspace Settings](https://code.visualstudio.com/docs/configure/settings)
