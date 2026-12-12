# Chapter 036: Extension Development and the Customization API

## Learning goals

VS Code extensions add commands, languages, views, themes, debuggers, and integrations. This chapter walks through scaffolding a small command extension, understanding `package.json`, registering a command, testing in an Extension Development Host, keeping activation focused, packaging a VSIX, and considering accessibility and security. The API evolves, so use the current official reference for exact fields and supported minimum versions.

## 1. Before you build an extension

Start with a user problem, not an API. Ask whether an existing VS Code feature or extension already solves it. Write down the user, the trigger, expected result, and failure behavior. A small extension that contributes one clear command is easier to learn than a large extension with a custom UI.

The extension generator can scaffold a TypeScript or JavaScript project. Current documentation shows using Node.js and Git with the VS Code Extension Generator. For a one-time scaffold, a command such as `npx --package yo --package generator-code -- yo code` avoids a global generator installation. Review what the generator creates before running scripts or publishing anything.

## 2. Extension project structure

A simple generated extension commonly includes:

```text
hello-extension/
  .vscode/launch.json
  src/extension.ts
  package.json
  tsconfig.json
  README.md
```

`package.json` describes the extension name, publisher, version, VS Code engine compatibility, entry point, scripts, and contributions. `src/extension.ts` contains implementation code. The generator may include tests, linting, and packaging scripts. Read each file rather than assuming every generated choice fits your extension.

The `engines.vscode` field declares the minimum compatible VS Code API version. Avoid using an API newer than the declared engine. Test against the oldest version you claim to support when practical.

## 3. Contribute a Command

Commands are a useful first extension feature. The extension manifest contributes a command ID and title to the Command Palette. The extension code registers a handler for that ID.

Example manifest fragment:

```jsonc
{
  "name": "hello-extension",
  "displayName": "Hello Extension",
  "publisher": "example-publisher",
  "version": "0.0.1",
  "engines": { "vscode": "^1.90.0" },
  "main": "./out/extension.js",
  "contributes": {
    "commands": [
      {
        "command": "helloExtension.sayHello",
        "title": "Hello Extension: Say Hello"
      }
    ]
  }
}
```

The publisher and engine version are examples; choose real metadata and match the generated build output. The `main` path must point to the compiled extension entry file if TypeScript compilation is used.

Register the command in TypeScript:

```ts
import * as vscode from "vscode";

export function activate(context: vscode.ExtensionContext) {
  const command = vscode.commands.registerCommand(
    "helloExtension.sayHello",
    () => vscode.window.showInformationMessage("Hello from my extension!")
  );
  context.subscriptions.push(command);
}

export function deactivate() {}
```

`activate` runs when the extension is activated. `context.subscriptions` ensures disposables are cleaned up when the extension is deactivated. A simple command may not need custom work in `deactivate`, but long-lived resources should be disposed.

## 4. Activation events and contribution points

An activation event tells VS Code when the extension should load. Extensions should activate only when needed to avoid unnecessary work. Commands contributed through the `commands` manifest automatically activate when invoked in VS Code 1.74 and later; older supported versions may require explicit `onCommand` activation events. Check the current activation events documentation and the extension's `engines.vscode` before deciding.

Contribution points describe features such as commands, menus, keybindings, configuration, views, languages, and themes. Prefer declarative contributions when the API provides them. They make features discoverable and can reduce custom code. Add a keybinding only when it provides meaningful value and avoid collisions with common shortcuts.

## 5. Run and debug the extension

Use the generated **Run Extension** launch configuration or press `F5` to start an Extension Development Host, a separate VS Code window that loads your extension for testing. Use the main window for editing and the development host for exercising the extension. Open the Command Palette in the development host and run your command.

Set breakpoints in the extension source and inspect the Debug Console. If TypeScript is compiled to JavaScript, source maps should let the debugger map runtime code to the source. Check the build task and output channel if the development host does not load recent code. Restart the host after changing the manifest or activation behavior when required.

Test more than the happy path. Try canceling input, opening no workspace, opening an unsupported file, and invoking the command twice. Confirm error messages are useful and the extension does not modify files unexpectedly.

## 6. Add configuration and user input

Use contributed configuration for user choices instead of hard-coding machine-specific paths. Describe each setting, provide a safe default, and validate values. When a command asks for input, support cancellation and explain what happens next. Do not log secrets or place sensitive values in extension settings unless the API and product guidance explicitly provide a secure mechanism.

Example: a “format current file” command should check that an editor exists, determine whether the document language is supported, and report a clear message when it cannot proceed. Do not silently change unrelated files.

## 7. Accessibility and user experience

