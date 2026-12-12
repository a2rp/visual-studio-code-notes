# Chapter 016: Formatting, Linting, and Diagnostics

Formatting, linting, and diagnostics all make code easier to maintain, but they answer different questions. A **formatter** changes layout consistently. A **linter** checks code against rules and reports suspicious patterns. A **diagnostic** is a message from a language service or tool. VS Code provides commands and a place to display results; the actual behavior depends on built-in language support, extensions, project configuration, and external tools.

## Learning goals

You will learn to format a document or selection, choose a default formatter, configure format-on-save carefully, understand lint rules and Problems messages, use quick fixes, separate style from correctness, and investigate why a formatter or linter is missing.

## 1. Format a document

Open a source file and search the Command Palette for **Format Document**. A common Windows shortcut is `Shift+Alt+F`; macOS and Linux keybindings differ. VS Code may ask you to choose a default formatter when more than one is available. Select a formatter that matches your project's conventions, then inspect the changes.

Some languages have built-in formatting support. Other languages need an extension or an external formatter. The formatter may read project configuration such as `.editorconfig`, a tool-specific config file, or workspace settings. A correctly selected formatter can still fail if dependencies are missing or the file has invalid syntax.

### Example: format a small JavaScript file

Before:

```javascript
function greet(name){const message="Hello, "+name;return message}
```

Run Format Document. A formatter may turn it into:

```javascript
function greet(name) {
  const message = "Hello, " + name;
  return message;
}
```

The exact result depends on formatter rules. Formatting should change layout, not program meaning, but inspect the diff rather than assuming every tool is perfect.

## 2. Format a selection and choose a formatter

Format Selection applies a formatter to highlighted text when the language provider supports range formatting. If a selection cannot be formatted, try Format Document or check the formatter's capabilities. A formatter ID can be set with `editor.defaultFormatter` globally or for a specific language. Use the Settings editor to find the ID and confirm it is installed.

### Example: language-specific format-on-save setting

```jsonc
{
  "[javascript]": {
    "editor.defaultFormatter": "publisher.formatter-extension",
    "editor.formatOnSave": true
  }
}
```

The publisher ID is a placeholder, not a real recommendation. Replace it with the formatter you deliberately installed, or omit the defaultFormatter key if the editor can choose correctly. For a team project, prefer checked-in formatter configuration and documented setup over personal assumptions.

## 3. Format on save

`editor.formatOnSave` can run the formatter whenever a file is saved. This is convenient when the project expects a single style, but it may produce many changes or conflict with another tool. Test it on one file, check the diff, and verify your language-specific settings.

Format-on-save is different from Auto Save. Auto Save determines when a file is saved; format-on-save runs a formatter in response to a save. If both are enabled, edits can be formatted after focus changes or delays. Understand this interaction before applying it to a large project.

### Example: avoid a formatter battle

Your project has a formatter extension and a linter extension that both organize imports. If both run automatically, imports may reorder repeatedly. Choose one tool to own formatting and one clearly defined action for import organization. Turn off duplicate save actions, format a sample file, and run the project's documented command-line formatter to compare results.

## 4. What a linter does

A linter checks code against rules. Rules can identify unused variables, suspicious comparisons, inconsistent patterns, accessibility concerns, or project-specific conventions. A linter does not usually rewrite every file by itself. Some linters offer autofix actions, but review those changes like any bulk edit.

VS Code may not include a linter for a language by default. You may need an extension plus the linter package and project configuration. Follow the project's README and tool documentation. If an extension says a package is missing, install it in the project using the package manager recommended by that tool—not an unrelated global install unless the docs explicitly say so.

### Example: interpret a lint warning

```javascript
function makeMessage(name) {
  const unusedValue = 10;
  return `Hello, ${name}`;
}
```

A linter might warn that `unusedValue` is never used. The program can still run. The warning asks you to remove dead code or explain why it is intentionally present. Do not disable the whole linter just to silence one message; understand the rule first.

## 5. Problems and diagnostic sources

The Problems view collects errors, warnings, and informational messages from language services, compilers, linters, and extensions. Each problem may include a source, code, location, and severity. Select an item to open its source location. The same file can show diagnostics from more than one tool.

### Example: tell a syntax error from a style warning

If a language service reports a missing closing brace, that may prevent parsing or compilation. If a linter reports a line is too long, the code may still compile. Check the source and severity in Problems, then run the project's build or test command to verify actual behavior. Keep code-quality rules, build correctness, and runtime correctness conceptually separate.

