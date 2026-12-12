# Chapter 034: Performance, Troubleshooting, and Recovery

## Learning goals

When VS Code feels slow or behaves unexpectedly, make one measured change at a time instead of reinstalling extensions or deleting settings. This chapter gives a diagnostic workflow for slow startup, high CPU, search delays, terminal launch failures, extension conflicts, and missing edits. It also covers logs, safe recovery, and how to create a useful issue report.

## 1. Diagnose before changing settings

First describe the symptom precisely: what is slow, when it began, and whether it happens in every project. Record the VS Code version, operating system, active workspace type (local, WSL, SSH, container), and the action that triggers the problem. Save work and inspect Source Control before troubleshooting anything that may affect files.

Separate possible causes:

- **Editor/workbench:** typing, scrolling, opening files, window startup.
- **Extension:** one language server, formatter, debugger, or UI tool.
- **Project:** very large files, generated folders, network-mounted files.
- **Environment:** slow shell startup, antivirus scanning, remote latency, low memory.
- **Configuration:** workspace settings, tasks, launch settings, or keybinding conflicts.

Reproduce the issue in a small or empty workspace when possible. If it only happens in one project, inspect project size and workspace configuration before changing global user settings.

## 2. Startup and extension performance

Extensions activate when needed, but an extension can still cause slow startup or responsiveness problems. Use **Help: Start Extension Bisect** to disable groups of extensions and identify whether one is responsible. Follow the prompts, then re-enable or update the suspected extension and test again. Do not permanently uninstall all extensions as the first step.

The **Developer: Show Running Extensions** command can show which extensions are active and their activation times. Extension-specific output channels may contain errors. Disable or update one likely extension at a time, then confirm the symptom changes.

A clean user data profile can help distinguish user settings/extensions from the project. If the problem disappears in a fresh profile, compare settings and extensions to find the relevant difference. Keep a record of changes so you can restore your normal setup.

## 3. CPU, memory, and large workspaces

Large repositories may contain generated bundles, dependency directories, build artifacts, or datasets that do not need full search/indexing. Use `files.exclude` and `search.exclude` deliberately to keep noisy folders out of the Explorer or search. Excluding a folder from display is not the same as deleting or ignoring it in Git.

Language servers and extensions may limit IntelliSense in very large workspaces. Open the specific project folder instead of a broad parent containing many repositories. Close very large files and unused editor groups. Check the process explorer from **Developer: Open Process Explorer** if CPU or memory use seems high; note which process is active and what action triggered it.

Do not exclude source folders just to hide diagnostics. Exclusions can conceal relevant search results or code. Use project-specific settings when the change should apply only to one repository, and describe unusual exclusions to teammates.

## 4. Search and file watching

Search performance can be affected by workspace size, generated files, network drives, or antivirus scanning. Narrow the search with include/exclude patterns and configure excludes for generated output when appropriate. Check that an exclude pattern is not hiding the file you need. Use a local workspace path for performance comparisons if the project lives on a slow network filesystem.

If file changes made outside VS Code do not appear, check whether the folder is remote or on a filesystem with limited file notifications. Reload the window only after saving work and checking for unsaved changes. For Remote Development, inspect the remote server output and remote filesystem behavior.

## 5. Terminal launch failures

If the integrated terminal fails to open, try the same shell outside VS Code. Compare shell executable, startup profile, PATH, and recent changes to shell initialization files. A startup script that waits for input, performs network operations, or takes a long time can delay terminal creation.

Use the **Pty Host** output/log guidance from the official troubleshooting page and check terminal profile settings. Do not paste shell startup scripts from the Internet without understanding them. If only an extension-created terminal fails, investigate that extension separately from the built-in terminal.

## 6. Common editor issues

### A keybinding stops working

Open Keyboard Shortcuts, search the command, and inspect conflicts and `when` conditions. Extensions or the operating system may capture the key. Use **Developer: Toggle Keyboard Shortcuts Troubleshooting** to see how VS Code resolves a pressed shortcut.

### A language feature is missing