Follow the VS Code UX guidelines. Use clear command names and consistent labels. Provide keyboard access for custom views and avoid relying on color alone. Webviews need accessible headings, labels, focus order, and keyboard behavior. Respect theme colors where possible. Keep notifications concise and do not show a success message for an action that failed.

Consider performance. Avoid expensive startup work, synchronous filesystem scanning, and repeated network calls. Use activation events and asynchronous APIs appropriately. Handle cancellation for long operations and provide progress when a task takes time.

## 8. Tests and compatibility

Automated tests should verify the extension's behavior and important edge cases. Use the generated test harness or current extension API testing guidance. Mock external services and keep tests deterministic. Test on the minimum VS Code version you claim to support and on relevant operating systems when the extension uses platform-specific paths or binaries.

Maintain dependencies and inspect their licenses and security posture. Keep a changelog or release notes if users depend on behavior. Follow SemVer thoughtfully if publishing updates: users may automatically receive newer versions.

## 9. Package and share a VSIX

`vsce` is the command-line tool for packaging and publishing extensions. Packaging creates a `.vsix` file that can be installed locally or shared privately:

```bash
npx @vscode/vsce package
```

The exact invocation depends on how `vsce` is installed and the project scripts. Inspect the produced package and exclude development artifacts or secrets. A VSIX can be installed with the Extensions view's **Install from VSIX** action or the `code --install-extension path/to/file.vsix` CLI command.

Publishing to the Marketplace requires publisher setup, credentials, and a deliberate release. Test and package first; do not publish a package just to verify that it builds. Review the official publishing documentation for current marketplace requirements and security constraints.

## Troubleshooting

### Command does not appear

Check that the command is in `contributes.commands`, the manifest is valid, and the development host loaded the latest build. Confirm command ID spelling matches the registered ID exactly.

### Command appears but does nothing

Inspect the Extension Host output and Debug Console. Confirm `activate` ran and the handler registered. Add a breakpoint or temporary diagnostic message and test in the Extension Development Host.

### Extension fails to load

Check compilation output, `main` path, `engines.vscode`, and activation behavior. Verify the generated JavaScript exists where the manifest expects it.

### VSIX contains unwanted files

Inspect ignore/package inclusion rules and the VSIX contents. Exclude test output, local configuration, credentials, and large generated files. Repackage and inspect before sharing.

## Exercises

1. Scaffold a TypeScript extension and identify the manifest, entry point, and launch configuration.
2. Add a command that shows an information message. Run it in the Extension Development Host.
3. Change the command to handle the absence of an active editor with a useful message.
4. Add one automated test for a small pure helper function.
5. Package the extension as a VSIX and inspect the archive without publishing it.

## Exercise answers

1. The manifest is `package.json`; the entry point is referenced by `main`; the generated `.vscode/launch.json` starts an Extension Development Host.
2. Add a `contributes.commands` entry, register the matching command ID in `activate`, build, press `F5`, and run the command from the development host's Command Palette.
3. Check `vscode.window.activeTextEditor` and return or show a message if it is missing. Do not access document properties until the editor exists.
4. Put logic that does not depend on VS Code APIs in a helper, then test normal and boundary inputs with the project's test runner.
5. Run the project's package script or `vsce package`, then inspect the VSIX files. Confirm no secrets, local paths, or development-only artifacts are included.

## Challenge: build a “Copy file path” helper

Create a command that copies the active editor's file path to the clipboard. If there is no active file or the document is untitled, show a clear message. Add a manifest command contribution, register and dispose of the command, test in the development host, and package a VSIX for local testing.

### Challenge solution

In the handler, read `vscode.window.activeTextEditor`. If it is absent or the document URI is not a filesystem file, show an informational message and return. Otherwise call `vscode.env.clipboard.writeText(editor.document.uri.fsPath)` and report success. Consider platform-specific path presentation if the user expects a URI or workspace-relative path. Test both an open file and an untitled editor, then package and install the VSIX locally. Do not publish it without review and publisher setup.

## Key takeaways

- Extensions combine a manifest, activation logic, contributions, and API handlers.
- Use the generator, Extension Development Host, and debugger for an iterative workflow.
- Keep activation and startup work small; dispose resources and handle cancellation.
- Test edge cases, accessibility, compatibility, and package contents.
- Package locally before considering a deliberate Marketplace release.

## References

- [Your first VS Code extension](https://code.visualstudio.com/api/get-started/your-first-extension)
- [Extension anatomy](https://code.visualstudio.com/api/get-started/extension-anatomy)
- [Activation events](https://code.visualstudio.com/api/references/activation-events)
- [VS Code extension API reference](https://code.visualstudio.com/api/references/vscode-api)
- [Publishing extensions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
- [Extension UX Guidelines](https://code.visualstudio.com/api/ux-guidelines/overview)
