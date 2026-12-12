# Chapter 038: Quick Reference, Glossary, and Further Learning

## How to use this reference

Use this chapter as a lookup page after completing the course. Shortcuts and labels can change with operating system, keyboard layout, extensions, and user settings. If a shortcut below does not work, open **Keyboard Shortcuts** or search the Command Palette for the command name. The Command Palette is also the quickest way to discover actions when you do not remember where a view lives.

## 1. Everyday commands

| Goal | Command Palette search | Common shortcut |
|---|---|---|
| Open a file quickly | `Go to File` | `Ctrl+P` / `Cmd+P` |
| Find a command | `Show All Commands` | `Ctrl+Shift+P` / `Cmd+Shift+P` |
| Search in workspace | `Find in Files` | `Ctrl+Shift+F` / `Cmd+Shift+F` |
| Replace in workspace | `Replace in Files` | same as workspace search, then expand replace |
| Go to line | `Go to Line` | `Ctrl+G` / `Control+G` |
| Open Settings | `Preferences: Open Settings` | `Ctrl+,` / `Cmd+,` |
| Toggle terminal | `View: Toggle Terminal` | commonly ``Ctrl+` `` |
| Start debugging | `Debug: Start Debugging` | `F5` |
| Run build task | `Tasks: Run Build Task` | `Ctrl+Shift+B` / `Cmd+Shift+B` |
| Format document | `Format Document` | `Shift+Alt+F` / `Shift+Option+F` |

Shortcuts shown are common defaults; check the keyboard shortcut page for your platform. Extensions and custom keymaps may assign different commands.

## 2. Editing and navigation reminders

- Use Quick Open for filenames and Go to Symbol for functions/classes.
- Use multi-cursor editing when the same change is needed at several positions; inspect every cursor before typing.
- Use workspace search for broad changes, then review matches before Replace All.
- Use code folding to hide sections temporarily; folding never removes code.
- Use breadcrumbs and Outline to navigate long files.
- Use Peek Definition when you want to inspect a symbol without leaving the current file.
- Use the Problems panel to move through diagnostics, then check the originating tool's output.
- Use snippets for repeated patterns and Emmet for supported markup abbreviations; inspect generated code.

## 3. Debugging cheat sheet

1. Open the project folder and select the correct runtime/debugger.
2. Put a breakpoint on an executable line (`F9` commonly toggles it).
3. Start debugging (`F5` commonly starts a session).
4. Inspect Variables and the selected Call Stack frame.
5. Step Over (`F10`), Step Into (`F11`), or Continue (`F5`).
6. Check `launch.json` if entry point, arguments, environment, or working directory need configuration.
7. Run tests after fixing the issue; a debugger session alone does not verify the fix.

## 4. Git checklist

Before a commit:

- Confirm repository root and branch.
- Inspect the working tree and staged diffs separately.
- Stage only files belonging to the change.
- Check for secrets, generated output, and unrelated formatting.
- Write a message that describes the change.

Before a push:

- Confirm the remote URL and destination branch.
- Resolve incoming changes using the project's workflow.
- Avoid force-pushing shared branches unless explicitly responsible and authorized.
- Confirm the push succeeded and the local branch is synchronized.

In a conflict, compare both versions, edit the intended final content, remove all markers, run tests, stage the resolved files, and complete the merge/rebase. Merge editor buttons are shortcuts and do not know the product requirement.

## 5. Terminal and task checklist

- Verify the shell and current working directory before running a command.
- Remember that PowerShell, Command Prompt, Bash, and Zsh syntax differs.
- Use a process task for a simple executable with arguments; use a shell task only when shell interpretation is needed.
- Keep workspace tasks readable and free of credentials or machine-specific paths.
- Stop development servers and long-running processes when finished.
- Read unfamiliar commands before running them, especially destructive or privileged commands.

## 6. Workspace and remote contexts

Check the lower-left Remote indicator before running commands. In WSL, SSH, a Dev Container, or a tunnel, files and tools may be on another filesystem or computer. A remote runtime is separate from the local runtime. Confirm the host, folder, environment, and permissions before editing, forwarding a port, or running a task.

Workspace Trust starts unfamiliar folders in Restricted Mode and may disable or limit automation. Inspect tasks, settings, scripts, notebooks, extension recommendations, and container configuration before trusting a workspace. Restricted Mode is a layer of protection, not a guarantee that code or extensions are safe.

## 7. Troubleshooting decision tree

### A command or build fails

Check the shell, current directory, executable availability, project prerequisites, and full error output. Compare the documented command with the one you ran.

### IntelliSense or language diagnostics are missing

Check the language extension, project root, selected runtime/interpreter, installed dependencies, and language server output. Large workspaces may need narrowing or configured exclusions.

### Terminal is slow or does not open

Try the shell outside VS Code, inspect its startup scripts and terminal profile, and review the Pty Host/terminal output. Compare a clean workspace/profile before deleting configuration.

### VS Code feels slow

Measure a reproducible action, inspect running extensions/processes, and use Extension Bisect if an extension might be responsible. Change one factor at a time.

### A file seems lost

Stop editing, inspect restored tabs and disk contents, then check Git status, diffs, and history. Avoid cleanup/reset commands until you understand what they remove.

### Example: investigate a missing test

Open the correct project root, confirm the test extension is enabled, inspect its output channel, and run the documented test command in the integrated terminal. If the CLI finds the test but the Testing view does not, the likely issue is discovery or adapter configuration rather than the test itself. Record the framework, extension, and exact discovery error before changing settings.

## 8. Glossary

| Term | Meaning |
|---|---|
| Activity Bar | Area used to switch between main views such as Explorer and Source Control. |
| Command Palette | Searchable list of VS Code and extension commands. |
| Extension | Add-on that contributes language support, tools, views, themes, or integrations. |
| Integrated terminal | A terminal panel hosted inside VS Code. |
| IntelliSense | Editor assistance such as completion, hover information, and parameter hints. |
| Language server | A process that provides language features such as diagnostics and navigation. |
| Workspace | An opened folder or multi-folder project context with settings and configurations. |
| User setting | A personal setting that applies across workspaces or within a profile. |
| Workspace setting | Project-scoped setting, often stored in `.vscode/settings.json`. |
| Task | Named configuration that runs an external command. |
| Problem matcher | Parser that turns tool output into entries in the Problems panel. |
| Launch configuration | Debugger settings, commonly stored in `.vscode/launch.json`. |
| Breakpoint | A marker that pauses program execution at a supported point. |
| Call Stack | The chain of active function calls at a paused program state. |
| Kernel | The process that executes notebook cells and keeps their variables in memory. |
| Remote window | VS Code session where workspace tools or files run on another environment. |
| Dev Container | Containerized development environment described by project configuration. |
| Workspace Trust | VS Code decision about whether workspace code/config may be executed. |
| Staging area | Git's proposed snapshot for the next commit. |
| Commit | A recorded Git snapshot with metadata and a message. |
| Branch | A movable Git name for a line of commits. |
| Pull request | A proposal to merge one branch into another on a hosting service. |
| VSIX | Installable package format for a VS Code extension. |

## 9. A study plan for continued learning

### If you are new to coding

Practice opening folders, editing files, using the terminal, and reading errors. Learn one language's runtime and package manager before installing many extensions. Build a tiny project and save checkpoints in Git.

### If you already write code

Choose one workflow to improve: debugging, test discovery, tasks, remote development, or extension customization. Apply it to a real but low-risk project and document what worked. Learn the relevant language extension's official documentation.

### If you work on a team

Agree on runtime versions, formatter, tests, tasks, and repository settings. Keep `.vscode` files focused and safe. Document onboarding steps and use pull requests for durable review. Revisit extension recommendations and remote access policies periodically.

### If you want to build extensions

Start with a command, use the Extension Development Host, write tests, follow accessibility guidance, and package a VSIX locally. Publish only after compatibility, security, and Marketplace requirements are reviewed.

## Exercises

1. Find a command from the table using the Command Palette rather than its shortcut.
2. Explain the difference between working-tree changes, staged changes, and a commit.
3. Identify which environment runs a terminal command in a local, WSL, and SSH window.
4. Use the troubleshooting decision tree for one issue you have encountered and write a reproducible symptom.
5. Choose one topic from the study plan and outline a small practice project.

## Exercise answers

1. Open the Command Palette, search the command name, and read the shortcut displayed beside the result if one is assigned.
2. Working-tree changes are edits in files; staged changes are selected for the next snapshot; a commit records the staged snapshot in local history.
3. In a local window, commands run locally; in WSL, they run in the chosen Linux distribution; in SSH, they run on the connected remote host. Verify the Remote indicator and `pwd`/equivalent.
4. A reproducible symptom states the action, expected result, actual result, environment, and relevant version. For example: “In workspace X, first integrated PowerShell terminal takes 10 seconds; external PowerShell starts immediately.”
5. A useful outline has a goal, a small feature, required tools, one test/check, and a final Git diff review. Keep the first version small enough to finish.

## Challenge: build your personal VS Code field guide

Create a one-page Markdown file in a practice repository with your five most-used commands, the current project runtime, test command, debug entry point, branch workflow, and troubleshooting notes for one recurring issue. Use relative links to project documentation, avoid secrets and personal tokens, preview the page, and commit it with a descriptive message.

### Challenge solution checklist

- Commands match the named shell and project.
- Shortcuts are checked against your installed keymap.
- Runtime and test commands come from the project's actual configuration.
- Links are relative where appropriate and resolve correctly.
- Troubleshooting steps are safe, specific, and reproducible.
- No private credentials or sensitive paths are committed.

## Final course checklist

- You can open and navigate a project, edit and search code, and configure settings.
- You can use a terminal, tasks, formatting, language support, and tests.
- You can debug with breakpoints and inspect execution state.
- You can review diffs, commit focused changes, use branches, and resolve conflicts.
- You understand remote contexts, workspace trust, extension safety, and data privacy.
- You have completed the Reading List capstone and documented its limitations.

## References

- [VS Code documentation home](https://code.visualstudio.com/docs)
- [VS Code keyboard shortcuts](https://code.visualstudio.com/docs/configure/keybindings)
- [VS Code tips and tricks](https://code.visualstudio.com/docs/editing/getting-started/tips-and-tricks)
- [VS Code troubleshooting FAQ](https://code.visualstudio.com/docs/supporting/faq)
- [VS Code Extension API](https://code.visualstudio.com/api)
- [Git documentation](https://git-scm.com/docs)
