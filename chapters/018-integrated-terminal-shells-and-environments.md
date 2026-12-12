# Chapter 018: Integrated Terminal, Shells, and Environments

## What you will learn

By the end of this chapter, you will be able to open and control VS Code's integrated terminal, choose the right shell, run commands from the project directory, create repeatable terminal profiles, understand environment variables, and diagnose common command-line problems. The examples use PowerShell, Bash, and Command Prompt where useful. Commands are shell-specific, so read the labels and use the version for your terminal.

## 1. What is the integrated terminal?

A terminal is a text-based way to ask your computer to run programs. VS Code's integrated terminal places a terminal panel inside the editor. It can run the same shells and command-line tools you use outside VS Code, while keeping the terminal associated with the open workspace.

Open it with **Terminal > New Terminal**. The default shortcut is commonly ``Ctrl+` `` on Windows and Linux or ``Control+` `` on macOS; shortcuts can vary by keyboard layout and user configuration. The terminal panel appears at the bottom. You can drag its divider, maximize it, split it, or move it to another panel area.

The terminal is useful for commands such as:

- running a development server (`npm run dev`, `python app.py`, or `dotnet run`);
- installing project dependencies (`npm install`, `python -m pip install -r requirements.txt`);
- running tests or build tools;
- using Git and other command-line programs.

The editor does not replace the shell. It hosts one. If a command fails in VS Code, try the same command in a standalone terminal to determine whether the issue is the shell, the project, or the editor integration.

## 2. Know which shell you are using

The prompt and command syntax reveal the shell. On Windows, common choices include PowerShell, Command Prompt, and Git Bash. On macOS and Linux, Bash, Zsh, and other POSIX-style shells are common. The same goal may need different commands.

| Task | PowerShell | Command Prompt | Bash/Zsh |
|---|---|---|---|
| Show current directory | `Get-Location` | `cd` | `pwd` |
| List files | `Get-ChildItem` | `dir` | `ls` |
| Change directory | `Set-Location src` | `cd src` | `cd src` |
| Clear screen | `Clear-Host` | `cls` | `clear` |

In PowerShell, aliases such as `ls` and `pwd` may exist, but they refer to PowerShell commands and do not behave exactly like their Unix equivalents. Learning the shell's native commands makes scripts clearer.

### Example: inspect a project directory

```powershell
Get-Location
Get-ChildItem
Set-Location .\src
Get-ChildItem
```

Equivalent Bash example:

```bash
pwd
ls
cd ./src
ls
```

Run each line separately at first. Observe how the prompt or working directory changes. Use `cd ..` to move to the parent directory in both PowerShell and Bash.

## 3. The current directory matters

Most commands act relative to the terminal's current working directory. A command such as `npm install` looks for a package manifest in the current directory. If the terminal starts at the wrong location, the command can report that a file is missing even though the file exists elsewhere.

VS Code usually opens a new terminal at the workspace folder, but a multi-root workspace or customized setting can change this. Before running a command, check the prompt or run `Get-Location` (PowerShell), `pwd` (Bash), or `cd` (Command Prompt). Move to the intended folder with `cd`/`Set-Location`.

### Example: launch a project from its root

```powershell
Set-Location D:\projects\weather-app
Get-ChildItem package.json
npm install
npm run dev
```

If `package.json` is not listed, stop and navigate to the directory that contains it. Do not keep running install commands in random parent folders: that can create files in the wrong place.

Paths with spaces need quoting in shells:

```powershell
Set-Location "D:\projects\My Weather App"
```

In Bash, quote the path too:

```bash
cd "/home/sam/projects/My Weather App"
```

## 4. Create terminals and manage terminal tabs

Use **Terminal > New Terminal** to create another terminal. The terminal selector lets you switch between sessions; the plus button creates a session. A split terminal is useful when one pane runs a server and another runs tests or Git commands. Rename terminal sessions with clear names such as `dev server`, `tests`, or `api` so you can find them later.

