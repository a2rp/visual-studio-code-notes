# Chapter 014: Extensions Marketplace, Installation, and Management

Extensions add capabilities to VS Code: language support, debuggers, themes, snippets, formatters, source-control providers, and connections to other services. The Visual Studio Marketplace makes these add-ons discoverable, but installing an extension is installing software into your development environment. Choose extensions deliberately, understand their publisher and requirements, and keep the installed set manageable.

## Learning goals

You will learn to search the Extensions view, evaluate an extension listing, install and configure an extension, enable/disable/uninstall it, understand extension packs and workspace recommendations, use the CLI for extension management, and investigate extension trust and updates.

## 1. Open the Extensions view

Select Extensions on the Activity Bar or use the Command Palette to run **View: Extensions**. Search by a capability such as `python language`, `markdown formatter`, or `theme`. Results may show a name, publisher, description, install count, and rating. Select a result to read its details page before installing.

An extension has a unique publisher and extension ID, commonly formatted as `publisher.extension`. Read the overview, setup instructions, required tools, settings, dependencies, supported languages, and links to source or support. Popularity is one signal, not proof that an extension is safe or appropriate for your project.

### Example: evaluate an extension listing

Before installing a formatter, ask: Does it support the file type? Is the publisher the expected one? Does the README describe how it formats? Does it require an external executable? Is it maintained? Does the project already specify a formatter? If another extension provides the same function, decide which one should own formatting to avoid conflicting results.

## 2. Install and configure an extension

Select **Install** on the extension details page. After it installs, VS Code may ask to reload or restart the extension host. Some extensions add settings to the Settings editor; others provide a separate command or require an external SDK, compiler, debugger, or language server. Read the extension's instructions instead of assuming installation completes the setup.

### Example: install a Markdown helper

Search the Marketplace for a Markdown feature you need, open the listing, inspect the publisher and documentation, and install it in a practice profile. Open a `.md` file and test only the documented feature. If the extension needs a command-line tool, install that tool from its official source and verify its version in the terminal. Do not install a bundle of unrelated extensions just because one tutorial uses them.

Extensions may run in the local or remote extension host depending on the workspace. In WSL, SSH, or a container window, check whether the extension is installed locally, remotely, or both. The installation location matters because an extension may need to run next to the code, runtime, or files it manages.

## 3. Extension packs and dependencies

An **Extension Pack** groups multiple extensions for convenient installation. The pack itself is not necessarily the feature provider; it installs or recommends separate extensions. Review the list of included extensions and their publishers before installing the pack. Trusting a pack can also mean trusting publishers of its dependencies in versions that use publisher-trust prompts.

An extension may depend on another extension. Inspect the Dependencies section on the details page. If one component causes a problem, disabling a dependency may affect the feature you installed. Keep notes on what each extension contributes so you can troubleshoot later.

## 4. Disable, uninstall, and update

Use the Manage gear on an installed extension to disable it globally, disable it only for a workspace, or uninstall it. **Disable** is useful for temporary troubleshooting; **Uninstall** removes it from the current extension installation. Some actions require restarting the extension host. If a workspace extension is disabled only for that folder, other workspaces may continue to use it.

VS Code can automatically update enabled extensions. You can inspect available updates in the Extensions view, update manually, or control automatic updates through the UI/settings. An extension update can change behavior, so test critical workflows after a significant update. Organizations may manage allowed extensions or update channels; follow policy.

### Example: isolate a suspected extension problem

If formatting stopped working after adding a new extension, open the Extensions view and disable the new extension for the current workspace. Restart the extension host if asked and try formatting again. If the problem disappears, inspect the extension's settings or conflicts with another formatter. Re-enable it if needed; uninstall only after deciding you no longer want it.

## 5. Workspace recommendations

A project can recommend extensions in `.vscode/extensions.json`. Recommendations help teammates discover the tools used by the repository. They do not automatically prove that an extension is required, and users can choose whether to install it. Review recommendation files in a repository just like other configuration.

### Example: a recommendation file

```json
{
  "recommendations": [
    "publisher.markdown-helper"
  ],
  "unwantedRecommendations": []
}
```

Replace the sample ID with a real Marketplace extension identifier that your team has evaluated. Do not add random IDs from a blog post. Workspace recommendations are a convenience; document actual build tools and project setup in the README too.

## 6. Command-line extension management

The `code` CLI can list and manage extensions. For example:

```powershell
code --list-extensions
code --show-versions --list-extensions
code --install-extension publisher.extension
code --uninstall-extension publisher.extension
```