## 6. Code Actions and quick fixes

When a diagnostic or selection has an available action, VS Code may display a light bulb. Use the Code Actions/Quick Fix command (commonly `Ctrl+.` on Windows/Linux or `Cmd+.` on macOS) to inspect suggestions. Actions can fix an issue, organize imports, or perform a refactoring. A fix can be applied automatically on save through `editor.codeActionsOnSave` when supported.

Current VS Code versions support values such as `explicit`, `always`, and `never` for code actions on save, but check the documentation matching your version and the action provider. Project settings and extensions may influence which actions are available.

### Example: inspect a quick fix

Place the cursor on an unused import warning and open Code Actions. If the provider offers “Remove unused import,” check that it removes only the import you do not need. After applying it, inspect the diff and rerun the build or linter. If there is no light bulb, the cursor may not be on the diagnostic or the language provider may not offer a fix.

## 7. Formatter, linter, and compiler compared

| Tool | Main question | Typical result |
| --- | --- | --- |
| Formatter | How should code be laid out? | Rewrites whitespace and style consistently |
| Linter | Does code violate selected rules or look suspicious? | Warnings, errors, or optional fixes |
| Compiler | Can source be translated according to the language/toolchain? | Build output or compile errors |
| Tests | Does behavior match expected cases? | Pass/fail assertions |

Do not expect a formatter to validate business logic, or a linter to prove that a program is correct. Use the right tool for the question.

## 8. Troubleshoot formatting and linting

- **No formatter available:** check language mode and install/configure a formatter extension or tool.
- **Multiple formatters compete:** set a default formatter for the language and remove duplicate format-on-save actions.
- **Formatter changes too much:** inspect project configuration, run on a copy, and compare the diff.
- **Lint output absent:** confirm the linter extension and package are installed, enabled, and configured for this workspace.
- **Wrong file settings:** check user/workspace scope and language-specific settings.
- **Quick fix missing:** place the cursor on the diagnostic and verify the provider offers an action.
- **Build disagrees with Problems:** identify which tool produced each result and run the project's official command.

## Exercises

### Exercise 1: choose the right tool

You want consistent indentation and spacing across source files. Which tool should you configure?

### Exercise 2: identify a linter's role

A warning says a variable is unused, but the program compiles. What type of tool likely produced it?

### Exercise 3: formatter conflict

Two extensions format a file differently on save. Name two steps to resolve the conflict.

### Exercise 4: code action

You see a diagnostic but no light bulb. What should you check before assuming VS Code is broken?

## Exercise answers

### Answer 1

Configure a formatter for the language or project. A formatter standardizes layout; a linter can enforce additional rules.

### Answer 2

A linter or language service likely produced it. Inspect the diagnostic source to identify the exact provider.

### Answer 3

Choose a single default formatter for the language, and disable duplicate format-on-save behavior or competing formatters. Then test and compare the output.

### Answer 4

Move the cursor onto the diagnostic, open Code Actions manually, and verify the language provider or extension supports a fix for that message.

## Challenge: set up a predictable formatting workflow

In a practice JavaScript project, install one formatter and one linter only if the project needs them. Create intentionally inconsistent formatting and a simple lint issue. Run Format Document, inspect the diff, fix the lint issue, and rerun the linter/build. Enable format-on-save for the practice workspace, save another file, and verify the exact changes. Document which tool is responsible for formatting and which tool reports diagnostics.

### One possible solution

Choose the formatter and linter named by the project's README or configuration. If none exists, select tools from trusted publishers and follow their official setup instructions. Run the formatter manually first and inspect the diff. Resolve one lint issue, run the linter again, then add a workspace-scoped `editor.formatOnSave` setting and test one file. If the formatter changes unrelated code, revert the experiment and adjust its configuration. The key result is that formatting has one clear owner and diagnostics can be traced to a named tool.

## Key takeaways

- Formatters change layout; linters report rule violations; compilers and tests answer different questions.
- Select one default formatter per language and review format-on-save behavior.
- Identify the source of a diagnostic before acting on it.
- Code Actions are optional suggestions; preview and test their effects.

## References

- [Basic Editing: Formatting](https://code.visualstudio.com/docs/editing/codebasics)
- [Refactoring and Code Actions](https://code.visualstudio.com/docs/editing/refactoring)
- [User and Workspace Settings](https://code.visualstudio.com/docs/configure/settings)
- [JavaScript in VS Code](https://code.visualstudio.com/docs/languages/javascript)
