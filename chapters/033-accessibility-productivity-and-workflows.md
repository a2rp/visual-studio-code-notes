# Chapter 033: Accessibility, Productivity, and Workflows

## Learning goals

VS Code can be adjusted for different input methods, vision needs, and working styles. Accessibility features are not separate from productivity: keyboard navigation, readable colors, screen-reader support, and predictable focus help many developers. This chapter covers zoom and themes, keyboard and Tab navigation, accessibility help, editor focus, a few repeatable workflow patterns, and ways to personalize the workbench without making it harder to use.

## 1. Adjust the interface for readability

Use **View > Appearance > Zoom In/Out** to increase or decrease the whole window's scale. The zoom level persists for that VS Code window. If only code text needs adjustment, change `Editor: Font Size` in Settings. The integrated terminal has a separate font-size setting. These options affect different areas, so change one at a time and observe the result.

Choose a theme with sufficient contrast. VS Code includes high-contrast themes, and the theme picker lets you preview others. Do not rely only on color to communicate state: diagnostics also have icons and text, and a diff uses additions/removals plus color. If color distinctions are difficult to see, test themes or extensions designed for color-vision accessibility.

Example user settings:

```jsonc
{
  "editor.fontSize": 16,
  "editor.wordWrap": "on",
  "accessibility.dimUnfocused.enabled": true
}
```

Settings vary in availability and effect. Search for them in the Settings editor and read the description before adding values to JSON.

## 2. Keyboard navigation

