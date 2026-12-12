# Chapter 029: Language-Specific Workflows for .NET, Python, Java, and More

## Learning goals

VS Code supports many programming languages through built-in language services and extensions. This chapter explains how to identify the tooling a language needs, select the right runtime or SDK, configure IntelliSense, run and debug a project, and keep environment setup reproducible. Examples focus on Python, Java, and C#/.NET, but the workflow applies to Go, Rust, PHP, C++, and other languages as well.

## 1. Language support has several parts

“VS Code supports a language” can mean syntax coloring, editor services, or a full development workflow. These are separate pieces:

- **Language mode** identifies the file type and enables syntax highlighting.
- **Language server or extension** adds completion, navigation, diagnostics, and refactoring.
- **Runtime/compiler/SDK** builds or executes the program and is usually installed separately.
- **Debugger and test adapter** connect the editor to the language's runtime and framework.
- **Project configuration** describes dependencies, build steps, formatting, and tests.

An extension cannot replace an absent runtime. Conversely, a runtime installed on your computer does not guarantee IntelliSense if the correct extension or project configuration is missing. Start with the official language guide and the repository's README.

## 2. General project workflow

For any language, use this sequence:

1. Open the project root, not just one source file.
2. Identify the runtime, compiler, and project manifest.
3. Install or enable only the relevant extensions.
4. Select the correct interpreter, SDK, or JDK if prompted.
5. Install dependencies using the project's documented, trusted command.
6. Run the smallest example or test from the integrated terminal.
7. Add debugging and formatting after the basic run works.

Use the integrated terminal to verify versions. The selected runtime in VS Code may be different from the system default, so check the status bar and command output. Keep dependency files such as lockfiles or project files in source control according to language conventions.

## 3. Python workflow

Install Python separately from the VS Code Python extension. Open a project folder and run **Python: Select Interpreter** to choose an environment. The selected environment is used for language features and commonly for run/debug actions. A virtual environment isolates project packages from other Python projects.

