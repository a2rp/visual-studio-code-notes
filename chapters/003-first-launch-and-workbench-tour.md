# Chapter 003: First Launch and Workbench Tour

When VS Code opens, the window may show a Welcome page, a recently used project, or the files you last had open. This chapter turns that first impression into a simple map. You will learn which area contains files, where commands are found, how to open a project folder, and how to restore a comfortable layout. The purpose is not to memorize every icon. It is to know how to find the feature you need.

## Learning goals

By the end, you can describe the main workbench areas, open a folder and create a file, distinguish the editor from the panel and sidebars, use the Command Palette to find actions, understand the status bar, and recover the default layout if the window becomes confusing.

## 1. The workbench at a glance

The VS Code application window is called the **workbench**. Its default layout has a main editor region, a Primary Side Bar, the Activity Bar, a bottom Panel, and a Status Bar. Depending on version and settings, you may also see a Secondary Side Bar, title bar controls, tabs, breadcrumbs, or AI-related views. The [official User Interface guide](https://code.visualstudio.com/docs/editing/getting-started/userinterface) describes the current layout.

| Area | What it is for | Typical example |
| --- | --- | --- |
| Editor | Read and change the current file | Edit `README.md` |
| Primary Side Bar | Show a project or tool view | Browse files in Explorer |
| Activity Bar | Switch between views | Select Search or Extensions |
| Panel | Show supporting tools | Open a terminal or Problems list |
| Status Bar | Show context and quick controls | Check language mode or line number |
| Command Palette | Find and run commands | Search “Toggle Terminal” |
| Secondary Side Bar | Display another view beside the editor | Keep Chat or another view visible |

The Activity Bar usually appears on the far left, but its position and the sidebar layout can be changed. The labels and icons may differ slightly between releases, platforms, and profiles.

## 2. Start with a real folder

VS Code can open an individual file, but a folder gives it project context. The Explorer can show the complete file tree; search can cover the folder; and workspace settings can apply to the project. For the first exercise, create a safe practice folder outside this notes repository.

1. Use **File > Open Folder** (the exact menu wording may vary slightly by platform).
2. Create or select a folder named `vscode-tour`.
3. If VS Code asks whether you trust the folder's authors, do not approve automatically. If you created the empty folder yourself and understand its contents, trust it for this walkthrough. Chapter 032 covers Workspace Trust.
4. In Explorer, create `notes.txt`.
5. Type `My first VS Code workspace` and save it.

### Example: create and open a folder from the terminal

```powershell
New-Item -ItemType Directory -Path "$HOME\Projects\vscode-tour" -Force
Set-Location "$HOME\Projects\vscode-tour"
code .
```

Or in a POSIX-style shell:

```bash
mkdir -p ~/Projects/vscode-tour
cd ~/Projects/vscode-tour
code .
```

These commands create a practice folder and ask the VS Code command-line launcher to open the current directory. If `code` is unavailable, open the folder through the File menu and revisit Chapter 002's launcher setup.

## 3. Explorer and the Primary Side Bar

The **Explorer** view is where you browse folders and files. Selecting a file opens it in the editor. Right-clicking a file or folder shows context actions such as creating, renaming, moving, or deleting items. Dragging a file can move it, so pause before dropping it in a different folder. Deleting a file may bypass the operating system's recycle bin depending on settings; use version control or a backup for important files.

The Primary Side Bar can show other views as well. Search finds text across a workspace; Source Control displays version-control changes; Run and Debug hosts debugging controls; Extensions manages add-ons. Click an Activity Bar icon to switch the view. You can hide or show the sidebar from the View menu, a command, or its keyboard shortcut.

### Example: find a file quickly

1. Open the `vscode-tour` folder.
2. Create `draft.md` and `ideas.md` in Explorer.
3. Use Quick Open or the Command Palette to locate `ideas.md` by name.
4. Use Explorer when you want to understand its folder location; use Quick Open when you already know what file you want.

These approaches solve different navigation problems. A project tree shows structure; a file picker searches names.

## 4. Editor tabs and groups

When you open a file, it appears in the editor. Tabs let you switch between open files. A tab is not the same as a saved file: unsaved edits are indicated in the tab, and closing an editor may prompt you to save. You can split the editor into groups to compare files side by side. Drag a tab toward an editor edge or use the editor layout commands.

### Example: compare two files

Create `before.txt` containing `color = blue` and `after.txt` containing `color = green`. Open both, then split the editor vertically. This makes differences easy to see. To leave the split layout, close one group or choose an editor layout command. You have not changed the files by splitting the view; layout actions affect how they are displayed.

Use the **Open Editors** section in Explorer to review open items. Pin a tab if you want it to remain in place when opening other files. VS Code can use preview tabs for files opened with a single click, so the tab may be reused. Double-clicking a file often pins it, but exact behavior can depend on settings.

## 5. The Panel

The **Panel** sits below the editor by default. It can contain the integrated Terminal, Problems, Output, Debug Console, and other views. You can resize it, move it to another edge, or hide it. A panel tab may show a number badge when it contains errors or messages.

The Terminal is a shell embedded in the VS Code window. It runs ordinary commands from your operating system, such as Git or a language toolchain. It is not a special VS Code language. The Problems view gathers diagnostics contributed by language tools and extensions; the Output view contains logs for selected components. Later chapters explain these views in depth.

### Example: distinguish output from terminal

Suppose a build task prints compiler output. The integrated Terminal is where you type a command and interact with its shell. The Output view may show logs from an extension or a task provider. If you cannot find a message, check which view produced it instead of assuming every lower-panel tab contains the same output.

## 6. The Status Bar

The Status Bar appears along the bottom edge. It shows information about the current workspace and editor context. Depending on the file and extensions, you may see the current Git branch, error counts, line and column, indentation, encoding, line endings, language mode, or remote connection status.

Many status items are clickable. For example, selecting the language mode can let you choose how the current file is interpreted. The line-ending indicator can switch between LF and CRLF. The remote indicator can help you see whether a window is local or connected to WSL, SSH, or a container. Before running an important command, check that you are in the intended project and environment.

### Example: a plain text file with code-like content

Create `sample.txt` containing `print("hello")`. The editor may treat it as plain text and not show Python-specific completions. Click the language mode in the Status Bar and select Python to see how syntax coloring changes. This only changes how VS Code treats the file; it does not install Python or convert the file's contents.

## 7. The Command Palette and menus

The Command Palette is a search box for commands. Open it from the View menu or with the platform shortcut, commonly `Ctrl+Shift+P` on Windows/Linux and `Cmd+Shift+P` on macOS. Type part of a command name, inspect the matching result, and press Enter. Menu commands are useful while learning because they reveal feature names; the palette becomes faster when you remember a few names.

### Example: reveal a hidden panel

Open the Command Palette, type `Toggle Panel`, and choose the matching command. Then search for `Terminal: Create New Terminal` and open a terminal. If a command name changes or is contributed by an extension, use the palette search instead of guessing a keybinding.

You may see two kinds of palette entries: commands that begin with `>` and settings or files when you use other prefixes or Quick Open. Chapter 004 will practice these shortcuts specifically.

## 8. Customize without losing your way

Sidebars and panels can be hidden, moved, or resized. This is helpful when you need more editor space, but beginners can lose track of a view after changing the layout. Use the View menu or Command Palette to reopen Explorer, Terminal, or another view. To reset view locations, search for **View: Reset View Locations**. Layout reset does not necessarily reset every user preference; it focuses on view placement.

If the whole interface feels unfamiliar, identify one anchor at a time: the editor is where the file appears, Explorer shows the folder tree, Activity Bar switches views, Panel holds supporting tools, and Status Bar reports context. Then use the Command Palette to find the missing command.

## 9. A practical five-minute tour

1. Open a practice folder.
2. Create a Markdown file and type a heading.
3. Open Explorer, Search, and Extensions from the Activity Bar, then return to Explorer.
4. Open the integrated terminal and list the folder contents.
5. Look at the Status Bar and note the language mode, line, and column.
6. Split the editor, open a second file, and compare them.
7. Use the Command Palette to toggle the Panel off and back on.

This tour touches the main areas without installing an extension or changing system-wide settings.

## Exercises

### Exercise 1: match each view

Where would you look to browse project files, search text across a folder, review Git changes, and see compiler diagnostics?

### Exercise 2: file or folder?

You are editing three related files and want project-wide search. What should you open?

### Exercise 3: language mode

You selected Python as the language mode for `sample.txt`. Does this install Python or rename the file?

### Exercise 4: a missing terminal

You cannot see the Terminal tab. Name two ways to find or reopen it.

## Exercise answers

### Answer 1

Explorer browses files, Search searches the workspace, Source Control reviews Git changes, and Problems displays diagnostics from language services, extensions, and tools.

### Answer 2

Open the project folder as the workspace. That gives VS Code context for its related files and workspace-wide search.

### Answer 3

No. Language mode changes editor interpretation and associated editing behavior. It does not install an interpreter or rename the file.

### Answer 4

Use the View menu or Command Palette to open the integrated terminal. You can also use its keyboard shortcut, which depends on platform and keybindings. If the Panel is hidden, show the Panel first.

## Challenge: arrange a focused workspace

Create a folder with `README.md`, `todo.txt`, and `notes.txt`. Open the folder. Keep Explorer visible, open `README.md` and `notes.txt` in split editor groups, then open a terminal in the Panel. Find the line and column in the Status Bar. Finally hide and restore the Panel using the Command Palette. Write down which area you used for each task.

### One possible solution

Use **File > Open Folder** to open the new folder. In Explorer, create the three files and add a short sentence to each. Select `README.md`, then use the editor split command and open `notes.txt` in the second group. Use the Command Palette to search for **Terminal: Create New Terminal**. The Panel appears with Terminal selected. Read the cursor position in the Status Bar. Search **View: Toggle Panel** or the matching panel command to hide it, then run the command again to restore it. The exact arrangement is flexible as long as Explorer, two editor groups, and a terminal are visible and the learner can identify their roles.

## Key takeaways

- The workbench has distinct areas for editing, browsing, switching views, supporting tools, and context information.
- Opening a folder gives the editor project context; it is usually better for related files than opening a random file alone.
- A status bar language mode affects editor behavior but does not install a runtime.
- The Command Palette helps you find commands even before you remember their shortcuts.
- Layouts can be changed and restored through commands; hiding a panel does not delete its content.

## References

- [VS Code User Interface](https://code.visualstudio.com/docs/editing/getting-started/userinterface)
- [Core editor features](https://code.visualstudio.com/docs/editing/getting-started/overview)
- [VS Code tutorial](https://code.visualstudio.com/docs/editing/getting-started/editor-tutorial)
- [Basic Editing](https://code.visualstudio.com/docs/editing/codebasics)
- [Command Line Interface](https://code.visualstudio.com/docs/configure/command-line)