Terminate a session when you no longer need it. A process may continue running until you stop it, close the terminal, or use its own stop command. For a foreground server, `Ctrl+C` commonly asks the running process to stop. Confirm any prompt before terminating a process whose work you need to preserve.

If the terminal panel is hidden, use **View > Terminal** or the terminal shortcut. If text is too small, adjust the terminal font settings or zoom the window. Terminal settings are searchable through **Preferences: Open Settings**; search for “terminal font size” or “terminal.integrated.”

## 5. Select and customize a terminal profile

A terminal profile defines which shell VS Code launches and which arguments or environment it uses. The profile menu next to the new-terminal control can select an available shell. Choose **Terminal: Select Default Profile** from the Command Palette to set the shell used by new terminals.

Profiles are useful when you regularly use different shells or need a shell with a particular setup. For example, a Windows developer may prefer PowerShell for system administration and Git Bash for Unix-like scripts. A project can also need a shell convention used by its build scripts.

Do not copy an old profile configuration blindly. Profile names and executable paths depend on operating system and installed tools. If a profile no longer starts, open Settings, inspect the configured executable path, and verify that the shell is installed. Remove a stale custom profile or choose a working default.

## 6. Environment variables and project configuration

Environment variables are named values available to a process. They can communicate settings such as a mode, a tool path, or a port number. Different shells use different syntax.

```powershell
# PowerShell: set for this terminal session
$env:APP_MODE = "development"
Write-Output $env:APP_MODE
```

```bash
# Bash/Zsh: set for this command session
export APP_MODE=development
printf '%s\n' "$APP_MODE"
```

In Command Prompt:

```bat
set APP_MODE=development
echo %APP_MODE%
```

Values set this way are generally limited to the current shell process and programs it starts. Persistent environment variables are configured through the operating system or a shell startup file, and changes may require opening a new terminal. Keep secrets such as API tokens out of source files, terminal screenshots, and committed settings. Use the secret-management approach documented by the application or organization.

VS Code also lets you configure environment variables for terminals and debug sessions. Be clear about scope: a value configured for a terminal is not necessarily available to a task, debugger, external terminal, or already-running process. Reopen the relevant process after changing its environment.

## 7. Run commands safely and read errors

A terminal command can change or delete files, install software, or communicate with a service. Read unfamiliar commands before running them. Be particularly cautious with commands that recursively remove files, use administrator privileges, or download and immediately execute scripts. Prefer project documentation and official tool instructions.

When a command fails, read the first useful error, not just the last line. Check:

1. **Location:** Is the terminal in the intended project folder?
2. **Command spelling:** Is the command and its arguments correct for this shell?
3. **Installation:** Is the executable installed and on the PATH?
4. **Project state:** Does the expected manifest or configuration exist?
5. **Permissions/network:** Does the operation require access that is unavailable?

For example, “`npm` is not recognized” usually means Node.js/npm is missing or not on the PATH, rather than a problem with the JavaScript source. Open a new terminal after installing or changing PATH, then check `node --version` and `npm --version`.

## 8. Shell integration and terminal behavior

VS Code can improve terminal interactions with shell integration, which helps it recognize prompts, command boundaries, and working-directory changes. This can enable features such as command navigation and improved links. Support depends on the selected shell and its configuration. If a prompt looks unusual or a shell integration feature is unavailable, test with a clean/default shell profile before changing settings broadly.

The terminal renders text and may interpret links or escape sequences emitted by programs. Avoid pasting commands from untrusted websites without understanding them. When a command contains quotes, pipes, wildcard characters, or variable references, the shell may interpret these characters rather than pass them literally. Quote paths and values deliberately.

## Example: run a simple Python file

Create a folder, open it in VS Code, and add `hello.py`:

```python
name = input("What is your name? ")
print(f"Hello, {name}!")
```

Open a terminal in the folder, then run the command for your platform:

```powershell
python .\hello.py
```

```bash
python3 ./hello.py
```

If the `python` command is not found, verify the interpreter installation and its command name. Some systems provide `python3` instead. You can also use **Python: Select Interpreter** when the Python extension is installed, but selecting an interpreter in the editor does not automatically fix every external terminal PATH issue.

## Common problems and fixes

### The terminal opens in the wrong folder

Check the working directory, then navigate to the folder containing the project manifest. If every new terminal starts incorrectly, inspect the workspace and terminal settings rather than changing directories manually each time.

### A command works outside VS Code but not inside it

The terminals may have different shells, startup files, or PATH values. Compare `Get-Command toolname` in PowerShell or `command -v toolname` in Bash, and inspect the shell profile. Restart VS Code after system PATH changes if necessary.

### The terminal panel is present but input seems frozen

The foreground program may be waiting for input or running continuously. Try its documented quit key; `Ctrl+C` interrupts many command-line processes. If that is not appropriate, use another terminal to inspect the process and avoid force-closing important work.

### A copied command fails because of path syntax

Check whether the instructions target PowerShell, Command Prompt, or Bash. Use the shell's path separators, quoting, and variable syntax. Do not assume a command written for macOS/Linux will run unchanged in Windows PowerShell.

## Exercises

1. Open a new integrated terminal. Print the current directory and list its contents using the native command for your shell.
2. Create two terminal sessions. Rename them `practice` and `server`, and switch between them.
3. In PowerShell, set `COURSE_NAME` to `VS Code`; print it. Repeat in Bash using `export`.
4. Navigate from a project folder into a subfolder and return to the project root. Verify each location.
5. Start a small development server or a long-running command, then stop it using the process's normal method.

## Exercise answers

1. PowerShell: `Get-Location` and `Get-ChildItem`. Bash: `pwd` and `ls`. The results depend on the folder you opened.
2. Use the terminal dropdown or terminal context menu to rename each session; select its name to switch. The exact menu position varies slightly by VS Code version.
3. PowerShell: `$env:COURSE_NAME = "VS Code"; Write-Output $env:COURSE_NAME`. Bash: `export COURSE_NAME="VS Code"; printf '%s\n' "$COURSE_NAME"`.
4. Use `Set-Location .\subfolder` then `Set-Location ..` in PowerShell, or `cd subfolder` then `cd ..` in Bash; run the location command after each move.
5. Run the tool's documented stop command. For many foreground programs, `Ctrl+C` sends an interrupt. Check that the process exits before closing the session.

## Challenge: a repeatable project start

Create a folder called `terminal-practice` containing `hello.py`. Open that folder in VS Code. In a terminal, verify the path, run the file, then create another terminal named `notes` and use it to inspect the files. Do not install anything unless Python is actually missing.

### Challenge solution

From the folder's root, verify the location (`Get-Location` or `pwd`) and list files. Run `python .\hello.py` in PowerShell or `python3 ./hello.py` in Bash. If neither command works, check whether Python is installed and use the command available on your machine. Create the second session through **Terminal > New Terminal**, rename it `notes`, and run the shell's list command there. A successful solution shows the same project file from both sessions and keeps the working server/process in its own terminal when applicable.

## Key takeaways

- The integrated terminal hosts a shell; shell syntax and commands differ.
- Commands run relative to the current working directory, so verify the location first.
- Separate terminals help keep servers, tests, and Git work organized.
- Environment variables have scope; secrets must not be committed.
- Read errors carefully, distinguish PATH problems from project problems, and review unfamiliar commands before running them.

## References

- [Integrated terminal in VS Code](https://code.visualstudio.com/docs/terminal/basics)
- [Terminal profiles](https://code.visualstudio.com/docs/terminal/profiles)
- [Terminal shell integration](https://code.visualstudio.com/docs/terminal/shell-integration)
- [VS Code settings](https://code.visualstudio.com/docs/configure/settings)