For example, on Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
python -m pip install -r requirements.txt
```

On macOS/Linux, activation commonly looks like:

```bash
python3 -m venv .venv
source .venv/bin/activate
python --version
python -m pip install -r requirements.txt
```

Use the interpreter picker to select the `.venv` environment if it is not selected automatically. Install testing, linting, or formatting tools into the environment the project actually uses. Do not commit the virtual environment folder; commit dependency declarations instead. Follow the project convention if it uses Conda, uv, Poetry, or another manager.

## 4. Java workflow

Java development requires a compatible Java Development Kit (JDK). Extensions provide language intelligence, project navigation, testing, and debugging. Install a JDK and the Java extensions recommended by the official tutorial or the project. Open the folder containing the Maven or Gradle build file so the Java tooling can import the project.

Check Java from the integrated terminal:

```bash
java --version
javac --version
```

Build or test through the project's wrapper when it has one, for example `./mvnw test` or `./gradlew test` on Unix-like shells. On Windows, wrappers commonly have `.cmd` variants. Use the repository's README rather than guessing commands. If language features remain busy or dependencies are unresolved, inspect the Java status, project import, and output channels.

## 5. C# and .NET workflow

Install the .NET SDK for the project target framework and the C# tooling recommended by the current VS Code documentation. C# Dev Kit adds solution management and integrated testing experiences. Open the solution or project folder and confirm it loads. Use:

```bash
dotnet --info
dotnet restore
dotnet build
dotnet test
```

These commands may contact package sources and create build output. Follow the repository's documented SDK version and package configuration. A project can target a framework that differs from the installed SDK, so read the project file and SDK settings before changing versions.

## 6. Other languages

The same pattern applies elsewhere. For Go, install the Go toolchain and use the Go extension; for Rust, install Rust and use rust-analyzer tooling; for C++, configure a compiler and a language extension; for PHP, install the runtime and any project-specific language server. Check the official language docs for environment variables and debugger setup.

Do not install many overlapping extensions because their features may conflict. Prefer the extension maintained by the language team or widely documented by the project, and review publisher, permissions, update history, and workspace recommendations.

## 7. IntelliSense, formatting, and linting

IntelliSense depends on the project being recognized and the right environment being selected. When completion is incomplete, check whether dependencies are installed and whether the language server has finished loading. Go to Definition and hover details are only as accurate as the language service's project model.

Formatting and linting are distinct. A formatter changes layout; a linter reports possible errors or style issues. Choose the project's configured formatter and linter. Use **Format Document** after confirming the correct formatter is installed. Avoid formatting every file with a new default if it creates unrelated changes. Workspace settings can recommend a formatter, but shared settings should match the repository's conventions.

## 8. Run, debug, and test

First run the documented command in the integrated terminal. This verifies the runtime independently of a launch configuration. Then use the Run and Debug view to create or select a debugger configuration. Language extensions may provide a starter `launch.json`; inspect fields such as program, working directory, arguments, and environment before use.

Use the Testing view when a language extension discovers your test framework. If it is empty, run the test command from the terminal and inspect extension output. Keep the CLI command documented so CI and contributors can reproduce it. Test in the same environment that the project uses, and avoid placing secrets in debug or task configuration files.

## 9. Workspace settings and team consistency

Project-specific settings can live in `.vscode/settings.json`, tasks in `.vscode/tasks.json`, and debugger configurations in `.vscode/launch.json`. Share them only when they help the team and avoid personal paths, credentials, or assumptions about one developer's machine. Document required runtime versions and setup commands in the repository. Use a version manager or toolchain file where the language ecosystem supports one.

## Troubleshooting

### Syntax highlighting works, but completion does not

Syntax highlighting may be built in while IntelliSense requires an extension, runtime, or project import. Confirm the extension is enabled and inspect its output channel for project-loading errors.

### The wrong interpreter or SDK is used

Check the status bar or language command palette, then verify the selected tool with a terminal version command. Select the project environment and open a new terminal.

### Dependencies cannot be found

Use the project's manifest and package manager. Confirm installation occurred in the selected environment. Do not install a global package as a quick fix unless the project explicitly requires it.

### Debugging starts the wrong file

Check the active project root, selected launch configuration, entry point, working directory, and source maps/debug symbols. Run the documented command manually to confirm what should start.

## Exercises

1. Choose a Python project and compare the selected interpreter in VS Code with `python --version` in the integrated terminal.
2. Open a Java or .NET project root and identify its build manifest and runtime/SDK version.
3. Run the project's documented build or test command from the terminal.
4. Format one small file using the project's configured formatter and inspect the diff.
5. Explain why a language extension alone cannot execute every program.

## Exercise answers

1. Use **Python: Select Interpreter** and inspect the status bar; activate or select the same environment in the terminal. Version outputs should be consistent with the project's requirements.
2. Java commonly uses `pom.xml` or `build.gradle`; .NET commonly uses `.csproj` or `.sln`. Read the JDK/target framework settings and compare with `java --version` or `dotnet --info`.
3. Follow the repository's README and run its exact command. A successful build/test exit status is evidence; save any error output for diagnosis.
4. Use **Format Document**, then inspect the Source Control diff. Only intended layout changes should appear.
5. The extension provides editor integration, while execution requires a runtime, compiler, SDK, and sometimes dependencies. Those are separate installations and configurations.

## Challenge: make one language project reproducible

Pick a small Python, Java, or .NET project. Document the required runtime version, install the project's dependencies, select the matching environment in VS Code, run tests, and create a debug configuration only if the project needs custom startup options. Record the exact successful commands in a short setup note without including machine-specific paths or secrets.

### Challenge solution checklist

- The project root and manifest are identified.
- Runtime/SDK requirements are documented and installed.
- VS Code is using the same intended environment as the terminal.
- Dependencies are declared in project files and installed reproducibly.
- Build/tests run using documented commands.
- Shared editor configuration contains no personal paths or secrets.

## Key takeaways

- VS Code's language experience combines editor extensions, runtimes, project files, and tooling.
- Select the right interpreter/JDK/SDK and verify it from the terminal.
- Use project manifests and official language guides rather than guessing installation commands.
- Formatting, linting, testing, and debugging solve different problems.
- Keep team settings reproducible and free of credentials.

## References

- [Programming languages in VS Code](https://code.visualstudio.com/docs/languages/overview)
- [Python in VS Code](https://code.visualstudio.com/docs/languages/python)
- [Python environments](https://code.visualstudio.com/docs/python/environments)
- [Getting started with Java](https://code.visualstudio.com/docs/java/java-tutorial)
- [Working with C#](https://code.visualstudio.com/docs/languages/csharp)
