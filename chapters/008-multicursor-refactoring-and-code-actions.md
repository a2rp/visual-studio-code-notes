# Chapter 008: Multi-Cursor, Refactoring, and Code Actions

Editing the same pattern in several places does not always require repeated typing. VS Code supports multiple cursors, selections of repeated text, and language-aware refactoring. These features can save time, but broad edits are easy to over-apply. Work on a small sample, inspect every cursor or preview, and use Undo when the result is not what you intended.

## Learning goals

You will learn to add cursors, edit repeated text in parallel, select all occurrences of a word, create a column selection, distinguish text editing from semantic refactoring, use code actions and quick fixes, and safely review a bulk change.

## 1. What a multi-cursor is

A multi-cursor places more than one insertion point in a document. Typing then appears at every cursor. VS Code shows the primary cursor and the additional cursors. Each cursor can have a selection; typing replaces those selected ranges. Multi-cursor editing is useful when similar lines have the same structure, but it does not understand that the selected text has the same meaning in a program.

### Example: add a prefix to several lines

Start with:

```text
apple
banana
cherry
```

Place the cursor at the beginning of `apple`. Hold `Alt` and click at the beginning of the other two lines on Windows/Linux (macOS commonly uses `Option`+click). Three cursors should appear. Type `- ` once. Each line receives the prefix. If clicking creates a selection or moves the wrong cursor, undo and use a keyboard command or search-based selection instead.

Multi-cursor gestures can conflict with operating-system or graphics-driver shortcuts. You can inspect or change the `editor.multiCursorModifier` setting. The default modifier and exact gesture can vary by platform and settings; use the Keyboard Shortcuts editor to find commands such as **Add Cursor Above** or **Add Cursor Below**.

## 2. Add cursors with keyboard commands

Place the cursor on a repeated word and use **Add Selection To Next Find Match** (often `Ctrl+D`/`Cmd+D`) to select the next occurrence. Repeat to add another match. Use **Select All Occurrences of Find Match** (commonly `Ctrl+Shift+L`/`Cmd+Shift+L`) to select all matching occurrences. Search the Command Palette if shortcuts differ.

### Example: rename repeated text in a text document

Given:

```text
color: blue
background: blue
border: gray
```

Select the word `blue`, then add the next matching occurrence. Type `navy`. Both matching words change. The editor performs a textual edit; it does not know whether those words are CSS values, prose, or identifiers. Review the file before saving.

When selecting multiple matches, watch the highlighted ranges before typing. If one match should not change, press the shortcut to skip or remove that selection, or use Search and Replace with exclusions. Multi-cursor edits are manual precision tools, not a substitute for semantic rename.

## 3. Column and box selection

Column selection selects a rectangular block across lines. It can be helpful when text is aligned in columns or when adding a repeated prefix. You can create it with a modifier-drag gesture or keyboard selection commands; platform-specific gestures differ. The Command Palette and Keyboard Shortcuts can help find **Column Selection Mode** or related commands.

### Example: align labels

```text
Name       Mina
City       Jaipur
Language   English
```

If the values are in a consistent vertical column, a box selection can place cursors before `Mina`, `Jaipur`, and `English` at once. Typing `- ` inserts a marker in each row. This works best when indentation and spacing are predictable. For structured data such as CSV, use a tool that understands the data format rather than relying on visual alignment.

## 4. When to use semantic Rename Symbol

For a code identifier, prefer **Rename Symbol** when language support provides it. A semantic rename can understand a variable, class, method, or function and update its references. Multi-cursor or Search/Replace only changes selected text. Semantic rename is not perfect: generated code, dynamic languages, reflection, or incomplete project context can make references difficult to find. Review the rename preview and run tests afterward.

### Example: distinguish an identifier from prose

```javascript
const userName = "Mina";
console.log(userName); // Show the userName value
```

If you want to change the variable identifier to `displayName`, use Rename Symbol on the code variable. A plain text replacement could also alter the comment. Inspect the preview, apply the rename, then search the project for old references to confirm none were missed.

## 5. Refactorings and code actions

A **refactoring** changes code structure while aiming to preserve behavior—for example, renaming a symbol, extracting a function, or moving code. A **code action** is a suggested operation from the language service or extension. A quick fix may resolve a diagnostic; a refactoring may improve structure. A lightbulb or menu indicator can show available actions near the cursor or problem.

The set of actions depends on language support and project state. Some may be provided by built-in language features; others come from extensions. Always understand the proposed change before applying it, especially when an action modifies several files.

### Example: inspect a quick fix

