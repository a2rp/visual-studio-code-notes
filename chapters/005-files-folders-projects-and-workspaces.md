# Chapter 005: Files, Folders, Projects, and Workspaces

VS Code can open one file, a folder, or a saved workspace containing several folders. Choosing the right starting point affects Explorer, Search, settings, tasks, debugging, and which tools can understand your project. This chapter explains those choices and gives you a safe way to organize a small project.

## Learning goals

You will learn how to create and open project folders, distinguish a file from a folder and a workspace, understand single-folder and multi-root workspaces, use workspace settings carefully, create and move files safely, and choose a good project boundary.

## 1. Files, folders, projects, and workspaces

A **file** contains data: source code, text, configuration, an image, or another asset. A **folder** groups files. A **project** is a set of related files and instructions used to build, run, or maintain one piece of work. A **workspace** is the context VS Code has opened. Often it is one folder, but it can contain multiple folders.

These words can overlap in conversation. A team may call its root folder “the project,” while VS Code calls the opened folder a workspace. The practical question is: what should Explorer and Search include, and which settings or tasks should apply to this work?

### Example: a small website

```text
recipe-site/
  README.md
  index.html
  css/
    styles.css
  images/
    plate.jpg
```

Open `recipe-site/` as the workspace. Then Explorer displays the complete site, and Search can search across its files. Opening `index.html` alone is possible, but it loses the surrounding project context and may make project-level features harder to use.

## 2. Create and open folders

From the Welcome page, choose **Open Folder** or use **File > Open Folder**. From a shell, navigate to a project directory and run `code .` if the CLI is available. When you create a new folder for practice, keep it separate from important documents and from the VS Code installation directory.

### Example: create a project skeleton

```powershell
$project = Join-Path $HOME 'Projectsecipe-site'
New-Item -ItemType Directory -Path (Join-Path $project 'css') -Force | Out-Null
New-Item -ItemType Directory -Path (Join-Path $project 'images') -Force | Out-Null
Set-Content -Path (Join-Path $project 'README.md') -Value '# Recipe Site'
Set-Content -Path (Join-Path $project 'index.html') -Value '<h1>Recipes</h1>'
code $project
```

On a POSIX shell, the same idea could be:

```bash
mkdir -p ~/Projects/recipe-site/{css,images}
printf '# Recipe Site\n' > ~/Projects/recipe-site/README.md
printf '<h1>Recipes</h1>\n' > ~/Projects/recipe-site/index.html
code ~/Projects/recipe-site
```

The shell commands create folders and files; VS Code opens them. If the CLI is unavailable, open the project through the File menu.

## 3. Work with files in Explorer

Explorer shows the opened folder tree. You can create a new file or folder, rename an item, move it, and delete it using the context menu or keyboard actions. File operations may affect the actual disk immediately. Before moving or deleting a file, check the selected item and its location. For important work, use version control or a backup.

### Example: create an assets folder

Right-click the project root in Explorer, choose **New Folder**, and name it `assets`. Right-click `assets`, choose **New File**, and name it `notes.txt`. If the file already exists, use Open File or Quick Open instead of creating a duplicate with a slightly different spelling.

Some files are hidden by the operating system or by Explorer's exclude settings. Dotfiles such as `.gitignore` may not be obvious in every view. Search or use Open File to find them. A file excluded from Explorer or Search is not necessarily deleted.

## 4. Single-folder workspaces

Opening a folder is the simplest and most common workspace model. VS Code can save certain project-specific configuration inside a `.vscode/` folder. Common files include:

- `settings.json` for workspace-specific editor behavior.
- `tasks.json` for project tasks.
- `launch.json` for debugger configurations.
- `extensions.json` for suggested extensions.

Not every project needs these files. Add a workspace setting when it benefits the project or team, and review it before committing. A setting that changes indentation for one repository may be useful to share; a personal color theme usually belongs in user settings.

### Example: a project-specific setting

Create `.vscode/settings.json` to configure a Markdown editor for this folder:

```json
{
  "[markdown]": {
    "editor.wordWrap": "on"
  }
}
```

This example sets word wrap for Markdown language files in this workspace. The setting is JSON: use double quotes, commas between properties, and no trailing comma after the last property. User settings and workspace settings can differ; later chapters explain precedence and scope.

## 5. Multi-root workspaces

A multi-root workspace groups more than one folder in the same VS Code window. It can be useful when a frontend and backend live in separate repositories or when a project depends on a shared library. Save the arrangement as a `.code-workspace` file when you want to reopen it later. The workspace file stores folder references and may contain workspace-level settings.

### Example: group a frontend and API

Imagine folders `store-ui/` and `store-api/` are separate projects. Use **File > Add Folder to Workspace** to add the second folder, then **Save Workspace As** to save `store.code-workspace` in a convenient location.

An illustrative workspace file might look like:

```json
{
  "folders": [
    { "path": "store-ui" },
    { "path": "store-api" }
  ],
  "settings": {
    "files.exclude": {
      "**/node_modules": true
    }
  }
}
```

Relative paths are resolved in relation to the workspace file. The exact workspace file may also include metadata. Do not copy an example blindly: confirm the folder paths from where you save it. A multi-root window does not merge the two folders on disk; it presents them together in Explorer.

## 6. Project boundaries and search scope

The folder you open determines much of the project context. If you open a parent folder containing many unrelated projects, search results and Git repositories can become confusing. If you open a nested folder that is too small, you may miss configuration, tests, or a repository root located above it.

### Example: choose the right root

```text
work/
  website/
    package.json
    src/
  api/
    Api.csproj
    src/
```

If you are working only on `website`, open that folder. If your task crosses both applications and you want them in one window, open a multi-root workspace. Do not open all of `work/` automatically if it contains unrelated or private projects.

Search supports include and exclude patterns. A large folder may include generated directories such as `node_modules`, `bin`, or `obj`. These can create noise and slow searches. Learn how `search.exclude` and `files.exclude` affect views before changing settings, because hiding items from a view is not the same as removing them from disk.

## 7. Trust and unfamiliar folders

Opening a folder from a source you do not know can trigger Workspace Trust. A folder may contain tasks, extensions, or code that runs commands. Trust only folders whose contents and source you understand. If unsure, inspect the files first and keep restricted mode until you are comfortable. Chapter 032 covers trust and project security more fully.

Be especially careful before running tasks, debugging configurations, or extension recommendations in downloaded projects. Opening a file for reading is different from executing the project's code.

## 8. Organize without overengineering

Use names that explain the file's purpose. Keep related assets near the code that uses them, but follow the language or framework's conventions. Avoid nesting folders so deeply that every operation requires many clicks. Do not create a workspace file for a tiny one-folder exercise unless you want to practice that workflow.

Before committing project configuration, ask:

1. Does this setting help everyone working on the project?
2. Does it contain a machine-specific path or personal preference?
3. Could it hide important files or affect tests/builds?
4. Is the JSON valid and is the scope correct?

## Exercises

### Exercise 1: select the workspace

You have a single web app with `src`, `tests`, and `public` folders. What should you open to search across all three?

### Exercise 2: single or multi-root?

The frontend and API are separate repositories, and you often edit both during one task. Which workspace arrangement may be useful?

### Exercise 3: settings scope

You want every developer on one repository to use word wrap in Markdown, but you do not want to change the setting for all your other work. Where could you store it?

### Exercise 4: hide or delete?

A folder disappears from Explorer after you change an exclude setting. Does that prove the folder was deleted?

## Exercise answers

### Answer 1

Open the app's root folder as the workspace. Explorer and workspace search then include its related subfolders, subject to exclude settings.

### Answer 2

Use a multi-root workspace to show both repositories in one VS Code window while leaving their on-disk folders and Git histories separate.

### Answer 3

Add a workspace-level language-specific setting under `.vscode/settings.json`, then review and share it with the project if it is appropriate for all contributors.

### Answer 4

No. Exclude settings can hide an item from a view or search. Verify the filesystem before assuming an item was deleted.

## Challenge: create a safe project workspace

Create `workspace-practice` with `src`, `docs`, and `tests` folders. Add a README explaining their purpose. Open the root folder, create one file in each subfolder, and add a workspace setting that wraps Markdown lines. Then create a second folder called `sample-api`, add it to the workspace, and save a multi-root workspace file. Confirm Explorer shows both roots and that neither project's folders moved.

### One possible solution

The first project can have `workspace-practice/src/app.js`, `workspace-practice/docs/notes.md`, and `workspace-practice/tests/app.test.js`. Add `.vscode/settings.json` with:

```json
{
  "[markdown]": {
    "editor.wordWrap": "on"
  }
}
```

Then use **File > Add Folder to Workspace** to add `sample-api`, followed by **File > Save Workspace As**. Open the saved `.code-workspace` file to reopen the arrangement. Explorer should show two roots. The project directories remain where they were; the workspace is a saved view/context that references them.

## Key takeaways

- A folder workspace provides useful project context for navigation, search, settings, tasks, and debugging.
- Multi-root workspaces group folders in one window without merging their filesystem or version histories.
- Workspace configuration can be shared, so review it and avoid committing machine-specific preferences.
- Excluding a file from Explorer or Search does not necessarily delete it.
- Treat unfamiliar project folders as untrusted until you understand what commands or code they may run.

## References

- [Workspaces in VS Code](https://code.visualstudio.com/docs/editing/workspaces/workspaces)
- [User Interface and Explorer](https://code.visualstudio.com/docs/editing/getting-started/userinterface)
- [Workspace settings](https://code.visualstudio.com/docs/configure/settings)
- [Workspace Trust](https://code.visualstudio.com/docs/editor/workspace-trust)
