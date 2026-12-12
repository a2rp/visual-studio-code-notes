# Chapter 035: Command-Line Interface and Automation

## Learning goals

VS Code's `code` command can open files and folders, select a profile, install extensions, compare files, and print diagnostics. This chapter explains how to discover CLI options, launch the editor from a project terminal, use common switches, automate carefully, and avoid confusing the VS Code CLI with commands that run inside the integrated terminal.

## 1. Find the `code` command

Open a terminal and run:

```bash
code --help
code --version
```

The help output is the best source for the options supported by your installed version. On some platforms, the `code` command may not be on PATH by default. Follow the operating-system installation guide or use the command palette action for adding the command to PATH where supported. Restart the terminal after changing PATH.

VS Code CLI commands launch or manage VS Code itself. Commands such as `npm`, `python`, `git`, or `dotnet` run tools inside a terminal; they are not VS Code CLI switches.

## 2. Open a folder, file, or workspace

From a terminal, navigate to a project and run:

```powershell
Set-Location D:\projects\sample-app
code .
```

The dot means the current directory. This is a common way to open a project because VS Code gets the whole folder context. You can also provide a file path:

```powershell
code README.md
```

Use `--new-window` to request a new window and `--reuse-window` to reuse an existing one. Exact behavior can depend on whether a VS Code window is already running. Use `--goto file:line:column` to open a location in a file. For paths with spaces, quote the full argument according to the shell you're using.

Example:

```powershell
code --goto "src\app.js:42:8"
```

The line and column are typically one-based. Confirm the file path is relative to the terminal's current directory or use an absolute path.

## 3. Compare files and wait for the editor

The `--diff` option opens two files in a diff editor:

```powershell
code --diff before.txt after.txt
```

This is useful for reviewing generated text or comparing configuration. VS Code's diff view is read-oriented unless you switch to editing a side. Inspect the files before trusting the output.

The `--wait` option can keep the launching process open until the files or window are closed, which helps integrate VS Code with another program or script. Check `code --help` for the exact combination supported by your version. Do not use automation that waits forever without a clear exit condition.

## 4. Profiles and isolated instances

Use `--profile` to open a folder with a named profile:

```powershell
code D:\projects\sample-app --profile "Web Development"
```

If the named profile does not exist, VS Code may create an empty one. Check the Profiles UI before relying on a name. Profiles help separate settings and extensions for different kinds of work.

For diagnostic or isolated runs, `--user-data-dir` creates a separate user data directory and `--extensions-dir` can specify a separate extension location. These options create independent settings and extension state, so use a temporary directory you control and clean it up only after confirming it contains no needed data. Avoid running multiple instances against the same custom data directory simultaneously.

## 5. Manage extensions from the CLI

The CLI can list, install, and uninstall extensions. The extension ID is usually `publisher.extension`, not just its display name.

```powershell
code --list-extensions
code --list-extensions --show-versions
code --install-extension publisher.extension
```

Install only extensions you trust. The command does not prove that an extension is appropriate or safe; verify its publisher and purpose in the Marketplace. For profiles, the CLI can accept a profile option for extension operations; verify syntax with the current `code --help` output.

For teams, prefer workspace recommendations or documented setup rather than a script that silently installs a large collection of extensions. Extension updates and compatibility are managed separately from application dependencies.

## 6. Diagnostic and advanced switches

The CLI provides diagnostic options such as `--status` to print process usage and `--performance`/startup profiling options for investigating performance. `--disable-extensions` can help test whether extensions contribute to an issue. These options do not fix the root cause; they gather evidence or change the launch environment.

Use diagnostics carefully:

1. Save work and note the normal behavior.
2. Reproduce the issue with the smallest relevant project.
3. Run one diagnostic switch at a time.
4. Capture the output and compare it with the baseline.
5. Restore the normal launch command and configuration.

Some switches can upload logs or connect to remote environments. Read the help text before use and follow your privacy policy. Do not share logs containing private paths, hostnames, or tokens.

## 7. Use `code` in scripts responsibly

