# Chapter 019: Tasks, Builds, and Automation

## Learning goals

Tasks let you run external commands from VS Code in a repeatable way. In this chapter you will learn what tasks are, how to create one from a detected build command, how to write a basic `tasks.json`, how to configure problem matchers, how task inputs and dependencies work, and how to avoid common automation mistakes. Tasks do not replace a compiler, test runner, or shell. They give those tools a convenient, documented entry point inside your workspace.

## 1. What is a task?

A task is a named command configuration. It may run a program directly or run a shell command. Typical uses include compiling code, running tests, formatting a project, generating documentation, or starting a local development server. A team can store workspace tasks in `.vscode/tasks.json` so each contributor can use the same command from the Command Palette or a keyboard shortcut.

Tasks are especially useful when the command has several arguments or must be run from a particular folder. Instead of remembering a long command, select a task named “Build project.” Keep the underlying command visible and understandable so teammates can review what it does.

## 2. Discover and run a task

Open the Command Palette and run **Tasks: Run Task**. VS Code may detect build tools and show recommended tasks. Choose one to run. Output appears in the integrated terminal or task output panel. The task list can also be opened from **Terminal > Run Task**.

If a task is not detected, it can still be configured manually. Detection depends on installed tools, workspace files, and extensions. A missing suggestion does not necessarily mean VS Code cannot run the command; any executable available to the environment can be configured.

Start with a harmless command, such as printing a message, before wiring a task to a compiler or deployment process. Confirm the correct workspace is open and inspect generated output before running any command that overwrites files.

## 3. A first `tasks.json`

Create `.vscode/tasks.json` in the workspace. The `.vscode` directory can contain workspace-specific configuration. Here is a simple PowerShell task that prints a message:

```jsonc
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Say hello",
      "type": "shell",
      "command": "Write-Output",
      "args": ["Hello from a VS Code task"],
      "problemMatcher": []
    }
  ]
}
```

Choose **Tasks: Run Task**, then select **Say hello**. `label` is the human-readable name. `type: "shell"` means the command is interpreted by a shell. `command` is the executable or shell command and `args` passes arguments. `problemMatcher` tells VS Code how to recognize compiler messages; an empty list says there is no matcher for this illustrative task.

Tasks can also use `type: "process"`, which starts the executable directly without shell interpretation. Process tasks are often clearer for a simple executable plus arguments. Shell tasks are helpful when using shell features such as pipelines, redirection, or shell built-ins, but quoting and platform differences then matter.

## 4. Build examples by operating system

A task command should match the tools available to the learner. A cross-platform Node project may use this task:

```jsonc
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Run project tests",
      "type": "process",
      "command": "npm",
      "args": ["test"],
      "options": { "cwd": "${workspaceFolder}" },
      "problemMatcher": []
    }
  ]
}
```

The `${workspaceFolder}` variable points at the opened workspace folder. Running `npm test` still depends on a `package.json` script and installed dependencies. The task does not create those prerequisites. Read the repository instructions before adding a task that assumes a particular command.

For a Python project, a process task can run a module through the selected system command, for example `python -m pytest`. However, the Python extension's selected interpreter and the executable found by a task may differ on some systems. If so, configure a suitable interpreter path, use a project environment, or follow the extension's documented task integration. Do not hard-code a machine-specific path into a shared repository unless the project intentionally requires it.

## 5. Variables, working directories, and inputs

VS Code task variables help adapt a task to the current workspace or file. Common examples include `${workspaceFolder}`, `${file}`, and `${fileDirname}`. Variables are resolved when the task runs. Use them carefully: `${file}` is meaningful only when an editor file is active, while a build usually needs the project root.

The `options` property can set the current working directory or environment for a task. Example:

```jsonc
"options": {
  "cwd": "${workspaceFolder}/tools",
  "env": { "BUILD_MODE": "development" }
}
```

The path separator and command behavior may vary by platform and tool. Verify task output on the operating systems your project supports. Never put passwords, access tokens, or private keys in `tasks.json`: the file is often committed and visible to everyone with repository access. Use an approved secret manager or environment mechanism.

Task inputs can prompt the user for a value, such as selecting a build configuration. Inputs are declared in the top-level `inputs` array, then referenced using an input variable. A prompt can reduce duplication, but avoid prompts that make an essential build ambiguous. For a first task, fixed, non-secret arguments are easier to understand.

## 6. Problem matchers

A problem matcher parses tool output and turns diagnostics into entries in the Problems panel. VS Code includes matchers for many common compilers and tools. A task may use a built-in matcher such as `$tsc` when running TypeScript compilation. The exact matcher must fit the tool's output format; an incorrect matcher may show no problems or misread text.

Example for a TypeScript compiler command:

```jsonc
{
  "label": "Compile TypeScript",
  "type": "process",
  "command": "npx",
  "args": ["tsc", "--noEmit"],
  "problemMatcher": "$tsc"
}
```

This assumes Node dependencies and TypeScript are set up in the workspace. The matcher affects how VS Code reads output; it does not fix compilation errors. The terminal still contains the original messages, so inspect it when the Problems panel is empty or confusing.

