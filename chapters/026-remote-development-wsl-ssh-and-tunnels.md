# Chapter 026: Remote Development with WSL, SSH, and Tunnels

## Learning goals

Remote Development lets you use VS Code's editor while code, tools, and extensions run in another environment. This chapter compares Windows Subsystem for Linux (WSL), Remote - SSH, and Remote - Tunnels; explains where files and commands live; gives a safe connection workflow; and troubleshoots common problems. Remote workflows can improve consistency and access to specialized machines, but they also add authentication, network, filesystem, and trust considerations.

## 1. What “remote” means in VS Code

In a remote window, the desktop interface runs on your local computer while a VS Code Server component and many workspace operations run in the remote environment. The integrated terminal, language tools, debuggers, and remote-compatible extensions may execute remotely. This means a terminal command can read remote files and use remote-installed software even though the editor window is on your laptop.

Look at the Remote indicator in the lower-left corner. It shows whether the window is local, connected to WSL, an SSH host, a tunnel, or another environment. Before installing packages, changing files, or running commands, confirm which context is active.

The Remote Development extension pack groups extensions for WSL, SSH, Dev Containers, and Tunnels. Install the specific extension for the workflow you need; the pack is a convenient bundle, not a requirement to use every remote type.

## 2. WSL: Linux tools from Windows

WSL provides a Linux environment on Windows. The VS Code WSL extension opens folders inside a Linux distribution so the terminal, tools, and many extensions run in Linux. This is useful when your application deploys to Linux or depends on Linux-specific tools.

From a WSL terminal, navigate to the project directory and run:

```bash
cd ~/projects/sample-app
code .
```

Alternatively, in VS Code run **WSL: Connect to WSL** and open a folder. The status bar should indicate the WSL distribution. Keep project files in the environment that matches your workflow. WSL can access Windows drives under paths such as `/mnt/c`, but crossing filesystems may affect performance or file permissions for some workflows. Follow the official WSL guidance for project placement.

Use Linux commands and paths in a WSL terminal (`/home/name/project`), not Windows paths such as `C:\Users\...`. If a command is unavailable, install it in the WSL distribution using trusted package instructions. Installing it in Windows does not automatically install it inside Linux.

## 3. Remote - SSH: work on a server or VM

Remote - SSH opens a folder on a machine reachable over SSH. First verify SSH connectivity from a local terminal using your host's documented address:

```bash
ssh developer@example-host
```

Use your real configured host alias or username and hostname. Do not put passwords or private keys in the command or repository. Prefer key-based authentication where appropriate, protect private keys with filesystem permissions, and confirm the host identity when prompted.

In VS Code, run **Remote-SSH: Connect to Host...** from the Command Palette. After connection, open a folder on that host. VS Code installs or updates its server component there and provides logs in the Remote - SSH output channel. Install the extensions needed for that remote workspace into the remote context when prompted.

The integrated terminal is now on the remote machine. Commands affect its files and processes. Check the host in the status bar before running builds, deleting files, or deploying. Disconnect through the Remote indicator or **Close Remote Connection** when finished.

## 4. Remote - Tunnels: connect without configuring SSH

Remote - Tunnels can connect a VS Code client to a machine through a secure tunnel without requiring you to configure SSH. The host machine must be available and have tunnel access enabled. The tunnel service and account authentication are part of the connection; follow official setup guidance and organization policy.

Use tunnels only for machines and folders you own or are authorized to access. Treat tunnel access as remote access: anyone who can use the authorized connection may be able to work with the remote environment. Sign out or disable access when it is no longer needed, and do not expose private tunnel identifiers or credentials in public notes.

## 5. Extensions and settings in remote contexts

Some extensions run locally because they control the UI; others need to run remotely to access project files, language servers, or compilers. VS Code may show separate local and remote extension lists and offer an **Install in SSH/WSL** action. Follow the extension's compatibility notes.

User settings and workspace settings have different scopes. A setting that applies in a local window may not configure the remote toolchain. Likewise, extensions installed locally may not be present in the remote environment. If IntelliSense or debugging behaves differently, verify the remote extension installation, runtime version, and active environment.

## 6. Files, terminals, and ports

Paths belong to the environment where the process runs. A Windows path and a Linux path refer to different filesystem locations. Copying a path from a remote terminal into a local application may not work. Use the Explorer and terminal from the same VS Code window and check the remote badge.

