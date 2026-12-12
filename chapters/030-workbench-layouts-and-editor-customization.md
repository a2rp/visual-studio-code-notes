# Chapter 030: Workbench Layouts and Editor Customization

## Learning goals

The workbench is the VS Code window around your files: editor groups, sidebars, Activity Bar, panel, status bar, and views. Customizing the layout can make common tasks easier, but too many changes can hide useful context. This chapter explains the main areas, how to move and resize them, organize editor groups, adjust settings, use profiles, and restore a comfortable workspace.

## 1. The main workbench areas

The editor is where files are displayed. The Primary Side Bar usually contains Explorer, Search, Source Control, Run and Debug, and Extensions views. A Secondary Side Bar can hold another view opposite the primary one. The Activity Bar switches among views and shows badges. The Panel hosts Terminal, Problems, Output, Debug Console, and other views. The Status Bar displays context such as branch, language mode, encoding, and remote connection.

The layout remembers much of its previous state when you reopen VS Code. You can change the layout without changing project files. If you cannot find a view, open **View: Open View** from the Command Palette or use the **View** menu.

## 2. Show, hide, and move views

Use **View > Appearance** to toggle common interface areas, or right-click the Activity Bar to manage its location and visibility. Right-click a view title or drag it to a different supported location. The Primary Side Bar can move to the right; the Panel can move to the left, right, or bottom for a vertical or horizontal workspace.

Use the Command Palette if you do not know the exact menu route. Search for commands such as **View: Toggle Primary Side Bar Visibility**, **View: Toggle Panel**, or **View: Move Panel Right**. Menu labels can evolve, so the Command Palette is often the fastest way to discover the command that exists in your installation.

Hide a view temporarily when you need more editor space. If the Activity Bar itself is hidden, keyboard shortcuts and **View: Open View** can still open a tool. Avoid removing views you rely on unless you know how to restore them.

## 3. Editor groups and split layouts

Open files side by side by dragging a tab to an editor edge or using **Split Editor** actions. Separate groups are useful for comparing two files, keeping a test beside source code, or viewing a Markdown file with its preview. Switch focus between groups with the mouse or editor navigation commands.

You can choose horizontal or vertical editor layout from the editor toolbar or **View: Toggle Editor Group Layout**. Resize groups by dragging their divider. If a group is no longer needed, close it using the group actions; closing a group does not delete its files.

Locked editor groups keep a group visible while new files open elsewhere. This can be useful for a terminal or reference file that should remain on screen. Use the group toolbar or **View: Lock Editor Group** and unlock it when the layout becomes confusing.

## 4. Tabs and editor behavior

Editor tabs show open files. A preview tab may be reused when you click another file; double-click a tab or edit the file to keep it open, depending on current settings. Use tabs for active work and Quick Open for files you do not need to keep visible. Too many tabs can make navigation slower.

Settings control tab sizing, wrapping, preview behavior, pinned tabs, and editor limits. Search Settings for the outcome you want rather than editing JSON from memory. Workspace settings affect a project and may be committed; user settings affect your personal editor across projects. Do not commit personal preferences unless they benefit the team.

## 5. Settings, keybindings, and customization

Open Settings with `Ctrl+,` on Windows/Linux or `Cmd+,` on macOS in common keymaps. Use the search field to find a setting and read its description. The Settings editor displays the effective value and usually lets you switch scope. To inspect JSON, use **Preferences: Open User Settings (JSON)** or the workspace-specific command.

Example user settings:

```jsonc
{
  "editor.wordWrap": "on",
  "editor.minimap.enabled": false,
  "workbench.colorTheme": "Default Dark Modern"
}
```

These are examples, not universal recommendations. A setting may depend on an installed extension or a particular VS Code version. JSON with comments is supported in settings files, but commas and quotes still need to be valid.

Customize shortcuts through **Preferences: Open Keyboard Shortcuts**. Search for a command, select the pencil icon, and press the key combination. If it conflicts with another command, review the conflict. Use **Keyboard Shortcuts: Troubleshooting** when a shortcut seems not to trigger.

## 6. Profiles for different kinds of work