Check the selected interpreter/runtime, extension status, project import, and output channel. IntelliSense may not finish indexing immediately. For large workspaces, open a narrower folder or follow the language extension's performance guidance.

### A window is visually broken

Try **Developer: Reload Window** after saving work. If the issue persists, update VS Code, test with extensions disabled, and capture reproduction steps. Avoid clearing application data until you know what it contains and have backed up settings.

### Search returns unexpected results

Inspect include/exclude fields and `search.exclude` settings. Check whether the query uses regular expressions, match case, or whole words. Do not assume a file is deleted just because it is excluded from search.

## 7. Recover unsaved or lost work

VS Code may restore unsaved editors after a crash, but recovery is not guaranteed. Reopen the window and inspect restored tabs before making more edits. Check the file on disk, Source Control, local history features provided by extensions, and Git commits. Avoid immediately closing restored editors or running cleanup commands.

For Git-managed work, use `git status` and review `git diff`. A committed change can be inspected with `git show`. If a file was overwritten, stop editing and preserve the current state before attempting recovery. Do not run destructive reset/clean commands unless you understand what data they remove.

## 8. Create a useful bug report

A good report states the expected and actual behavior, exact reproduction steps, VS Code version, operating system, relevant extension versions, and sanitized logs. Include a small example workspace if possible. Remove usernames, private paths, repository secrets, and customer data. Use **Help: Report Issue** or the relevant extension's issue tracker, depending on whether the problem belongs to VS Code or an extension.

## Exercises

1. Measure a slow action and record the steps, time, VS Code version, and workspace context.
2. Run Extension Bisect in a safe workspace and identify how the tool narrows down an extension issue.
3. Open Developer: Show Running Extensions and identify one extension's activation time.
4. Exclude a generated output folder from search in a practice workspace, then verify source files are still searchable.
5. Draft a sanitized issue report for a terminal that starts slowly.

## Exercise answers

1. Record a reproducible action such as “first terminal takes 12 seconds in workspace X,” plus version, shell, and whether the same occurs outside VS Code. Avoid reporting only “it is slow.”
2. Bisect enables/disables groups of extensions and asks whether the issue remains. Each answer narrows the group until a likely extension is identified. Restore needed extensions afterward.
3. Use **Developer: Show Running Extensions** and inspect the list. Activation time alone does not prove an extension is faulty; correlate it with the symptom.
4. Add a targeted `search.exclude` pattern, then search for a known source symbol and a generated symbol. Verify only the intended generated directory is excluded.
5. Include shell name, exact trigger, delay, VS Code version, OS, startup profile changes, and sanitized Pty Host logs. Do not include tokens, private machine names, or personal paths.

## Challenge: isolate a slow startup

Suppose the terminal takes a long time to open in one project but opens quickly elsewhere. Measure startup, compare the same shell outside VS Code, inspect shell initialization, and test a clean VS Code profile. Change one factor at a time and document the finding without deleting configuration or project files.

### Challenge solution checklist

- Save work and record the baseline time and context.
- Compare the shell outside VS Code and test another workspace.
- Inspect shell startup files and terminal profile settings.
- Test a clean profile or Extension Bisect if evidence points to extensions.
- Change only one likely cause at a time and retest.
- Keep backups and document the reversible fix.

## Key takeaways

- Reproduce and measure symptoms before changing configuration.
- Use Extension Bisect, running-extension data, and process inspection to isolate causes.
- Large projects, file watchers, shell startup, and remote filesystems can all affect performance.
- Save work and review Git state before reload or recovery attempts.
- Report bugs with clear steps and sanitized diagnostics.

## References

- [VS Code FAQ and troubleshooting](https://code.visualstudio.com/docs/supporting/faq)
- [Troubleshoot terminal launch failures](https://code.visualstudio.com/docs/supporting/troubleshoot-terminal-launch)
- [Extension Bisect](https://code.visualstudio.com/blogs/2021/02/16/extension-bisect)
- [IntelliSense troubleshooting](https://code.visualstudio.com/docs/editing/intellisense)
- [Extension Host performance](https://code.visualstudio.com/api/advanced-topics/extension-host)
