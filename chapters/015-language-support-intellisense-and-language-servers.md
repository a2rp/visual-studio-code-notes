# Chapter 015: Language Support, IntelliSense, and Language Servers

VS Code can recognize a file's language and offer features such as syntax highlighting, completions, hover information, diagnostics, navigation, and refactoring. The amount of support varies. Some common language features are built in; richer support may come from an extension, an SDK, a project configuration, or a language server. This chapter explains what those layers do and how to tell whether language assistance is actually working.

## Learning goals

You will learn to check a file's language mode, distinguish syntax coloring from IntelliSense, use completion and hover, understand language-server roles at a beginner level, diagnose missing features, configure file associations, and avoid treating editor diagnostics as a guaranteed build result.

## 1. Language mode starts with the file

VS Code usually chooses a language mode from a file's extension. A `.js` file is commonly treated as JavaScript, `.py` as Python, and `.md` as Markdown. The language mode appears on the Status Bar. A file with an unrecognized extension may be treated as Plain Text. Changing the language mode changes editor behavior for the current file; it does not rename the file, convert its contents, or install a compiler.

### Example: change a temporary file's mode

Create `sample.txt` with:

```javascript
const total = 2 + 3;
console.log(total);
```

Click the language mode indicator in the Status Bar and select JavaScript. Syntax colors and some editor commands may change. Save the file as `sample.js` if it is intended to be JavaScript source. Neither action installs Node.js or proves the code can run.

For a repeated extension mapping, `files.associations` can map a file pattern to a language identifier. For example:

```json
{
  "files.associations": {
    "*.config-js": "javascript"
  }
}
```

Use the language identifier shown in **Change Language Mode**; exact identifiers can differ from friendly display names. Keep file associations in User settings unless a project-specific mapping is intentionally shared.

## 2. Language support is layered

Language features can come from several sources:

1. **Basic editor recognition:** file extension, syntax coloring, bracket matching, and comment behavior.
2. **Language extension:** adds completions, navigation, diagnostics, debugging, or project awareness.
3. **Language SDK/runtime:** compiler or interpreter needed to build or run a program.
4. **Project configuration:** manifests, references, settings, dependencies, and source roots that guide analysis.
5. **Language server or service:** analyzes code and communicates results to the editor.

These layers are not interchangeable. A colorized file may still lack IntelliSense. An extension may provide completions but require a separate SDK. A diagnostic may show an error that the project's build tool interprets differently.

## 3. IntelliSense features

**IntelliSense** is the set of language-aware editing aids. Depending on the language provider, it can include:

- **Completions:** names or constructs suggested while you type.
- **Hover:** a short description or type when you point at a symbol.
- **Signature help:** a function's parameters while you write a call.
- **Diagnostics:** warnings and errors shown inline and in Problems.
- **Go to Definition and references:** navigate between declarations and uses.
- **Refactorings:** rename or reorganize code using project information.

Trigger suggestions with `Ctrl+Space` on Windows/Linux or the corresponding platform binding. Typing `.` may trigger members for some languages. Use arrow keys to inspect suggestions; `Enter` or `Tab` may accept the selected item according to the current setting. Read the completion detail before accepting—do not press Tab blindly if you intended to insert indentation.

### Example: use completion and parameter hints

In a JavaScript project, type `console.` and wait for suggestions. Select `log`, then type `(`. If the language service supports it, parameter information appears. Hover over a built-in object or function to see documentation. If no suggestions appear, use the Command Palette to run Trigger Suggest and check the language mode and installed language support.

## 4. Language servers

A **language server** is an analysis process that can provide language features to an editor through the Language Server Protocol (LSP). VS Code or a language extension acts as a client; the server analyzes files and returns information such as completions and diagnostics. This arrangement lets language tools work across editors and allows the analysis engine to be implemented independently of the VS Code UI.

As a learner, you usually do not need to install or configure an LSP directly. Install the recommended language extension, follow its project setup instructions, and let it start its server. More advanced users can inspect the extension's Output channel when a server fails. Extension developers can read Microsoft's [Language Server Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide).

### Example: why project context matters

Open one `.ts` file by itself and compare it with opening the folder containing `package.json` and `tsconfig.json`. The language service can often provide better completions and diagnostics when it sees project dependencies and compiler options. If a workspace is large, indexing may take time. Wait for initialization and inspect the extension's output before repeatedly reinstalling it.

## 5. Diagnostics are advice from a tool

Diagnostics can be supplied by the language service, compiler, linter, or extension. The Problems view shows source and severity where available. A red underline may be an error, a warning, or a rule from an optional tool. A successful build does not guarantee that the editor has no warnings; an editor warning does not always mean the build fails.

