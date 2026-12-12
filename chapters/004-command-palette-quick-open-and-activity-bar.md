# Chapter 004: Command Palette, Quick Open, and Activity Bar

VS Code has many commands, views, and files. You do not need to memorize every menu or shortcut. Learn three navigation tools instead: the **Command Palette** finds actions, **Quick Open** finds files and recent editors, and the **Activity Bar** switches between major views. Together they make the editor easier to use with either keyboard or mouse.

## Learning goals

By the end, you will know how to open and search the Command Palette, distinguish it from Quick Open, find files by partial name, jump to a line or symbol, switch workbench views, and discover shortcuts from the UI.

## 1. The Command Palette

The Command Palette searches commands that VS Code and installed extensions contribute. On Windows and Linux, press `Ctrl+Shift+P` or `F1`; on macOS, press `Cmd+Shift+P`. You can also choose **View > Command Palette**. Start typing a verb or feature name, use the arrow keys to select a result, and press Enter. The displayed keybinding, if any, helps you learn a shortcut.

Commands are actions: open a view, change a setting, format a document, start debugging, or install an extension. If you type `>` at the beginning of the input, you explicitly search commands. In the regular Command Palette this command mode is commonly active already. The palette is usually more reliable than guessing a shortcut because it shows the command name and can reveal whether an extension provides it.

### Example: open the integrated terminal

1. Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS).
2. Type `Terminal: Create New Terminal`.
3. Select the command and press Enter.
4. Type `pwd` on macOS/Linux or `Get-Location` in PowerShell to see the current directory.

The precise terminal command list may change as extensions are installed. Search for `terminal` to see commands available in the current setup.

### Example: find an unfamiliar command

Suppose you want to show the minimap. Instead of opening settings and guessing the exact setting name, search the Command Palette for `minimap`. A command that toggles the minimap may appear; if not, search Settings for the word “minimap.” The important practice is to search by the user-facing concept and inspect results before selecting one.

## 2. Quick Open is for files and editors

Quick Open is commonly opened with `Ctrl+P` on Windows/Linux or `Cmd+P` on macOS. It is primarily a fast file picker. Type part of a file name; VS Code fuzzy-matches project files and recent items. You do not need to type a full path. Use Up and Down to select a result, then Enter to open it.

### Example: find a deeply nested file

Imagine the workspace contains:

```text
shop/
  src/
    components/
      CartSummary.tsx
  tests/
    CartSummary.test.tsx
```

Press `Ctrl+P` and type `cart sum`. Quick Open can match `CartSummary.tsx` even though the folder is nested. Type more characters such as `test` to narrow the result to the test file. This is often faster than clicking each folder in Explorer.

Quick Open can also help you move among recently opened editors. Repeating its shortcut may cycle through recent editors, depending on current focus and settings. If you want to understand the folder context, use Explorer; if you know the file name, Quick Open is usually faster.

## 3. Jump to a line or symbol

You can use Quick Open and navigation commands to jump to more than a file:

- `Ctrl+G` / `Cmd+G` opens the Go to Line action. Enter a line number to move the cursor.
- `Ctrl+Shift+O` / `Cmd+Shift+O` opens the current file's symbol picker when the language service provides symbols.
- `Ctrl+T` / `Cmd+T` searches workspace symbols when language support provides them.
- `Ctrl+P` / `Cmd+P` opens a file by name.

Language-aware symbols depend on the file type, installed language support, and whether the project can be analyzed. A plain text file has no function or class outline unless an extension or language service recognizes its contents.

### Example: go to a line

Open a file with at least 40 lines, press `Ctrl+G`, type `25`, and press Enter. The cursor moves to line 25. Some commands allow a line and column separated by a colon, such as `25:8`; check the prompt's behavior in your version. A Go to Line action is helpful when a compiler error or review comment points to a specific line.

### Example: find a function

Open a source file that contains several functions. Press `Ctrl+Shift+O` and type a function name. Choose it to jump to its definition. If the list is empty, check that the file's language mode is correct and that suitable language support is installed. Do not confuse this with a text search: symbol navigation understands code structure; text search looks for characters.

## 4. The Activity Bar and views

The Activity Bar is a strip of icons used to switch between workbench views. Common views include Explorer, Search, Source Control, Run and Debug, and Extensions. Select a view to display it in a side bar. Many views can be moved or hidden, and extensions can add more views. Therefore, the exact icon order may vary.

Right-click the Activity Bar or use **View > Appearance** to show, hide, or reposition relevant UI areas. If you accidentally close a view, use the Command Palette and search for the view name, for example `View: Show Explorer` or `View: Show Extensions`. The actual command label can differ slightly, so search `Explorer` or `Extensions` if the full phrase is not shown.

### Example: switch between Explorer and Source Control

Open a folder that is a Git repository. Select Explorer to view files, then select Source Control to review changed files. Return to Explorer to continue browsing. Switching views does not discard an edit. The Source Control view and Git CLI operate on the same repository; they are different interfaces to related operations.

## 5. Search, Quick Open, and the Palette compared

These tools may all have a search box, but each has a different purpose:

| Tool | Use it to | Example |
| --- | --- | --- |
| Command Palette | Run a command | Toggle the Panel |
| Quick Open | Open a file or recent editor | Find `CartSummary.tsx` |
| Search view | Find text inside files | Find every use of `cartTotal` |
| Explorer | Browse folder structure | See whether a file is under `src` or `tests` |
| Go to Line / Symbol | Move within source | Jump to line 25 or a function |

If you type a word and get too many results, first ask: am I searching for a file name, file contents, a command, or a code symbol? Choose the matching tool instead of repeatedly adjusting the wrong search box.

## 6. Use keyboard and mouse together

The keyboard is fast for repeated navigation, while the mouse is useful for discovering visual structure. Start by using the mouse to identify Explorer, Search, and Source Control. Then use shortcuts when the action becomes familiar. If a shortcut is different on your platform, search the command in the Command Palette or open Keyboard Shortcuts and inspect the current binding.

You can change shortcuts later, but avoid remapping everything during your first week. Default keybindings match documentation and tutorials. When a key does not work, possible causes include a platform difference, a keyboard layout, an extension's keymap, or another application intercepting the combination.

## 7. Practical navigation routine

1. Use Quick Open for a file you know by name.
2. Use Explorer when you need to see where that file belongs.
3. Use Search when you want to find text within many files.
4. Use Go to Line when an error references a line number.
5. Use Go to Symbol when you know a function or class name.
6. Use the Command Palette when you want an action but do not know its command or shortcut.

This routine keeps navigation predictable and reduces unnecessary clicking.

## 8. Common mistakes

- **Using Quick Open to search code text:** use the Search view for text inside files.
- **Using the Palette to browse folders:** Explorer or Quick Open is better for files.
- **Assuming symbols always appear:** symbol lists depend on language support and valid project context.
- **Clicking a result without checking its label:** inspect whether it is a command, a file, or a setting before pressing Enter.
- **Thinking a hidden view is deleted:** the view is usually just hidden or moved; search for it through the Palette or View menu.
- **Memorizing every shortcut at once:** learn the few actions you use most, and look up the rest as needed.

## Exercises

### Exercise 1: choose the navigation tool

You know a file is called `checkout.test.ts`, but not its folder. Which tool should you try first?

### Exercise 2: search a value

You want to find every file containing `API_BASE_URL`. Should you use Quick Open, Search, or the Command Palette?

### Exercise 3: find a command

You want to hide the Panel but do not know the shortcut. What is the quickest discovery method?

### Exercise 4: locate a function

You know the name of a function in the current JavaScript file. Which navigation command may take you to its definition?

## Exercise answers

### Answer 1

Use Quick Open (`Ctrl+P` or `Cmd+P`) and type part of the file name. Explorer is useful if you want to inspect the containing folder after opening it.

### Answer 2

Use the Search view. It searches file contents across the workspace. Quick Open searches for files, not arbitrary text inside them.

### Answer 3

Open the Command Palette and search for `Toggle Panel` or `Panel`. Select the relevant command; the Palette can also show its keybinding.

### Answer 4

Use Go to Symbol (`Ctrl+Shift+O` / `Cmd+Shift+O`) if language support recognizes the file. Quick Open plus `@` can also show symbol navigation in some workflows. The official shortcut reference can confirm the current binding.

## Challenge: navigate a sample workspace without Explorer clicks

Create these files: `src/app.js`, `src/helpers.js`, and `tests/app.test.js`. Add a function named `formatTitle` in `helpers.js` and a reference to it in `app.js`. Then practice: open each file with Quick Open, search for `formatTitle` across the workspace, jump to its definition using symbol navigation, and open the Command Palette to show the Terminal. Finally use the Activity Bar to return to Explorer.

### One possible solution

From a terminal:

```powershell
New-Item -ItemType Directory -Force src, tests | Out-Null
Set-Content src/helpers.js 'export function formatTitle(value) { return value.trim(); }'
Set-Content src/app.js 'import { formatTitle } from "./helpers.js"; console.log(formatTitle(" hello "));'
Set-Content tests/app.test.js 'const title = "hello"; console.log(title);'
```

Open the workspace folder. Press `Ctrl+P`, type `helpers`, and open `helpers.js`. Use Search to look for `formatTitle`. Put the cursor on the imported function name and use Go to Definition if JavaScript language support resolves it; alternatively open the symbol picker and select the definition. Open the Command Palette and search for `Terminal: Create New Terminal`. Select Explorer on the Activity Bar to return to the tree. This solution is illustrative; symbol navigation can require the appropriate project context and language service.

## Key takeaways

- The Command Palette runs actions; Quick Open finds files; Search finds text.
- Go to Line and Go to Symbol help you move inside source code.
- The Activity Bar switches views, and views can be hidden or moved without deleting project data.
- Learn shortcuts gradually and confirm platform-specific bindings in your installation.

## References

- [User Interface and Command Palette](https://code.visualstudio.com/docs/editing/getting-started/userinterface)
- [Tips and Tricks: Quick Open](https://code.visualstudio.com/docs/editing/getting-started/tips-and-tricks)
- [Code Navigation](https://code.visualstudio.com/docs/editing/editingevolved)
- [Default Keyboard Shortcuts](https://code.visualstudio.com/docs/reference/default-keybindings)
- [Keyboard Shortcuts customization](https://code.visualstudio.com/docs/configure/keybindings)