The Command Palette is a keyboard-driven way to discover commands. Press `Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on macOS, type a task such as “open settings” or “focus terminal,” then choose the command. Many command results display their keyboard shortcut.

Use `Tab` and `Shift+Tab` to move through UI controls, and arrow keys within toolbars and lists. `F6` and `Shift+F6` move focus between major workbench areas in common keymaps. Use the Keyboard Shortcuts editor to inspect or change bindings; shortcut behavior can vary by operating system, keyboard layout, and extension.

When `Tab` is captured by the code editor, it may insert indentation rather than move focus. Toggle **Tab Key Moves Focus** from the Command Palette or use the configured shortcut (commonly `Ctrl+M` on Windows/Linux). The status bar indicates the mode. Toggle it back when you want Tab to indent code again.

## 3. Screen readers and accessibility help

VS Code can detect screen-reader use and enable Screen Reader Optimized mode. You can also configure `Editor: Accessibility Support` to `auto`, `on`, or `off`. In optimized mode, some visual features such as the minimap may be disabled or behave differently. Use **Open Accessibility Help** for context-specific keyboard guidance in the editor, terminal, notebooks, and other supported areas.

Screen-reader support also depends on the operating system and assistive technology. Use the VS Code accessibility documentation to confirm current platform details. For a hover that disappears before a magnifier can inspect it, accessibility controls can lock some hovers in place. Check the current help for exact keys and supported contexts.

## 4. Reduce distraction and manage focus

Focus the editor when you need uninterrupted typing. Zen Mode hides some surrounding interface. Full-screen mode removes window chrome. Minimap, breadcrumbs, sticky scroll, and inline suggestions are optional aids; disable a feature if it creates noise. Do not remove useful context by default—experiment and keep the layout that improves your work.

When working with multiple editor groups, `accessibility.dimUnfocused.enabled` can make the active editor more obvious. A focused layout might show the source file, its test, and the terminal. Use Profiles if you need separate setups, such as writing and debugging.

## 5. Make a reliable daily workflow

A repeatable sequence reduces missed steps:

1. Open the correct folder and confirm the branch or remote context.
2. Read the issue or task and identify expected behavior.
3. Find the relevant files using Quick Open and workspace search.
4. Make a small edit and inspect the diff.
5. Run focused tests, then the broader checks.
6. Review diagnostics and save a clear commit or handoff note.

You can make this flow easier with keyboard shortcuts, tasks, test discovery, and editor layouts. Keep a personal note of a few shortcuts you use often; do not try to memorize every command at once. Search the Command Palette when you forget a name.

## 6. Search, navigation, and context

Quick Open helps jump to a file by name. Go to Symbol helps find functions or classes in supported languages. Workspace Search finds text across files. These features reduce the need to browse folders manually. Combine them with breadcrumbs or Outline for a long source file.

When using search, narrow scope with include/exclude patterns or workspace settings. Avoid replacing text globally until you inspect the matches. Search and replace can modify generated files, dependencies, or unrelated examples if the scope is too broad.

## 7. Use automation thoughtfully

Tasks and keybindings can automate repetitive, well-understood actions. A safe automation has a clear name, a known working directory, visible output, and documented prerequisites. Do not bind a destructive action to an easy-to-hit key. Do not automate a publish/deploy command unless safeguards and target checks are in place.

Extensions can add productivity features, but too many extensions may slow startup or create overlapping commands. Disable extensions one at a time when troubleshooting. Use Profiles to keep specialized tools separate rather than loading every extension in every workspace.

## 8. Breaks, notes, and sustainable work

Use small commits or checkpoints so you can pause safely. Keep a short task note with the current branch, files changed, command run, and next step. This reduces the cost of switching tasks or returning after a break. Save files before changing branches or closing remote sessions.

Accessibility is personal and contextual. Ask what helps the person using the editor rather than assuming. Provide clear labels, keyboard alternatives, and enough contrast in any project documentation or extension interface you create.

## Troubleshooting

### Tab inserts spaces instead of moving focus

This is the normal editor behavior when Tab focus mode is off. Toggle **Tab Key Moves Focus**. When enabled, use Tab to navigate; toggle it back for indentation.

### Screen-reader announcements seem unhelpful

Check Accessibility Support mode, current editor context, and accessibility help. Some features depend on the screen reader and platform. Use the official accessibility guide and report reproducible gaps through the appropriate VS Code issue channel.

### A shortcut triggers the wrong command

Open Keyboard Shortcuts, search the command, and inspect conflicts and key context. A shortcut may be intercepted by the OS, keyboard layout, or an extension. Use the troubleshooting command to see which binding fires.

### Settings make the editor difficult to use

Search Settings for the changed option and reset just that setting. Avoid deleting the entire settings file unless you have a backup and understand the impact.

## Exercises

1. Increase window zoom, then change only the editor font size. Notice which interface areas each setting affects.
2. Navigate from the editor to the terminal using keyboard commands, then return to the editor.
3. Toggle Tab Key Moves Focus on, move through several controls, and toggle it off again.
4. Choose a high-contrast theme and check that diagnostics and selections remain understandable.
5. Create a repeatable six-step workflow for a task you perform often.

## Exercise answers

1. Window zoom scales most of the workbench; editor font size changes source text only. The terminal uses its own font-size setting.
2. Use **Terminal: Focus Terminal** and **Focus Active Editor Group** from the Command Palette, or the configured shortcuts. The exact key binding can be inspected in Keyboard Shortcuts.
3. Run **Toggle Tab Key Moves Focus**, then Tab/Shift+Tab through controls. Run it again before returning to normal code indentation.
4. Use the theme picker and inspect selection, error, warning, and diff colors. A useful theme remains readable without relying on color alone.
5. A good sequence names the project, task, files, edit, tests, diff review, and handoff. Tailor it to your actual tools rather than copying a generic list.

## Challenge: create an accessible focused profile

Create a profile called `Focused Coding`. Set a readable editor font size and word wrap, choose a theme you can distinguish comfortably, and configure one shortcut you use frequently. Practice reaching Explorer, editor, terminal, and Source Control without a mouse. Switch to your original profile afterward and confirm the settings remain separate.

### Challenge solution checklist

- The profile is created and named clearly.
- Readability settings are applied in the correct scope.
- A selected theme has been checked for diagnostic and selection contrast.
- Keyboard navigation reaches the major workbench areas.
- The original profile remains available and unchanged.
- Settings can be reset individually if they do not suit your workflow.

## Key takeaways

- Zoom, editor font, terminal font, themes, and focus settings affect different parts of the UI.
- The Command Palette and Keyboard Shortcuts editor support keyboard-first workflows.
- Screen-reader and accessibility support vary by context; use Accessibility Help.
- Profiles and focused layouts can reduce distractions without changing project content.
- Reliable workflows include context checks, small changes, tests, and diff review.

## References

- [Accessibility in VS Code](https://code.visualstudio.com/docs/configure/accessibility/accessibility)
- [Keyboard shortcuts](https://code.visualstudio.com/docs/configure/keybindings)
- [VS Code user interface](https://code.visualstudio.com/docs/editing/getting-started/userinterface)
- [Custom Layout](https://code.visualstudio.com/docs/configure/custom-layout)
- [Personalize VS Code](https://code.visualstudio.com/docs/getstarted/personalize-vscode)
