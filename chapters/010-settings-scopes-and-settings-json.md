# Chapter 010: Settings Scopes and Settings JSON

VS Code settings control how the editor and workbench behave. You can change them through the graphical Settings editor or by editing JSON. The most important decision is not which file to open; it is **which scope should own the preference**. A personal preference belongs in your user settings. A rule that should travel with one repository may belong in workspace settings. This chapter explains common scopes, JSON syntax, precedence, and safe ways to experiment.

## Learning goals

By the end, you will be able to open Settings, search for a setting by name, switch between User and Workspace scopes, edit a setting in JSON, use language-specific settings, understand that managed policies can override you, and diagnose common JSON mistakes.

## 1. Open the Settings editor

Open Settings from the gear-shaped Manage menu or use the Settings command from the Command Palette. On Windows/Linux the common shortcut is `Ctrl+,`; macOS commonly uses `Cmd+,`. The Settings editor provides a search box, setting descriptions, controls for many values, and an icon or command to open `settings.json` directly.

Search by behavior rather than guessing a key. For example, search `word wrap`, `font size`, or `auto save`. Read the description and inspect its scope before changing it. Some settings are global, some apply only to a language, and some are controlled by extensions or policies.

### Example: turn on word wrap for your account

1. Open Settings.
2. Search `editor.wordWrap`.
3. Choose the User tab if you want the preference in all your projects.
4. Set the value to `on`.
5. Open a long text file and verify that it wraps visually.

The preference changes how text is displayed, not the line breaks stored in a file.

## 2. Common settings scopes

| Scope | Applies to | Example use |
| --- | --- | --- |
| Default | Built-in value when you have not overridden it | See VS Code's normal behavior |
| User | Your VS Code profile across workspaces | Preferred font size |
| Workspace | One folder or saved workspace | Team Markdown word wrap |
| Workspace Folder | One folder within a multi-root workspace | Folder-specific behavior |
| Remote | Connected remote environment, where supported | Remote tool preferences |
| Policy | Organization-managed values | Required security or enterprise controls |

