# Chapter 006: Editing Basics, Selection, and Lines

VS Code works with plain text, so its everyday editing actions apply to many kinds of files. Language support can add smarter behavior, but you can learn the editor with a simple text file. This chapter covers typing, selecting, replacing, undoing, saving, moving lines, indentation, comments, and a few settings that make editing easier to read.

## Learning goals

You will practice changing text without damaging unrelated content, selecting text with keyboard or mouse, undoing and redoing an action, moving or duplicating lines, indenting code, saving a file, using word wrap, and understanding that formatting depends on language support.

## 1. Open a practice file

Use the `vscode-tour` folder from Chapter 003 or create a new practice folder. Create a file called `editing-practice.txt` and type:

```text
First line
Second line
Third line
```

Save with `Ctrl+S` on Windows/Linux or `Cmd+S` on macOS. An unsaved-change indicator on the tab means the editor has changes not yet saved to disk. Save before closing files or changing branches in a Git workflow.

## 2. Cursor and selection basics

The cursor marks where newly typed text will appear. Click to place it, or use arrow keys to move. Hold Shift while moving to extend a selection. `Home` and `End` move to the beginning and end of a line on most common keyboard layouts; platform-specific behavior can vary. Use `Ctrl+Home` or `Cmd+Up` to move toward the start of a file, and corresponding end-of-file shortcuts when available.

### Example: replace a word safely

1. Open `editing-practice.txt`.
2. Double-click `Second` to select the word.
3. Type `Middle`.
4. Save the file.

Only the selected word should be replaced. If you accidentally select too much, press `Escape` or click to place the cursor and try again. `Ctrl+Z`/`Cmd+Z` undoes the last edit; `Ctrl+Shift+Z`/`Cmd+Shift+Z` commonly redoes it. The exact redo shortcut can be checked in Keyboard Shortcuts.

## 3. Select a word, line, or block

You can select with the mouse or keyboard. Click-drag selects a range. Hold Shift and use arrows to expand a selection. `Ctrl+L` on Windows/Linux may select the current line; use the Command Palette and search **Select Line** if the shortcut differs. To select several lines, place the cursor and extend down. In a code file, use indentation and braces as visual hints, but do not assume a selection understands syntax unless you invoke a structural selection command.

### Example: replace a complete line

Place the cursor on `Third line`, use the line-selection command, then type `Last line`. Verify the neighboring lines remain. If the command selects the line but not its newline, typing will replace only its text; behavior depends on the current selection and command. Undo immediately if the result differs from what you intended.

## 4. Insert, delete, and undo

Type at the cursor to insert text. `Backspace` deletes before the cursor; `Delete` removes after it. Selecting a range and typing replaces that range. Undo and redo are safety nets, but they are not a substitute for reviewing what changed. You can also compare a file's changes in Source Control after you initialize Git.

### Example: a controlled series of edits

Starting with `First line`, click between `First` and `line`, type `important `, and observe the result. Then press Undo once and confirm the added word disappears. Press Redo and confirm it returns. This teaches the edit history without risking a large file.

## 5. Move, copy, and duplicate lines

VS Code provides commands for moving lines up or down, copying a line, and inserting line breaks. Search the Command Palette for **Move Line Up**, **Move Line Down**, or **Copy Line Up** instead of relying on a shortcut you have not confirmed. These commands are useful for rearranging small blocks while preserving indentation.

### Example: reorder a checklist

Create:

```text
1. Open project
2. Run tests
3. Save changes
```

Place the cursor on `3. Save changes` and use Move Line Up twice. It should appear first. Undo twice to restore the original order. For multiline selections, test on a copy first so you can see whether the whole block moved as expected.

## 6. Indentation and whitespace

Indentation helps people read code and can be meaningful in some languages. VS Code shows the current indentation size and whether it uses spaces or tabs. The Status Bar's indentation item can change the file's behavior; use the command or menu to convert indentation when needed. Avoid changing formatting conventions in a shared project without checking its README, formatter, or `.editorconfig` file.

### Example: indent a block

```javascript
function greet(name) {
console.log("Hello, " + name);
}
```

Select the `console.log` line and press Tab to indent. Use Shift+Tab to outdent. The editor's formatter may later adjust indentation according to project rules. Do not use spaces and tabs randomly in the same file; they can make code alignment hard to understand.

## 7. Comments and code formatting

Comment commands depend on the file's language. For a JavaScript line, toggle line comment adds or removes `//`; in HTML, comment syntax is different. Use the Command Palette to search **Toggle Line Comment** or **Toggle Block Comment**. If the result is unexpected, check the language mode in the Status Bar.

