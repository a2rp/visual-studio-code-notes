# Chapter 011: Profiles, Settings Sync, and Portability

VS Code can be customized for different kinds of work. Profiles group editor settings, extensions, snippets, and interface choices so a web project can use a different setup from a class or a demo. Settings Sync can keep supported preferences aligned across devices. Portable Mode can keep selected editor data beside a supported application package. These features solve different problems; none of them is a backup of your source-code projects.

## Learning goals

You will learn when to use profiles, how workspace associations work, what Settings Sync can and cannot synchronize, how to reason about sync conflicts and account privacy, what Portable Mode is for, and how to experiment without risking your normal configuration.

## 1. Why use profiles?

A **profile** is a named set of VS Code customizations. You might create a Web Development profile with HTML/CSS/JavaScript extensions, a Data Analysis profile with notebook support, or a Presentation profile with a larger font and uncluttered layout. Profiles help separate tool configurations without repeatedly enabling and disabling every extension.

Open the Profiles editor from the Manage menu or **File > Preferences > Profiles**. Create a profile from a template, copy an existing profile, or start with an Empty Profile. An empty profile is useful for testing: it has no user customizations such as settings or extensions, so you can check whether an issue comes from your normal configuration. Exact menus may vary slightly by operating system or release.

### Example: create a clean troubleshooting profile

1. Open the Profiles editor.
2. Choose New Profile and select Empty Profile.
3. Name it `Clean Test`.
4. Open a harmless folder in that profile.
5. Check whether the problem still occurs.

If the problem disappears, an extension or changed setting in your usual profile may be involved. Add extensions back one at a time in the test profile to identify a cause. Do not delete your original profile as the first troubleshooting step.

## 2. Profiles and folders

VS Code can associate a profile with a folder or workspace. When you open that workspace later, its associated profile can be activated. This is helpful if you regularly switch between projects. A profile association is local editor configuration; it does not alter the project's files unless you explicitly add project configuration.

Profiles can be exported or shared so another VS Code user can import a configuration. Review the contents before sharing. Machine-specific settings, local paths, or sensitive details should not be distributed. An exported profile is not a guarantee that every extension or tool works on another operating system.

### Example: separate a web project from general editing

Create a `Web Projects` profile and install only the extensions you need for that project. Associate the profile with a practice website folder. Keep your Default Profile for general text editing. Reopen each folder and check the current profile indicator so you know which settings and extensions are active.

Profiles can also use templates. Templates can change over time or require an internet connection, so treat a template as a starting point and inspect its settings/extensions before relying on it.

## 3. Settings Sync