Use a real extension identifier from its Marketplace page. The CLI can be useful for scripting a development environment or installing an extension on a particular profile, but command-line installation may not show the same interactive trust prompt as the Extensions view. Check the current [extension runtime security guide](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security) before automating installs.

You can also download a VSIX package when offline or when a team needs to distribute a specific build. A VSIX is an installable extension package; obtain it from a trusted official source, verify its origin, and check compatibility. Installing a VSIX does not remove the need to assess the extension's publisher and code.

## 7. Extension trust and security

Extensions run with the permissions available to VS Code and the extension host. Depending on what they do, they may read or modify workspace files, make network requests, or start processes. Marketplace measures and publisher prompts reduce some risks but do not make every extension automatically trustworthy. Evaluate publisher identity, source repository, maintenance, permissions, dependencies, and the task's sensitivity.

### Example: a project suggests an unknown extension

You clone a public repository and VS Code recommends a helper extension. Read the repository's documentation and the extension listing. Ask what the extension does and whether the project works without it. In a sensitive work environment, follow your organization's extension allowlist. Do not trust a suggestion simply because it appears in a workspace.

## 8. Profiles and extension organization

Profiles can keep different extension sets for different workflows. A student can have a general profile and a Python profile; a web developer can keep frontend tools separate from database tools. Disable or uninstall extensions that are unused or duplicated. Fewer extensions can reduce startup work, conflicts, update noise, and the amount of software you must review.

## 9. Extension troubleshooting

- **Feature not available:** verify the extension is installed and enabled in the active profile and correct extension host.
- **Extension installed but tool missing:** check whether an external SDK, executable, or project dependency is required.
- **Conflicting formatting:** select a single default formatter per language and review format-on-save settings.
- **Extension fails to activate:** inspect Output or the extension's logs and check compatibility with your VS Code version.
- **CLI install reports an ID error:** copy the exact `publisher.extension` ID from the listing.
- **Workspace cannot access extension:** check local/remote installation and organization policy.
- **Unknown publisher prompt:** verify publisher details and extension origin; decline if you cannot establish trust.

## Exercises

### Exercise 1: evaluate before installing

Name four details to inspect on an extension's Marketplace page before you install it.

### Exercise 2: disable or uninstall?

You want to test whether one extension causes an issue without permanently removing it. Which action should you try first?

### Exercise 3: understand a pack

Does installing an Extension Pack mean that one single extension implements all its features?

### Exercise 4: external dependency

An extension's README says it requires a compiler. Will installing the extension necessarily install the compiler?

## Exercise answers

### Answer 1

Inspect publisher, description, documentation, maintenance/update history, dependencies, required permissions or tools, compatibility, and source/support links. Any four are sufficient.

### Answer 2

Disable the extension, preferably for the affected workspace, and test. Re-enable it when finished if you still need it.

### Answer 3

No. A pack groups separate extensions. Review the included extensions and publishers.

### Answer 4

Not necessarily. The compiler is a separate tool unless the extension documentation explicitly handles its installation. Follow the compiler's official installation instructions.

## Challenge: build a minimal extension profile

Create a profile named `Markdown Practice`. Find one extension that solves a specific Markdown need. Evaluate its publisher, documentation, update information, and external requirements. Install it, verify its feature in a sample file, then disable it and confirm the core editor remains usable. Record its extension ID and the reason you decided to keep or remove it.

### One possible solution

Open Profiles and create `Markdown Practice`. Search the Marketplace for the required feature, inspect the listing and source/support links, then install the chosen extension. Test the documented behavior in a temporary Markdown file. Use the extension's Manage menu to disable it for the workspace and verify that plain text editing and built-in preview still work. If the extension is useful and trusted, re-enable it; otherwise uninstall it. Keep a short record of the extension ID and its role. Exact extension choice depends on the feature you need and the publisher's current maintenance.

## Key takeaways

- Extensions add capabilities, but each is software with permissions and dependencies.
- Check the publisher, documentation, maintenance, and requirements before installation.
- Disable to troubleshoot; uninstall when you no longer need the extension.
- Review Extension Packs, workspace recommendations, and CLI installs rather than accepting them blindly.
- In remote workspaces, confirm which extension host needs the extension.

## References

- [Extension Marketplace](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace)
- [Use extensions in VS Code](https://code.visualstudio.com/docs/configure/extensions/extensions)
- [Extension runtime security](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security)
- [Workspace recommended extensions](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace#_workspace-recommended-extensions)
- [VS Code CLI](https://code.visualstudio.com/docs/configure/command-line)