Formatting is not the same as commenting. Format Document asks a language formatter to reformat a file; formatting may require a built-in formatter, extension, or project tool. Chapter 016 covers formatters in detail. Before formatting an unfamiliar file, consider copying it or reviewing the resulting diff.

## 8. Word wrap, whitespace, and editor readability

Word wrap shows long lines on multiple visual rows without adding newline characters to the file. Toggle it from the View menu, Command Palette, or the setting `editor.wordWrap`. This is useful for prose, logs, or narrow screens. A wrapped visual row is not a real line break. Use the status bar line number or the minimap to distinguish actual document structure.

Whitespace rendering can show spaces, tabs, and line endings. It helps when a file has inconsistent indentation or trailing spaces, but it can make a document visually busy. Learn to toggle it when diagnosing a specific problem and turn it off again if you prefer a clean view.

### Example: visually wrap a long sentence

Paste a long paragraph into a text file and toggle word wrap. The paragraph now occupies multiple screen rows; pressing `Home` and `End` moves according to editor behavior and wrapping settings. The saved text still contains its original newline structure unless you insert a newline yourself.

## 9. Auto Save and saving habits

Manual Save (`Ctrl+S`/`Cmd+S`) is easiest to reason about while learning. Auto Save can save after a delay or when focus changes; this can be convenient, but it may trigger tools or updates earlier than you expect. If a formatter runs on save, saving can modify many lines. For a shared repository, review the diff after enabling format-on-save or Auto Save.

If you close a file with unsaved changes, VS Code may ask whether to save. Read the prompt carefully. Use Save As when you need a new copy; ensure the directory and filename are correct before confirming.

## 10. Common editing mistakes

- **Replacing the wrong selection:** check the highlighted region before typing; use Undo immediately if needed.
- **Confusing wrapped rows with lines:** word wrap changes display, not file content.
- **Changing indentation without checking conventions:** inspect project settings or `.editorconfig` first.
- **Running a formatter without reviewing its effect:** compare the diff and confirm it changed formatting only.
- **Closing unsaved changes:** look for the unsaved indicator and save intentionally.
- **Assuming comments work the same in every file:** the language mode determines comment syntax.
- **Using Tab to insert a literal tab when you meant to indent code:** selection and indentation settings affect the result.

## Exercises

### Exercise 1: use Undo and Redo

Type `A B C`, replace `B` with `middle`, undo, and redo. What should the text show after each step?

### Exercise 2: wrap or newline?

After enabling word wrap, a long sentence appears on three screen rows. Did VS Code necessarily insert newline characters into the file?

### Exercise 3: comment a line

You need to comment a line in a JavaScript file but do not remember the shortcut. How can you find the appropriate command?

### Exercise 4: indentation convention

You join a project where files use four spaces but your personal default is two. What should you inspect before changing the file?

## Exercise answers

### Answer 1

Initially it is `A B C`; after replacement it is `A middle C`; Undo returns `A B C`; Redo restores `A middle C`.

### Answer 2

No. Word wrap changes the visual display. Newline characters are added only when the document is edited to insert them or a tool rewrites the file.

### Answer 3

Open the Command Palette and search for **Toggle Line Comment**. Check that the editor's language mode is JavaScript before applying it.

### Answer 4

Inspect the project's `.editorconfig`, settings, formatter configuration, and existing code conventions. Shared projects should use a consistent style.

## Challenge: safely edit a short checklist

Create a five-line checklist with inconsistent indentation. Turn on whitespace rendering and identify the inconsistent lines. Correct the indentation using the editor commands, move the last item to the top, and then undo that move. Toggle word wrap, save the file, and verify that no text was lost. Capture or write down the final content and note which actions changed text versus only changed the display.

### One possible solution

Use a copy of the checklist. Select each misindented line and use Tab or Shift+Tab until the indentation is consistent with the chosen style. Use the Command Palette's **Move Line Up** command to reorder the final item and Undo to restore it. Toggle word wrap and whitespace rendering from the Command Palette or View menu. Save with `Ctrl+S`/`Cmd+S`. Text edits and line movement change the document; word wrap and whitespace rendering change only the editor display. The exact checklist wording may vary.

## Key takeaways

- Make small edits, inspect selections, and use Undo/Redo to understand changes.
- Indentation and comments depend on language and project conventions.
- Word wrap is a visual display option, not a newline insertion tool.
- Save deliberately and review formatting or Auto Save effects before sharing changes.

## References

- [Basic Editing](https://code.visualstudio.com/docs/editing/codebasics)
- [User Interface](https://code.visualstudio.com/docs/editing/getting-started/userinterface)
- [Tips and Tricks](https://code.visualstudio.com/docs/editing/getting-started/tips-and-tricks)
- [Default Keyboard Shortcuts](https://code.visualstudio.com/docs/reference/default-keybindings)
