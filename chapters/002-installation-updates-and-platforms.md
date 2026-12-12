# Chapter 002: Installation, Updates, and Platforms

This chapter helps you install Visual Studio Code safely, choose a suitable build for your computer, verify that it launches, and understand updates. Use the official [download page](https://code.visualstudio.com/Download) and the platform-specific setup guides linked below. Installer names, supported operating systems, and package choices can change, so use the choices shown for your current system rather than relying on an old screenshot.

## Learning goals

After this chapter, you will be able to select the right installer for a personal or managed computer, distinguish Stable from Insiders, perform a basic installation on Windows, macOS, or Linux, check the command-line launcher, understand where settings and extensions live at a high level, and troubleshoot common first-launch problems.

## 1. Before downloading

First identify your operating system and processor architecture. Most people use a 64-bit Intel or AMD computer, but Windows and Linux also provide ARM builds, and macOS installers may be Universal or architecture-specific. If you are unsure, check your operating system's About/System Information page. Pick the corresponding official installer. Do not choose a package just because its file extension looks familiar.

Check the published [system requirements](https://code.visualstudio.com/docs/supporting/requirements). A currently supported operating system is needed, and remote-development or container features can have extra requirements. On a work or school computer, follow your organization's installation policy. Managed devices may restrict applications, extensions, automatic updates, or command-line access. Ask the administrator or use the approved software portal when required.

Download from the official Visual Studio Code domain. Avoid repackaged downloads from third-party sites: an installer is executable software and should come from a source you trust. If your organization publishes checksums or a software catalog, use its process.

## 2. Stable and Insiders

The **Stable** build is the standard choice for learning and everyday work. **Insiders** gives earlier access to changes and can help people who want to preview features or test extensions against upcoming builds. Preview builds can change and may be less predictable. Install Stable first unless you specifically need to evaluate Insiders. The official download page describes both channels and shows supported builds.

You can usually keep Stable and Insiders side by side. Their app names and launch commands differ; Insiders commonly uses `code-insiders`. Do not assume their extensions, settings, and user data are shared exactly the way you expect. Treat them as separate installations unless you intentionally configure a shared workflow. Avoid doing important work only in a preview build without backups.

## 3. Windows installation

The VS Code Windows setup offers user-level and system-level options as well as an archive-based option. User setup is a common choice for one person using a computer account; it typically does not require administrator permission. System setup is intended for a machine-wide installation and generally needs administrative approval. For a managed deployment, use the official [Windows installation guide](https://code.visualstudio.com/docs/setup/windows).

1. Open the official download page and choose the Windows installer that matches your architecture and installation policy.
2. Run the downloaded installer and review the prompts. Optional setup choices can add `code` to `PATH` and add Open with Code actions to Explorer's context menu.
3. Finish setup and launch VS Code from Start.
4. Open a terminal or PowerShell and run `code --version` to check whether the launcher is available.
5. Create or choose a practice project folder, then run `code .` from that folder to open it.

If the installer offers context-menu or `PATH` choices, select only options you want. You can open VS Code from the Start menu even if `code` is not available in a terminal. If you install the CLI after a terminal was already open, close and reopen the terminal so it receives the updated environment.

### Example: open a practice folder from PowerShell

```powershell
New-Item -ItemType Directory -Path "$HOME\Projects\hello-vscode" -Force
Set-Location "$HOME\Projects\hello-vscode"
code .
```

`code .` means “open the current directory in VS Code.” If the shell reports that `code` is not recognized, try launching VS Code through Start first. Then check the Windows installation guide's `PATH` troubleshooting and reopen the shell. Do not randomly edit system environment variables if you are on a managed device.

## 4. macOS installation

The common macOS path is to download a `.dmg`, open it, and move Visual Studio Code to the Applications folder. Choose the Universal or architecture-specific build offered for your Mac. Then open the application from Applications or Spotlight. See the [macOS setup guide](https://code.visualstudio.com/docs/setup/mac) for alternate installation and command-line options.

To use `code` from a shell, VS Code provides a Command Palette command to install the `code` launcher into `PATH`. Open the Command Palette and search for **Shell Command: Install 'code' command in PATH**. Then start a new terminal and check:

```bash
code --version
cd ~/Projects/hello-vscode
code .
```

The command to add `code` to `PATH` is a macOS-specific setup step; do not assume the same procedure applies on Windows or Linux. If `code` still cannot be found, restart the terminal and inspect the shell's `PATH` before changing shell configuration.

## 5. Linux installation

Use the package format and package manager appropriate for your distribution. Official options include Debian packages, RPM packages, Snap, and archives; the exact choices depend on the distribution and current VS Code release. The [Linux installation guide](https://code.visualstudio.com/docs/setup/linux) explains package repositories, package-manager commands, and update behavior.

For a Debian-based example, the official guide shows installing a downloaded `.deb` with a package manager. The filename below is a placeholder—replace it with the file you actually downloaded:

```bash
sudo apt install ./<downloaded-file>.deb
```

Do not run that command on Fedora or another distribution that does not use APT. Use the package manager for your system and inspect commands before running them with `sudo`. If your organization provides a repository or software center, follow that route.

After installation, launch VS Code from your application menu or type `code --version` in a terminal. Open the current folder with `code .`. Linux package managers may deliver updates differently from the Windows/macOS built-in update flow, so check the official guide for your selected package type.

## 6. Verify the installation

Launch VS Code and confirm you can open a folder and create a plain text file. Then use the command line if available:

```text
code --version
code --help
```

The version command prints version and build details. The help command lists CLI options. Next, open a harmless test folder:

```text
code .
```

Create `hello.txt`, type `VS Code is ready.`, save it, close the editor, and reopen the folder. This verifies that the app launches and can work with a local folder. It does not verify a language compiler or runtime. Those will be installed and checked in chapters that need them.

## 7. Updates and release channels

VS Code receives regular updates. Updating brings fixes and features, but in a managed environment updates may be controlled centrally. Windows and macOS commonly show an in-app update prompt; Linux package updates depend on your distribution and installation source. The [FAQ](https://code.visualstudio.com/Docs/supporting/faq) explains update behavior and troubleshooting.

Before updating a work setup:

1. Save your files and close long-running tasks.
2. Check whether the update is Stable or a preview channel.
3. Review release notes when an important workflow or extension may be affected.
4. Restart VS Code if asked.
5. Reopen the project and confirm its extensions and tools still work.

Do not disable updates casually on an internet-connected development machine. Updates can include security fixes. Conversely, do not force an update on a managed computer if policy says to wait for IT validation. Extensions update separately and may have their own controls.

## 8. Settings, extensions, and portable use

VS Code stores user data such as settings and installed extensions outside an ordinary project folder in a platform-specific location. You usually do not need to edit those folders manually. Settings Sync can share selected configuration after you sign in; a later chapter explains its scope. A project folder may also contain workspace-specific settings, which should be reviewed before trusting or sharing the project.

Portable Mode is available for certain archive-based installations and keeps application data in a local `data` folder beside the application. It is useful for a self-contained setup, but it is a special installation mode, not a requirement for normal use. Read the official [Portable Mode guide](https://code.visualstudio.com/docs/editor/portable) before moving an existing installation or changing data locations.

## 9. Common installation problems

### `code` is not recognized

The application may be installed while its CLI launcher is not on `PATH`. Launch VS Code from the application menu. Then follow the operating-system-specific instructions to enable its command-line launcher and open a fresh terminal. On macOS, use the Command Palette launcher command. On Windows, check the installer option and installation directory. On Linux, check the package installation and shell path.

### The installer requires administrator privileges

You may be using a system-wide installer or a managed device. Use an approved user-level installer if allowed, or ask your administrator. Do not try to bypass organizational controls.

### The app opens and closes or shows a blank window

Restart once, then search the official VS Code troubleshooting documentation. Temporarily test a clean user-data directory only if you understand that it starts with separate settings/extensions. Do not delete your existing user-data folders before backing them up. GPU, graphics drivers, extensions, or corrupted profile data may contribute; isolate one cause at a time.

### An extension does not appear after installation

Confirm the extension is enabled for the current profile and is compatible with the installed VS Code version. Reload the window if prompted. In a remote workspace, an extension may need to be installed on the remote side as well as locally.

### The editor opens, but a program cannot run

That is often a missing or misconfigured language SDK, runtime, or project dependency—not an installation failure of VS Code. Read the project's setup instructions and test its command in the terminal.

## Exercises

### Exercise 1: choose a setup type

You use your personal Windows account and do not need a machine-wide installation. Which setup type is a reasonable default, and why?

### Exercise 2: choose a Linux command

You downloaded a `.deb` package for Ubuntu. Should you use `apt` or `dnf` to install it?

### Exercise 3: understand the launcher

VS Code opens from the Start menu, but PowerShell says `code` is not recognized. Has VS Code necessarily failed to install? Name two checks.

### Exercise 4: select a channel

You are learning VS Code and need a stable everyday environment. Which channel should you choose? When might Insiders be useful?

## Exercise answers

### Answer 1

User setup is a reasonable default for an individual Windows account because it installs for that user and generally avoids administrator permissions. An organization may have a different required policy.

### Answer 2

Use the Debian/Ubuntu package workflow with `apt`, following the official Linux guide. `dnf` is used by Fedora/RHEL-family distributions, not Ubuntu.

### Answer 3

No. The GUI app can be installed even when its command-line launcher is missing from `PATH`. Check the installer/CLI setup option and open a new PowerShell window after installation. Also verify the app's installation path and consult the Windows setup guide.

### Answer 4

Choose Stable for ordinary learning and work. Insiders can be useful for previewing upcoming changes or testing an extension against pre-release behavior, with the understanding that it changes more often.

## Challenge: make a verified practice install

Install the Stable build from the official source for your operating system. Create a `hello-vscode` folder, open it in VS Code, create and save `README.md`, and verify the app's version from the GUI or CLI. If `code .` works, record that. If it does not, diagnose the launcher without changing unrelated system settings. Write down your OS, installer type, version, and whether the CLI command works.

### One possible solution

On Windows, choose an approved user-level installer, open PowerShell after installation, then run:

```powershell
New-Item -ItemType Directory -Path "$HOME\Projects\hello-vscode" -Force
Set-Location "$HOME\Projects\hello-vscode"
code --version
code .
```

In VS Code, create `README.md` with a short sentence and save it. If `code` is unavailable, open VS Code from Start, inspect the Windows setup guide's CLI/PATH advice, and reopen PowerShell. On macOS, use the documented Command Palette command to add `code` to `PATH`. On Linux, install using the package format for the distribution and check its package-manager setup. The important result is a working editor and a verified launcher where available, not a particular operating system.

## Key takeaways

- Download VS Code from its official website and choose a build that matches your device and policy.
- Stable is the normal learning choice; Insiders is a preview channel.
- User/system installers and package managers behave differently across operating systems.
- The `code` command is a launcher; it is not the compiler for your project.
- Keep updates and extensions within your organization's policy and check official docs when installation details change.

## References

- [Download Visual Studio Code](https://code.visualstudio.com/Download)
- [Download and install VS Code](https://code.visualstudio.com/docs/getstarted/overview)
- [Windows setup](https://code.visualstudio.com/docs/setup/windows)
- [macOS setup](https://code.visualstudio.com/docs/setup/mac)
- [Linux setup](https://code.visualstudio.com/docs/setup/linux)
- [System requirements](https://code.visualstudio.com/docs/supporting/requirements)
- [VS Code command-line interface](https://code.visualstudio.com/docs/configure/command-line)
- [Portable Mode](https://code.visualstudio.com/docs/editor/portable)
- [VS Code FAQ](https://code.visualstudio.com/Docs/supporting/faq)