Profiles store sets of VS Code customizations such as settings, extensions, and UI state. A profile can keep a minimal writing setup separate from a web-development setup. Open **Profiles** from the Manage menu or File menu to create, rename, export, or switch profiles.

Profiles do not replace project configuration. They are usually personal and may be synchronized depending on settings. When exporting a profile, review its contents so it does not include private paths or unintended settings. A team may share a profile for onboarding, but project tasks, formatting, and language setup should be documented in the repository where appropriate.

## 7. Make a layout for a task

Choose a layout based on the work:

- **Writing:** Explorer on the left, one wide editor, preview beside it only when needed.
- **Debugging:** source in the editor, Run and Debug view open, Debug Console or terminal below.
- **Reviewing:** source and diff in separate editor groups, Source Control visible.
- **Frontend work:** files in Explorer, browser open separately, terminal visible for the dev server.

These are starting points, not rules. On a small screen, hide sidebars or use full-screen mode. On a wide monitor, a second editor group or Secondary Side Bar can preserve context. Save a profile if you often return to the same arrangement.

## 8. Restore and troubleshoot the layout

If a view disappears, use **View: Open View** and select it. If the layout becomes difficult to use, use reset or restore-layout commands available in the current version, or move key views back through their context menus. Settings Sync can affect the experience across devices; understand whether layout settings or profiles are synced before changing them on multiple machines.

If a panel seems absent, check that it is not minimized or moved to another edge. If a shortcut no longer works, open Keyboard Shortcuts and check for conflicts. If the editor is unexpectedly split, use the group close action or toggle layout. Avoid deleting settings files as a first troubleshooting step; inspect and change the specific setting instead.

## Exercises

1. Open Explorer and Terminal, then move the Panel to the right and back to the bottom.
2. Split the editor and open two files side by side. Switch between horizontal and vertical layouts.
3. Turn on word wrap and disable the minimap using the Settings editor.
4. Create a profile named `Writing` and switch back to your original profile.
5. Hide a view and restore it with **View: Open View**.

## Exercise answers

1. Use **View: Move Panel Right**, then **View: Move Panel to Bottom** or the Panel position control. Exact menu wording may vary; search in the Command Palette.
2. Use an editor tab's split action or drag it to a group edge, then choose **View: Toggle Editor Group Layout**. Both files remain open; only their display arrangement changes.
3. Search Settings for `Editor: Word Wrap` and `Editor: Minimap Enabled`. Set word wrap to `on` and uncheck the minimap option, then inspect the editor.
4. Use the Profiles menu to create `Writing`, then select your previous profile. Profiles customize VS Code; they do not move project files.
5. Open the Command Palette, run **View: Open View**, and select the hidden view. It should appear in an available sidebar or panel.

## Challenge: a focused debugging layout

Arrange VS Code so you can inspect source code, variables, and terminal output without constantly switching views. Create a profile called `Debugging`, open the Run and Debug view, place the terminal or Debug Console where it is visible, and split the editor with a test file. Confirm you can restore your everyday profile afterward.

### Challenge solution checklist

- A dedicated profile contains the debugging-specific layout/settings.
- Source and test files are visible in separate editor groups.
- Run and Debug, Variables/Call Stack, and an output view are easy to reach.
- The layout does not obscure editor content on your screen size.
- Switching back restores your normal profile and layout.

## Key takeaways

- The workbench is made of movable editor, sidebar, panel, and activity areas.
- Editor groups help compare related files without changing file contents.
- Settings and keybindings can be searched and scoped; workspace settings may be shared.
- Profiles separate personal setups for different tasks.
- Restore missing views through View commands before deleting configuration.

## References

- [VS Code user interface](https://code.visualstudio.com/docs/editing/getting-started/userinterface)
- [Custom Layout](https://code.visualstudio.com/docs/configure/custom-layout)
- [User and workspace settings](https://code.visualstudio.com/docs/configure/settings)
- [Profiles in VS Code](https://code.visualstudio.com/docs/configure/profiles)
- [Keyboard shortcuts](https://code.visualstudio.com/docs/configure/keybindings)