Not every setting supports every scope. The Settings editor indicates whether a setting can be configured at User, Workspace, or another level. A policy setting can take precedence over user choices; if an organization manages the setting, ask the administrator rather than attempting to bypass it. Consult the official [User and Workspace Settings documentation](https://code.visualstudio.com/docs/configure/settings) for current supported scopes and behavior.

## 3. Choose the right scope

Use **User settings** for a preference that reflects how you personally work in most projects: font size, color theme, or editor cursor style. Use **Workspace settings** for project conventions: Markdown wrapping, recommended file exclusions, or project-specific formatter behavior. Do not put a private local path or personal token in a workspace file that may be committed to a public repository.

### Example: personal and shared preferences

Your preferred editor font size is personal, so set it in User settings. Your team wants Markdown files in a repository to wrap lines for easier review, so add a language-specific setting in that workspace. When another contributor opens the same repository, the shared workspace rule applies to them, but your personal font size stays personal.

Workspace settings are stored under the project's `.vscode/settings.json` for a folder workspace, or in a `.code-workspace` file for a saved workspace. Review that file as code: it affects the editor and may be shared through version control.

## 4. Edit settings as JSON

JSON is a text format with objects, property names, strings, numbers, booleans, arrays, and nested objects. Property names and strings use double quotes. Properties are separated by commas. Standard JSON does not allow comments or a trailing comma after the last property.

### Example: a minimal settings file

```json
{
  "editor.wordWrap": "on",
  "editor.minimap.enabled": false,
  "editor.tabSize": 2
}
```

This sets visual word wrap on, hides the minimap, and uses a tab size of two for applicable files. A setting key must exist and its value must have the expected type. If the editor underlines a property or value, hover the diagnostic or check the setting description.

### Example: language-specific configuration

```json
{
  "[markdown]": {
    "editor.wordWrap": "on",
    "editor.defaultFormatter": "some.publisher-extension"
  }
}
```

This block applies its editor settings to Markdown language files. The formatter ID is only an example; use an installed formatter's real identifier or omit that line. If multiple formatters are installed, choose deliberately. Chapter 016 discusses formatter setup.

## 5. JSON editing mistakes

### Missing comma

Incorrect:

```json
{
  "editor.wordWrap": "on"
  "editor.tabSize": 2
}
```

Correct:

```json
{
  "editor.wordWrap": "on",
  "editor.tabSize": 2
}
```

### Wrong value type

If a setting expects a Boolean, use `true` or `false`, not the string `"true"`. If it expects a string, use quotes. The Settings editor often prevents invalid values; JSON editing is flexible but requires attention to the setting's documented type.

### Comments or trailing commas

VS Code's JSON-with-comments language mode may accept comments in settings files, but those files are not necessarily valid strict JSON for another tool. To maximize compatibility when copying settings into a project's JSON configuration, use strict JSON unless comments are explicitly supported.

## 6. Settings precedence and conflicts

The effective value may come from more than one scope. A workspace value can override a user-level choice when the setting supports that scope. A language-specific setting can further specialize behavior for a file. Organization policy may override settings that users would otherwise change. The Settings editor usually shows where a value is configured and can indicate that a value is overridden.

### Example: why the setting appears unchanged

You set `editor.wordWrap` to `on` in User settings, but it remains off in one repository. Open Settings while that workspace is active and search the setting. Check whether Workspace settings or a policy supplies another value. Do not keep changing the User value; find and understand the more specific source.

## 7. Files that affect visibility and search

`files.exclude` affects which files appear in Explorer. `search.exclude` affects workspace search. `.gitignore` affects Git's default treatment of untracked files and can also influence VS Code search behavior. These mechanisms have different purposes and interact in some cases. An exclusion hides or filters a file in a view; it does not delete the file.

### Example: hide generated folders in Explorer

```json
{
  "files.exclude": {
    "**/node_modules": true,
    "**/dist": true
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/dist": true
  }
}
```

This hides matching generated directories from Explorer and Search. Do not use exclusions to conceal secrets instead of removing them from source control. Sensitive files require proper secret handling and Git history review.

## 8. Discover, reset, and compare settings

Search Settings by name or plain-language description. Use the setting's gear menu or context action to reset an override to its default, where available. You can compare User and Workspace tabs to see why a value differs. Avoid resetting all settings as the first troubleshooting step; isolate the one setting involved.

Before making a group of changes, record the original values or commit the workspace configuration. After editing JSON, watch the Problems view for syntax diagnostics. A malformed user settings file may affect your editor broadly; fix the reported JSON error before experimenting further.

## 9. Common mistakes

- **Putting personal preferences in the project:** other contributors may inherit them unexpectedly.
- **Putting project conventions only in User settings:** teammates will not receive them.
- **Editing JSON with invalid commas or value types:** use diagnostics and the setting description.
- **Assuming every setting supports Workspace scope:** confirm the scope shown in Settings.
- **Trying to override an organization policy:** policy-managed values require an administrator.
- **Treating exclude settings as deletion or security controls:** excluded files remain on disk and may still be accessible.
- **Copying a formatter ID from an example:** use the actual extension identifier installed in your environment.

## Exercises

### Exercise 1: choose the scope

You want a larger font in every project you open. Which scope is most appropriate?

### Exercise 2: choose the scope again

A team repository wants Markdown word wrap enabled for all contributors. Where can the team store it?

### Exercise 3: find a JSON syntax error

What is wrong with this settings object?

```json
{
  "editor.minimap.enabled": false,
  "editor.wordWrap": on,
}
```

### Exercise 4: explain a hidden file

A file disappears from Explorer after changing `files.exclude`. Has it been removed from disk?

## Exercise answers

### Answer 1

Use User settings because the preference should apply across your workspaces.

### Answer 2

Use workspace settings, typically in `.vscode/settings.json`, after checking that the setting supports workspace scope and that the team wants to share it.

### Answer 3

`on` must be a quoted string (`"on"`), and strict JSON does not allow the trailing comma after the last property. Remove the comma and quote the value.

### Answer 4

No. `files.exclude` affects Explorer visibility. The file remains on disk unless you explicitly delete it.

## Challenge: configure a project without changing global preferences

Create a practice folder with a README and a Markdown notes file. Keep your preferred font size in User settings. Add a workspace setting that wraps Markdown and hides a generated `dist` folder from Explorer and Search. Verify the workspace setting affects only this folder, then inspect the `.vscode/settings.json` diff and confirm it contains no private path or token.

### One possible solution

In the project's `.vscode/settings.json`, write:

```json
{
  "[markdown]": {
    "editor.wordWrap": "on"
  },
  "files.exclude": {
    "**/dist": true
  },
  "search.exclude": {
    "**/dist": true
  }
}
```

Set font size separately under the User tab in Settings. Open a Markdown file in the practice workspace to verify wrapping. Create a sample `dist` folder and confirm it is hidden from Explorer/Search but still exists on disk. Review the JSON and ensure no machine-specific information is included.

## Key takeaways

- Settings have scopes; choose the least broad scope that accomplishes the goal.
- Workspace settings can be shared and should be reviewed before commit.
- The Settings editor helps identify supported values and current overrides.
- JSON errors, wrong types, or higher-precedence values can make a change appear ineffective.
- Exclude settings filter views; they do not delete files or protect secrets.

## References

- [User and Workspace Settings](https://code.visualstudio.com/docs/configure/settings)
- [Workspace settings](https://code.visualstudio.com/docs/editing/workspaces/workspaces)
- [Glob Patterns](https://code.visualstudio.com/docs/editor/glob-patterns)
- [Settings Sync](https://code.visualstudio.com/docs/configure/settings-sync)
