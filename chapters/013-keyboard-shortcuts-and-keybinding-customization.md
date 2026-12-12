# Chapter 013: Keyboard Shortcuts and Keybinding Customization

Keyboard shortcuts can make frequent actions faster, but they are useful only when you can remember and invoke them reliably. VS Code has defaults, platform-specific mappings, extension-provided commands, and a graphical Keyboard Shortcuts editor. Start with a few commands you use often, then customize only when a real conflict or habit justifies it.

## Learning goals

You will learn to look up shortcuts, distinguish a key from a command, search and filter the Keyboard Shortcuts editor, assign a shortcut, understand chord keybindings and context conditions, recognize conflicts, and back out of an unhelpful customization.

## 1. Shortcuts vary by operating system and keymap

VS Code ships with default keybindings, but Windows, Linux, and macOS use different modifier keys. An extension can contribute keybindings, and a keymap extension can replace many defaults. Keyboard layouts and operating-system shortcuts can also intercept combinations. Therefore, treat an online shortcut list as a starting point and confirm the current binding in your own installation.

The official [Default Keyboard Shortcuts reference](https://code.visualstudio.com/docs/reference/default-keybindings) lists common bindings by operating system. The Keyboard Shortcuts editor is the most direct source for your current setup.

### Example: find the binding for Format Document

Open the Command Palette and search **Preferences: Open Keyboard Shortcuts**. In the search field, type `Format Document`. The editor shows the command and current keybinding. You can inspect the source and whether another binding conflicts. Use the command from the Palette if you do not want to memorize its shortcut.

## 2. Command versus keybinding

A **command** is an action such as opening a file or formatting a document. A **keybinding** maps a keyboard sequence to a command, sometimes only when a context condition is true. A command can be available without any shortcut. This distinction helps when the expected key does nothing: search for the command and run it directly, then investigate the binding separately.

### Example: the Command Palette as a fallback

If `Ctrl+Shift+P` opens the palette but a tutorial's shortcut for the Terminal does not work, search `Terminal: Toggle Terminal` or `Terminal: Create New Terminal`. If the command works, the issue is likely the shortcut, platform, or focus context—not terminal installation.

## 3. Search and inspect current shortcuts

Open the Keyboard Shortcuts editor using the gear menu or Command Palette. Search by command name, key sequence, or extension. Toggle recording keys if available to find what a key currently invokes. You can filter by source, extension, or conflict indicators depending on the editor version.

### Example: identify a shortcut conflict

Search for a key such as `Ctrl+K`. The editor may show multiple commands because it is a chord prefix. A chord is a sequence: press one key combination, release it, then press the next. A displayed sequence such as `Ctrl+K Ctrl+S` is not usually pressed as four keys simultaneously. Read the sequence from left to right.

If a shortcut behaves differently depending on where focus is, inspect its `when` context. A binding may apply only when the text editor is focused, when a terminal has focus, or when a particular view is visible.

## 4. Add a keybinding through the editor

Choose the command you want in Keyboard Shortcuts and select the pencil/edit control. Press the desired key sequence. VS Code may warn if the key is already used in the same context. Read the conflicting command before confirming. Prefer a shortcut that is easy to remember and unlikely to collide with the OS or an extension.

### Example: bind Quick Open to a personal chord

Suppose you want a second shortcut for Quick Open. In Keyboard Shortcuts, search for `workbench.action.quickOpen`, choose the edit control, and enter a key sequence not already used in your context, such as `Ctrl+Alt+P`. Check the conflict list before saving. Then focus an editor and test the shortcut. If it opens the wrong action, return to Keyboard Shortcuts and remove your custom binding.

You do not have to edit JSON to assign a shortcut. The graphical editor is less error-prone for learning and shows conflicts. Use JSON when you need precise context conditions or want to review the complete file.

## 5. Edit `keybindings.json`

The Keyboard Shortcuts editor has an action to open `keybindings.json`. A keybinding entry commonly has a `key`, a `command`, and optionally a `when` condition. VS Code keybinding JSON supports comments in its editor mode, but keep the structure valid and understand that the command ID must exist.

```jsonc
[
  {
    "key": "ctrl+alt+p",
    "command": "workbench.action.quickOpen"
  }
]
```

This adds another way to invoke Quick Open. If you copy a binding, verify the command ID and key syntax for your operating system. Do not copy a large keybinding file from someone else without understanding it; it may disable familiar defaults or depend on extensions you do not have.

### Context conditions with `when`

A `when` expression limits the binding to a context. For example, a command may be meaningful only while the editor has focus. A condition can refer to built-in context keys or extension-provided keys. The [Key Bindings documentation](https://code.visualstudio.com/docs/configure/keybindings) explains context expressions and command resolution. For a beginner, prefer the graphical editor unless a context-specific mapping is necessary.

## 6. Troubleshoot a shortcut that does nothing

1. Confirm the editor or intended view has focus.
2. Search for the command and run it from the Command Palette.
3. Search Keyboard Shortcuts for the command and check whether it has a keybinding.
4. Check for conflicts or a `when` condition that is false in the current context.
5. Confirm platform and keymap differences.
6. Check whether another app or the OS consumes the shortcut.
7. Temporarily disable a keymap extension only if you understand the effect and can restore it.

### Example: terminal shortcut works in the editor but not the terminal

A shortcut may be assigned to editor actions only when `editorTextFocus` is true. When the terminal has focus, another binding or shell behavior may apply. Search for the key in Keyboard Shortcuts and inspect the context. Use the Command Palette to toggle or create a terminal if you need a reliable fallback.

## 7. Reset or remove a customization

The Keyboard Shortcuts editor offers actions to reset a binding to its default or remove a user-defined binding. Use those controls rather than deleting unknown lines from JSON. If you edit JSON manually, remove only the entry you added, save, and check for syntax diagnostics. A reset of one command is safer than resetting all keybindings.

## 8. Build a small personal shortcut set

Choose three to five high-frequency actions, such as Quick Open, Save, Find, Command Palette, and Toggle Terminal. Use defaults where they work. Write the command names down while learning. Add a custom shortcut only for a repeated action that currently takes several steps. Review and export your profile if you want the customizations on another device.

## Common mistakes

- **Pressing a chord simultaneously:** chord keys are pressed in sequence.
- **Using the macOS shortcut on Windows:** check the current platform reference.
- **Assigning a key without checking conflicts:** another command may win in the same context.
- **Assuming a command lacks a shortcut because the shortcut failed:** run it from the Command Palette first.
- **Copying a keybinding from a different extension setup:** command IDs and context keys may not exist.
- **Editing JSON without preserving the array structure:** syntax errors can invalidate the custom file.
- **Changing many bindings at once:** isolate and test one change so you can find problems easily.

## Exercises

### Exercise 1: find a command's key

How can you discover the keybinding for Go to Line on your current operating system?

### Exercise 2: understand a chord

What does `Ctrl+K Ctrl+S` mean: one simultaneous press or a two-step sequence?

### Exercise 3: debug a missing action

The shortcut for a command does nothing. What should you try before editing `keybindings.json`?

### Exercise 4: choose a scope condition

Why might a shortcut work when the editor is focused but not when the Terminal has focus?

## Exercise answers

### Answer 1

Open Keyboard Shortcuts from the Command Palette, search `Go to Line`, and read the binding shown for the current setup. You can also consult the official platform reference.

### Answer 2

It is a two-step chord. Press `Ctrl+K`, release it, then press `Ctrl+S`.

### Answer 3

Run the command by searching for its name in the Command Palette. If it works there, inspect the keybinding, focus context, and conflicts.

### Answer 4

The keybinding may include a `when` condition such as editor focus. The context changes when the terminal receives focus, so a different binding may apply.

## Challenge: add and remove one safe shortcut

Find the command ID for Quick Open in Keyboard Shortcuts, add a second shortcut that does not conflict with an existing command, and test it in a practice folder. Then remove your added binding and verify the normal default still works. Record the command name, the custom key sequence, and how you checked for conflicts.

### One possible solution

Search Keyboard Shortcuts for `workbench.action.quickOpen`. Use the edit control, enter a key sequence such as `Ctrl+Alt+P` only if the editor reports no problematic conflict, and save. In a practice folder, press the new sequence and search for a file by name. Return to Keyboard Shortcuts, locate the user binding, and choose Reset Keybinding or remove the user entry. Test the standard Quick Open shortcut again. If a conflict appears, choose a different sequence rather than forcing the collision.

## Key takeaways

- Commands and shortcuts are separate; run a command from the Palette when a shortcut is unknown.
- The Keyboard Shortcuts editor shows current platform bindings and conflicts.
- Chords are sequences, and `when` conditions determine where a binding applies.
- Customize only a small number of bindings and keep a simple way to undo each change.

## References

- [Keyboard Shortcuts in VS Code](https://code.visualstudio.com/docs/configure/keybindings)
- [Default Keyboard Shortcuts](https://code.visualstudio.com/docs/reference/default-keybindings)
- [User Interface and Command Palette](https://code.visualstudio.com/docs/editing/getting-started/userinterface)
- [Profiles](https://code.visualstudio.com/docs/configure/profiles)