Web servers often listen on a remote port. VS Code may detect the port and offer to forward it to your local machine. Port forwarding creates a route to the service; it does not automatically make an application safe to expose. Check whether the server binds to localhost or all network interfaces, whether authentication is enabled, and whether the data is sensitive. Stop forwarding when finished.

## 7. Security and trust

A remote connection can grant powerful access. Before connecting, confirm the host, account, folder, and repository. Do not approve unknown host keys without verification. Keep private keys and tunnel credentials secret. Avoid running commands copied from untrusted instructions, and review tasks or scripts before execution.

Workspace Trust applies to code and configuration that may execute. A remote folder is still a workspace that can contain tasks, extensions, or scripts. Only mark a workspace trusted when you understand its source and intent. Follow your organization's policies for customer data, source code, and remote access.

## 8. Troubleshooting

### The `code` command does not open WSL

Check that VS Code and the WSL extension are installed, then restart the WSL terminal. Run `code --version` and inspect the official setup steps. Use **WSL: Connect to WSL** from the Command Palette as an alternative.

### SSH connection hangs or fails

First test SSH from a terminal. Confirm hostname, network/VPN access, SSH configuration, key permissions, and host availability. Read the Remote - SSH output channel for server installation and connection errors. Ask the system owner before changing server configuration.

### VS Code opens the wrong folder or host

Check the Remote status indicator and open the intended folder using the remote window's File menu. Verify the host alias and path before changing files.

### A tool works locally but not remotely

Install or configure the tool in the remote environment. Compare runtime versions and PATH in the remote terminal. Local installation does not guarantee remote availability.

### A forwarded website cannot be reached

Confirm the service is running on the remote port and that VS Code forwarded the correct port. Read the Ports view and check the service's bind address. Do not open a port publicly to work around a local forwarding issue.

## Exercises

1. In a WSL environment, open a project from its Linux home directory and verify the remote indicator.
2. Compare `pwd` in a local terminal and a WSL terminal. Explain what the paths represent.
3. Review the SSH host and key setup instructions for a test machine; do not connect to a host you are not authorized to access.
4. Start a local-only development server remotely and forward its port. Confirm it is accessible from your browser, then stop the server and remove the forwarding.
5. List one extension or tool that must run remotely for a project and explain why.

## Exercise answers

1. Use **WSL: Connect to WSL** or `code .` from the WSL project directory. The lower-left status indicator should name the WSL context.
2. Local `pwd` shows the shell's local filesystem location; WSL `pwd` shows a Linux path such as `/home/user/project` or a mounted Windows path under `/mnt/`. They may refer to different filesystem roots.
3. Follow the machine owner's approved SSH setup. Confirm the host fingerprint out of band and protect the private key. The safe answer is to avoid connecting if ownership or authorization is unclear.
4. Run a dev server on the remote machine, use the Ports view to forward its listening port, open the forwarded address, then terminate the server and close forwarding. Avoid exposing it beyond the intended local access.
5. A language server, compiler, or debugger may need to access remote files and the remote runtime. Extension-specific requirements vary, so check the extension's documentation.

## Challenge: build a remote workflow checklist

Write a one-page checklist for connecting to a remote development machine. Include host verification, sign-in/key handling, folder confirmation, runtime checks, extension installation, test execution, port forwarding, and disconnect/cleanup. Use fictitious host names and no real secrets.

### Challenge solution checklist

- Verify the machine is approved and its identity is known.
- Authenticate through the approved method; private keys and credentials stay private.
- Confirm the VS Code remote indicator, host name, and intended project folder.
- Check remote runtime versions and install only required, trusted extensions/tools.
- Run the documented tests and inspect their output in the remote environment.
- Forward only required ports and limit access to the intended audience.
- Stop processes, close forwarded ports, and disconnect when work is complete.

## Key takeaways

- Remote windows run terminals, tools, and many extensions in the remote environment.
- WSL, SSH, and Tunnels solve different connection needs; verify host and context.
- Paths, runtimes, and extension installations are context-specific.
- Port forwarding and remote access are security-sensitive; limit and clean them up.

## References

- [Remote Development overview](https://code.visualstudio.com/docs/remote/remote-overview)
- [Developing in WSL](https://code.visualstudio.com/docs/remote/wsl)
- [Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh)
- [Developing with Remote Tunnels](https://code.visualstudio.com/docs/remote/tunnels)
- [Remote Development with Linux prerequisites](https://code.visualstudio.com/docs/remote/linux)