### Example: missing import versus missing SDK

If the editor marks an import as unresolved, first check that the dependency is installed and the project is opened at the correct root. If it marks the whole language as unsupported, check the language extension. If the terminal cannot find the compiler/runtime, install or configure the separate SDK. Identify which layer reports the problem before changing settings.

## 6. Language extensions and external tools

Before installing a language extension, check its supported language versions, project type, debugger requirements, and whether it bundles or expects an external executable. Some extensions include built-in language services; others call external tools. Follow the extension's README and the language's official install documentation. In remote workspaces, install the extension in the environment where it needs to analyze or execute code.

Extensions can conflict—for example, two language servers may both attempt to provide formatting or diagnostics. Disable one extension in a practice workspace to isolate the problem. Avoid installing multiple overlapping language packs without a reason.

## 7. When IntelliSense is missing

Use this checklist:

1. Check the file extension and language mode in the Status Bar.
2. Open the project folder rather than only one file.
3. Confirm the appropriate extension is installed, enabled, and running in the right host.
4. Check whether the language SDK or dependencies are required.
5. Wait for indexing or project restore to finish.
6. Trigger suggestions manually with the current shortcut.
7. Inspect the Problems view and relevant Output channel for errors.
8. Test the compiler or interpreter in the terminal to separate editor support from runtime setup.

### Example: Python file without completions

Check that the file is recognized as Python, the Python extension is enabled, and the correct interpreter is selected. If the workspace requires dependencies, follow the project's environment setup. A valid interpreter is needed for some features; selecting the wrong interpreter may make installed packages appear missing.

## 8. AI suggestions are a separate layer

AI code completion or chat may appear alongside traditional language completions. AI suggestions can be probabilistic and may require an account, service access, or organization policy approval. Treat them as proposals: review the output, understand code before accepting it, and follow privacy rules for sending project context to a service. Ordinary IntelliSense and a compiler remain useful even when AI features are unavailable.

## Exercises

### Exercise 1: recognize language mode

How can you check whether a file is being treated as JavaScript or Plain Text?

### Exercise 2: completion versus runtime

IntelliSense shows `console.log`, but the terminal says `node` is not recognized. Which layer is likely missing or misconfigured?

### Exercise 3: improve project analysis

Completions are incomplete when one source file is open by itself. Name one action that can provide more context.

### Exercise 4: interpret a warning

The Problems view shows an editor warning but the build succeeds. What information should you inspect?

## Exercise answers

### Answer 1

Read the language indicator in the Status Bar. You can select it or run Change Language Mode from the Command Palette.

### Answer 2

The Node.js runtime or its `PATH` configuration is likely missing. IntelliSense is an editor feature and does not itself install the runtime.

### Answer 3

Open the project folder containing its manifest and configuration so the language service can analyze the project and dependencies.

### Answer 4

Inspect the diagnostic source, severity, message, extension or tool that produced it, and the project's build/test result. Then decide whether it represents a defect or an optional style rule.

## Challenge: diagnose a language-support issue

Create `sample.js` with a small function and open only that file. Observe the language mode, completion behavior, and Problems entries. Then open the containing folder, add a `package.json` with a basic project name, and compare. If suggestions do not appear, check language mode, extension state, project root, and the installed runtime separately. Record which feature came from VS Code, an extension, and Node.js.

### One possible solution

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("Mina"));
```

Confirm that `sample.js` uses JavaScript language mode. Open its folder as the workspace and use Trigger Suggest after typing `console.`. Inspect Problems and the extension's Output channel if analysis is missing. Run `node --version` in the terminal to test the runtime separately; if the command is missing, install Node.js from its official source or follow your environment's setup instructions. Syntax coloring is editor recognition; suggestions are language support; executing the file is Node.js.

## Key takeaways

- A file's language mode selects editor behavior but does not install a compiler or runtime.
- IntelliSense features depend on language support, project context, dependencies, and sometimes an SDK.
- Language servers provide analysis through a client/server protocol; most users configure them through extensions.
- Treat diagnostics as messages from identifiable tools and validate important behavior with the project's build or tests.

## References

- [Programming Languages in VS Code](https://code.visualstudio.com/docs/languages/overview)
- [IntelliSense](https://code.visualstudio.com/docs/editing/intellisense)
- [Language Identifiers](https://code.visualstudio.com/docs/languages/identifiers)
- [Code Navigation](https://code.visualstudio.com/docs/editing/editingevolved)
- [Language Server Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide)