Built-in **Settings Sync** synchronizes selected VS Code configuration using a Microsoft or GitHub account. Depending on the selected categories and product behavior, it can synchronize supported user settings, keyboard shortcuts, snippets, tasks, UI state, extensions, and profiles. Not all settings synchronize: machine-specific settings, workspace settings, and some other categories have different behavior. Check the current [Settings Sync documentation](https://code.visualstudio.com/docs/configure/settings-sync) before depending on a specific category.

To turn it on, use **Backup and Sync Settings** from the Manage or Accounts menu, choose the categories you want, sign in, and allow the initial merge. You can later use **Settings Sync: Configure** to review selected data. Signing in for Settings Sync is optional; you can use the core editor without enabling it.

### Example: sync only the configuration you need

Suppose you have a desktop and a laptop. You want the same keyboard shortcuts and snippets on both but use different extensions. Configure Settings Sync to include shortcuts and snippets and exclude the extension category if that is supported in your current configuration. On the laptop, verify the synced categories before making major changes. The exact categories and controls are documented by the current VS Code release.

## 4. Conflicts and recovery

Sync conflicts can happen when two devices change the same configuration while offline or when a new device already has different local settings. VS Code can prompt you to keep local data, accept remote data, or compare and merge a conflict. Read the conflict choices carefully: a choice such as replacing remote or local data can overwrite a set of preferences.

VS Code maintains sync backups for supported configuration data. These can help restore an earlier settings snapshot, but they are not a substitute for a backup of your application code, documents, or secrets. Before a major change, export a profile or copy configuration files where appropriate. Avoid copying account tokens or credentials into a profile.

### Example: resolve a settings conflict thoughtfully

Your desktop uses a larger font while your laptop has a new theme. A conflict appears after both devices were offline. Open the conflict diff and determine which setting changed on each device. Merge the font and theme values you want, complete the merge, and then verify both devices. Do not choose “replace all” just to dismiss the prompt unless you truly want one whole side to replace the other.

## 5. Accounts and privacy

Settings Sync sends selected configuration to VS Code's sync service under the account you choose. Review which categories are enabled and the service's current documentation. Do not sync or export secrets as editor settings. Never put an API key, private token, or password in settings or snippets that may travel across devices or be shared.

You can turn off Sync on a device. The current documentation also describes turning off sync across devices and clearing cloud data. Distinguish turning off the feature locally from deleting the synced data everywhere. If you use a managed account, follow your organization's policy and account requirements.

## 6. Portable Mode

Portable Mode keeps VS Code's user data and extensions near the application for supported installation types. This can be useful for a self-contained setup on a removable drive, for a test installation, or in a restricted environment where the ordinary user-data location is not suitable. It is not the normal setup path for most learners.

Portable Mode support and layout differ by operating system and package. The official [Portable Mode guide](https://code.visualstudio.com/docs/setup/portable) currently describes the Windows ZIP archive, Linux TAR.GZ archive, and a macOS application arrangement. For example, the portable data folder is named `data` for Windows/Linux packages and `code-portable-data` beside the macOS app. Follow the current guide exactly; do not try to make a regular installer portable by adding folders beside it. Some portable packages have different update behavior from standard installations.

### Example: understand a portable folder layout

```text
VSCode-portable/
  Code.exe
  data/
    user-data/
    extensions/
```

The `data` directory holds editor configuration and extensions for a supported archive-based install. Keep the folder together when moving it. This does not mean your projects are stored there; project folders remain wherever you created them.

## 7. Profiles, Sync, and Portable Mode compared

| Feature | Main purpose | Does not replace |
| --- | --- | --- |
| Profile | Separate editor customization sets | A project directory or Git branch |
| Settings Sync | Copy selected configuration across devices | A backup of source code or secrets manager |
| Portable Mode | Keep editor data near a supported app package | A cloud sync or project backup |

You can use profiles with Sync and still use Portable Mode in a suitable setup. Choose only the features that solve a real problem; beginners usually need one default profile before they need portability.

## 8. Common mistakes

- **Expecting Sync to copy project files:** it syncs selected editor configuration, not your source repository.
- **Confusing profiles with workspaces:** a workspace is project context; a profile is editor customization.
- **Assuming every extension and setting syncs:** review category and machine-specific behavior.
- **Accepting a conflict without reading it:** compare local and remote changes first.
- **Sharing a profile with credentials:** inspect exported settings and snippets for sensitive data.
- **Creating Portable Mode beside a normal installer:** follow the platform-specific portable guide and use a supported package.
- **Treating Sync as the only backup:** back up projects and important data independently.

## Exercises

### Exercise 1: isolate an editor problem

An extension causes a warning in every workspace. What profile type can help you test whether the issue is caused by your normal customizations?

### Exercise 2: separate two concepts

Does Settings Sync copy the files in your project folder to another computer?

### Exercise 3: choose a feature

You want different extensions and layout for Python work and web design. Which feature is the best fit?

### Exercise 4: portable mode

You downloaded a standard Windows installer. Should you assume that placing a `data` folder beside it enables Portable Mode?

## Exercise answers

### Answer 1

Create an Empty Profile and test a harmless workspace. It starts without the normal profile's extensions and settings, helping isolate the cause.

### Answer 2

No. Settings Sync synchronizes selected editor configuration. Use Git or another file synchronization/backup solution for project files.

### Answer 3

Use separate Profiles so each workflow can have its own extensions and editor customization. You may associate a profile with a workspace.

### Answer 4

No. Portable Mode is supported for specific package types and has platform-specific setup. Follow the official Portable Mode instructions rather than modifying an ordinary installer.

## Challenge: prepare two workflows safely

Create a `Writing` profile with a readable font size and Markdown-focused extensions, and a separate `Web` profile with the extensions needed for a practice website. Associate each profile with a different folder. If you enable Settings Sync, choose only the categories you understand. Export one profile and inspect its contents before sharing it. Write down which features affect editor configuration and which preserve the project files.

### One possible solution

Open the Profiles editor and create `Writing` and `Web` profiles from copies or templates, then remove extensions you do not need. Open the corresponding folders and associate each with its profile. If synchronizing, open **Settings Sync: Configure** and select supported categories that are useful to you; avoid including machine-specific settings and never store credentials in synced data. Export the `Writing` profile and inspect the exported configuration before sharing. Use Git or a separate backup for the project folders: profiles and Sync do not back those files up.

## Key takeaways

- Profiles separate editor setup; workspace folders contain the project context.
- Settings Sync shares selected configuration and can have conflicts or category limits.
- Portable Mode is intended for supported package layouts and is not needed for ordinary installs.
- Protect credentials and keep independent backups of source code.

## References

- [Profiles in VS Code](https://code.visualstudio.com/docs/configure/profiles)
- [Settings Sync](https://code.visualstudio.com/docs/configure/settings-sync)
- [Portable Mode](https://code.visualstudio.com/docs/setup/portable)
- [VS Code CLI and profile option](https://code.visualstudio.com/docs/configure/command-line)