## 7. Dependencies and default build tasks

Tasks can depend on other tasks. For example, a “Build and test” task may depend on a compile task and then a test task. Dependencies should reflect real ordering requirements. Do not create circular dependencies. Use `dependsOrder` when the order matters, and set the task's `isBackground` or problem-matching behavior only when the command truly continues running in the background.

One task can be marked as the default build task, allowing the **Run Build Task** command (often `Ctrl+Shift+B`) to execute it quickly. Select **Tasks: Configure Default Build Task** to choose among configured tasks. Check the default before using a shortcut in an unfamiliar workspace: it may perform more work than expected.

## 8. Reusing tasks across a team

Workspace task files make useful project documentation. Give labels clear verbs, keep commands aligned with the project README, and avoid machine-specific assumptions. Review `.vscode/tasks.json` like other code: inspect changes, test on supported platforms, and explain prerequisites in the repository guide.

User-level tasks are useful for personal commands that should not be committed. Workspace tasks are best for shared workflows. A task that runs a destructive command, changes production data, or deploys a release should include deliberate safeguards and clear naming. Prefer a dry-run or confirmation option when the tool provides one.

## 9. Troubleshooting

### “Task not found”

Confirm the correct folder or workspace is open. Ensure `.vscode/tasks.json` parses as JSON with comments allowed, uses `version: "2.0.0"`, and stores the task inside the `tasks` array. Reopen **Tasks: Run Task**.

### The command works in a terminal but fails as a task

The task may use a different working directory, PATH, shell, or environment. Print the current directory, use `${workspaceFolder}` intentionally, and compare the command environment. Open the task terminal and read the full command and error.

### No problems appear after a failed build

Check that the task actually ran and exited with an error. Confirm the matcher matches the compiler output. Temporarily use `"problemMatcher": []` to see raw output without parsing; then restore a suitable matcher.

### Windows quoting breaks a shell task

Shells interpret quotes and special characters differently. Prefer a process task with separate `args` when possible. If a shell task is necessary, use the shell-specific syntax and test paths containing spaces.

## Exercises

1. Create a task named `Show workspace` that prints a short message and uses `${workspaceFolder}` as its working directory.
2. Configure a task that runs `npm test` as a process with separate command and argument fields.
3. In a TypeScript project, add the `tsc --noEmit` task and choose the TypeScript problem matcher. Run it and inspect both the terminal and Problems panel.
4. Explain why a personal API key should not be stored in `.vscode/tasks.json`.
5. Make one task the default build task, then run **Run Build Task** and verify the selected task.

## Exercise answers

1. Use a shell task or process task that runs an appropriate print command for your platform, set `options.cwd` to `${workspaceFolder}`, and give it the label `Show workspace`. Keep platform-specific print syntax explicit.
2. Use `"type": "process"`, `"command": "npm"`, `"args": ["test"]`, and `"options": { "cwd": "${workspaceFolder}" }`. It works only if npm is available and the project defines a `test` script.
3. Use `npx` with arguments `tsc` and `--noEmit` (or the project's local compiler command), then set `problemMatcher` to `$tsc`. Review raw task output even when the Problems panel is populated.
4. The file may be committed, copied, or shared. Anyone with access could read the key, and it could leak into Git history. Use a secret-management solution and rotate a key if it was exposed.
5. Use **Tasks: Configure Default Build Task**, select the intended task, then run **Tasks: Run Build Task** or the shortcut. The terminal output should identify the task label and command.

## Challenge: create a small project workflow

In a Node project that already has `test` and `build` scripts, define separate `Run tests` and `Build project` tasks. Use process tasks and the workspace root as the working directory. Mark the build task as the default build task. Run both tasks and confirm each task's output. Do not add secrets or assume dependencies are installed.

### Challenge solution

Add both task objects to `.vscode/tasks.json`. For each, set `type` to `process`, `command` to `npm`, `args` to either `["test"]` or `["run", "build"]`, and `options.cwd` to `${workspaceFolder}`. Use `problemMatcher: []` unless the specific tools provide a compatible matcher. Configure **Build project** as the default build task. Run it using **Tasks: Run Build Task**, then run **Run tests** from **Tasks: Run Task**. If either script is missing, add or document it in `package.json` first rather than masking the error in VS Code.

## Key takeaways

- Tasks are named, reusable wrappers around external commands.
- `tasks.json` belongs in `.vscode` for workspace-level workflows.
- Variables, working directories, arguments, and problem matchers control how a command integrates with the editor.
- Prefer process tasks for simple executable-plus-arguments commands; use shell tasks when shell features are required.
- Keep secrets and machine-specific paths out of shared task files, and inspect commands before running them.

## References

- [Integrate with External Tools via Tasks](https://code.visualstudio.com/docs/debugtest/tasks)
- [Task configuration schema](https://code.visualstudio.com/docs/reference/tasks-appendix)
- [Variables reference](https://code.visualstudio.com/docs/reference/variables-reference)
- [Configure tasks](https://code.visualstudio.com/docs/debugtest/tasks#_custom-tasks)