Automation might open a project, compare generated files, or run a dedicated profile. Prefer explicit paths, quote arguments, and fail clearly when the CLI is not installed. Keep commands cross-platform when a team uses multiple operating systems, or document platform-specific variants.

Example PowerShell script that opens a project:

```powershell
$projectPath = Join-Path $PSScriptRoot "..\sample-app"
if (-not (Test-Path $projectPath)) {
    throw "Project folder not found: $projectPath"
}
code $projectPath
```

This script verifies the path before launching. A shell script that calls `code` should do similar checks. Avoid storing secrets in scripts or passing them as command-line arguments, which may be captured in history or process information.

## 8. Remote CLI use

The CLI can target remote environments using supported switches and remote authorities, such as WSL or SSH. The exact syntax depends on the remote extension and host configuration. Follow the official remote setup guide and check `code --help`. Confirm the target host and path before editing or running commands; a remote launch can work on a different machine than your terminal suggests.

## Troubleshooting

### `code` is not recognized

The command may not be installed on PATH or your terminal may not have refreshed its environment. Follow the OS setup guide, restart the terminal, and run `code --version`.

### The wrong project opens

Check the terminal's current directory, quote spaces, and verify the path. Use an absolute path for automation when possible.

### Extension installation fails

Check the extension ID, network access, Marketplace policy, and profile target. Read the CLI error and Marketplace listing; do not download an untrusted VSIX to bypass a failure.

### A diagnostic command changes normal behavior

Options such as disabling extensions or using a separate user-data directory intentionally change the launch context. Restart without those switches to return to your normal profile.

## Exercises

1. Run `code --help` and locate the options for opening folders and comparing files.
2. Open a project with `code .` from its root and confirm the right folder appears in Explorer.
3. Open a file at line 10 using `--goto`.
4. List installed extension IDs and explain why an ID should be verified before automating installation.
5. Run VS Code with extensions disabled for a diagnostic test, then reopen normally.

## Exercise answers

1. The local help output lists switches supported by your build; search for `--diff`, `--goto`, and opening paths.
2. Navigate to the project directory, run `code .`, and check the Explorer root. If a different window is reused, inspect its workspace name.
3. Example: `code --goto "README.md:10:1"`. Quote paths with spaces and verify the requested line exists.
4. Run `code --list-extensions`. Verify publisher and extension purpose in the Marketplace because a misspelled or spoofed ID could install a different extension.
5. Run `code --disable-extensions .` from the project root, compare the symptom, then close that diagnostic window and run `code .` normally.

## Challenge: make a safe project launcher

Create a small script that opens a known project using your `Writing` or `Web Development` profile. The script must resolve its path relative to the script, verify that the folder exists, quote the profile name, and fail with a readable error when `code` is unavailable.

### Challenge solution

In PowerShell:

```powershell
$ErrorActionPreference = "Stop"
$projectPath = Join-Path $PSScriptRoot "..\sample-app"
if (-not (Test-Path $projectPath)) { throw "Missing project: $projectPath" }
if (-not (Get-Command code -ErrorAction SilentlyContinue)) { throw "VS Code CLI is not on PATH" }
code $projectPath --profile "Web Development"
```

The exact argument order should be checked with the installed CLI help. Use no secrets. Test the script from a different working directory so it proves the path is based on `$PSScriptRoot`, then inspect the opened folder and profile.

## Key takeaways

- Use `code --help` and `code --version` to verify the installed CLI.
- `code .` opens the current project folder; quote paths with spaces.
- Profiles, extension management, diff, and diagnostics are available through CLI options.
- Automation should validate paths, avoid secrets, and make its target clear.
- Diagnostic switches change context; return to a normal launch after testing.

## References

- [VS Code Command Line Interface](https://code.visualstudio.com/docs/configure/command-line)
- [Profiles in VS Code](https://code.visualstudio.com/docs/configure/profiles)
- [Extension Marketplace](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace)
- [Integrated terminal](https://code.visualstudio.com/docs/terminal/basics)