If a linter reports an unused import, place the cursor on the diagnostic and open the code actions menu (commonly `Ctrl+.`/`Cmd+.`). Inspect suggestions such as removing the unused import. Apply one action and review the diff. If the code action changes behavior or removes more than the import, undo and investigate the diagnostic.

## 6. Extract code carefully

An extraction refactoring may move selected statements into a function or variable. It can improve clarity when code has a distinct job. Before extraction, check what data the block reads, what it changes, and whether the extracted scope can access those values. Afterward, compare behavior and run relevant tests.

### Example: extract repeated formatting

Before:

```javascript
const first = user.firstName.trim().toUpperCase();
const second = admin.firstName.trim().toUpperCase();
```

If the language service offers an extraction or refactoring action, you might extract the repeated operation to `formatFirstName`. An alternative is to create the function manually:

```javascript
function formatFirstName(person) {
  return person.firstName.trim().toUpperCase();
}
```

Then call it for each object. Check that `person.firstName` is always a string; otherwise, add validation. A refactoring tool can help with mechanics, but it cannot decide whether your domain rule is correct.

## 7. Safe bulk-edit workflow

1. Save or commit a clean checkpoint before a large change.
2. Make the smallest selection that expresses your intent.
3. Confirm every cursor and selected range visually.
4. Apply the edit or accept a refactoring preview.
5. Inspect the diff and search for remaining old names.
6. Run tests, formatting, or build checks appropriate to the project.
7. Undo or revert if unexpected unrelated changes appear.

For a text-only file, search/replace can be appropriate. For a code symbol, use semantic rename if available. For a structured format, consider a parser-aware editor.

## 8. Common mistakes

- **Typing with too many cursors:** inspect all insertion points before changing text.
- **Using text replacement for an identifier:** comments and strings may be changed too.
- **Assuming a refactoring is correct by definition:** review the preview and test behavior.
- **Selecting every repeated match when only some are intended:** add matches one at a time or exclude the unwanted occurrence.
- **Using box selection on irregular text:** alignment may be visual rather than structural.
- **Ignoring a keybinding conflict:** verify commands in the Keyboard Shortcuts editor.

## Exercises

### Exercise 1: add a prefix

How can you add `# ` to the beginning of five adjacent lines without typing the prefix five times?

### Exercise 2: choose a rename method

You are renaming a function used in several source files. Which tool is preferable to replacing every matching word as text?

### Exercise 3: inspect a code action

A quick fix offers two suggestions. What should you do before selecting one?

### Exercise 4: avoid unintended matches

In a document, `blue` appears in a sentence and as a CSS property value. You only want to change the CSS value. Is Select All Occurrences automatically safe?

## Exercise answers

### Answer 1

Create a cursor at the start of each line using a column selection or Add Cursor Above/Below, verify five cursors are present, then type `# ` once. The exact gesture depends on the platform and settings.

### Answer 2

Use Rename Symbol from language-aware support, inspect the change preview, and then run relevant tests. It understands code references better than plain text replacement.

### Answer 3

Read what each suggestion changes, check the affected files or preview, and select the action that matches your intent. Review the diff afterward.

### Answer 4

No. Select All Occurrences is textual and may select both. Use a narrower selection, a scoped search, or an editor feature that understands the file structure.

## Challenge: normalize a set of labels

Create a text file with eight lines, each containing a fruit name. Use multi-cursor editing to add `- ` to every line. Then change only two occurrences of `apple` to `green apple`. Add a ninth line using a line-copy command. Review the final text and undo one action, then redo it.

### One possible solution

Use Alt/Option+click at the beginning of each line or create a box selection, confirm eight cursors, and type `- `. Search for `apple`, then use Add Selection to Next Find Match to select only the intended two occurrences; type `green apple`. Move to the desired line and use Copy Line Down. Review all lines, save, and inspect for accidental duplicate prefixes. Press Undo once and Redo once to verify the editor's change history. Another valid solution uses Search/Replace with a carefully scoped selection.

## Key takeaways

- Multi-cursor edits multiple text locations at once; it does not understand code meaning.
- Rename Symbol and code actions can use language information, but their previews still need review.
- Save a checkpoint, inspect selections, review diffs, and test after bulk refactoring.
- Use a format-aware tool when the data structure matters more than visual alignment.

## References

- [Basic Editing and multi-cursor](https://code.visualstudio.com/docs/editing/codebasics)
- [Code Navigation and refactoring](https://code.visualstudio.com/docs/editing/editingevolved)
- [Keyboard Shortcuts](https://code.visualstudio.com/docs/configure/keybindings)
- [Default Keyboard Shortcuts](https://code.visualstudio.com/docs/reference/default-keybindings)
