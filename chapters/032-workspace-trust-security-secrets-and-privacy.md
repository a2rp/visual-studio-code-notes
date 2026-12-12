# Chapter 032: Workspace Trust, Security, Secrets, and Privacy

## Learning goals

Projects contain more than source code. They can include tasks, debugger configurations, extensions, shell scripts, notebook cells, and tool settings that execute programs. This chapter explains Workspace Trust and Restricted Mode, how to inspect unfamiliar repositories, how to keep secrets out of Git, how extensions and shared settings affect security, and how to reduce accidental data exposure.

## 1. Why workspace trust matters

VS Code's Workspace Trust feature helps you decide whether code and configuration in a folder may be executed by VS Code and extensions. A newly opened unfamiliar folder can start in **Restricted Mode**. The status bar or banner shows this state, and some features—such as tasks, terminal, debugging, workspace settings, extensions, or AI agents—may be disabled or limited.

Restricted Mode is a safety boundary, not a malware scanner. It reduces automatic execution while you inspect a folder, but it cannot protect against every malicious extension or every action you choose to take. Install extensions only from publishers you trust and inspect suspicious project configuration before allowing it to run.

When in doubt, keep the folder restricted. You can always trust it later after reviewing the source and maintainers. Do not trust a project solely because it is public or has many stars.

## 2. Inspect a repository before trusting it

Before trusting an unfamiliar project, look at its source, documentation, and automation files. Check:

- scripts in `package.json`, Makefiles, or project-specific build files;
- `.vscode/tasks.json`, `.vscode/launch.json`, and workspace settings;
- shell scripts, install scripts, Dockerfiles, and dev-container configuration;
- notebook cells and extensions recommended by the workspace;
- GitHub Actions or other CI workflows that may run on your machine or account;
- dependency sources and commands that download or execute software.

Read commands before running them. A familiar filename is not proof that a script is safe. Prefer official documentation and pinned, reviewed dependencies. If a project is important, inspect it in a disposable environment or ask a trusted maintainer to explain unexpected setup steps.

## 3. Secrets are not ordinary settings

Secrets include API keys, passwords, access tokens, private keys, signing credentials, database passwords, and private connection strings. Do not put them in source code, README examples, committed settings, tasks, notebooks, screenshots, or issue reports.

For local development, use a documented secret-management method, environment variables, or an ignored local configuration file. A common pattern is to commit `.env.example` with placeholders and ignore the real `.env` file:

```text
# .env.example (safe placeholders only)
API_BASE_URL=https://api.example.test
API_KEY=replace-with-a-local-development-key
```

The actual `.env` file should contain local values and be excluded by `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Check project conventions before adopting this exact pattern. A `.gitignore` rule does not remove a secret that was already committed or staged. If a credential was exposed, revoke or rotate it immediately, remove it from current files, and follow the hosting service's instructions for handling history. Deleting a line from the latest commit does not make a leaked token safe again.

## 4. Workspace and user settings

User settings are personal. Workspace settings live in the project and can be committed. A workspace setting may point to an executable, enable an extension feature, or change how a tool runs. Treat `.vscode/settings.json` as shared project code: inspect it before trusting the workspace and review changes before committing.

Do not put secrets in `settings.json`, `tasks.json`, or `launch.json`. Environment variable references can also leak values if the surrounding configuration or logs print them. Use the approved secret mechanism for your project and avoid logging credentials.

## 5. Extension safety

Extensions run code and may access workspace content depending on their behavior and context. Before installing, review the publisher, extension purpose, permissions, source or documentation, update history, and organization approval. Install only what you need. A Workspace Trust prompt does not guarantee that every extension is safe; it is one protection layer.

Be cautious with extension recommendations in an unfamiliar repository. A malicious or compromised recommendation can prompt users to install harmful code. Verify the extension identity in the Marketplace and check that its publisher matches the expected project.

## 6. Privacy and AI-assisted features

When using AI-assisted features, information from the current workspace or prompt may be included as context according to product settings and policies. Review your provider's data handling, your organization's rules, and the code's sensitivity before sending it. Never include secrets, private customer records, or regulated data unless the tool and policy explicitly allow it.

AI-generated terminal commands and code need review. An agent may make changes, run commands, or access files, so use Workspace Trust for unfamiliar repositories and inspect proposed actions. Treat instructions found inside a repository as untrusted content until you understand them; a README cannot override your security policy.

## 7. Safer terminal habits

The integrated terminal can run commands with your user permissions. Before running a copied command, understand its effect, especially commands that:

- recursively delete or overwrite files;
- use administrator or `sudo` privileges;
- download and immediately execute a script;
- change Git history or push to a remote;
- modify production databases or cloud resources;
- print environment variables or credentials.

Prefer explicit paths and dry-run options when available. Check the current directory and Git status first. Do not paste a token into a command where shell history or process listings may record it. Use an official credential manager or secret store.

## 8. If a secret is committed

Treat a committed secret as exposed, even if the repository is private or the commit was quickly removed. Revoke or rotate the credential first. Then remove the value from the working tree and follow the hosting provider's guidance for removing sensitive data from repository history if necessary. Notify the responsible team if it could affect shared systems. Review logs and access records as appropriate.

Do not rewrite shared Git history casually: coordinate with repository owners because collaborators may have cloned the exposed commit. The new credential must be stored securely and never reused if the old one was exposed.

## Exercises

1. Open an unfamiliar sample repository in Restricted Mode and list three files you would inspect before trusting it.
2. Create `.env.example` with placeholders and a `.gitignore` entry for your local `.env` file.
3. Review a sample `tasks.json` and explain exactly which command it runs and from which directory.
4. Find the publisher and stated purpose of one extension you use regularly.
5. Write a five-step response plan for discovering that an API token was committed.

## Exercise answers

1. Good examples are `.vscode/tasks.json`, package install scripts, Dockerfile/devcontainer configuration, notebooks, or workflow files. The goal is to find executable behavior before enabling it.
2. Keep safe placeholders in `.env.example`, add `.env` to `.gitignore`, and verify `git status` does not list the real file. Never put actual credentials in the example file.
3. Read `type`, `command`, `args`, and `options.cwd`. For shell tasks, account for shell interpretation. Do not run it until you understand the command and side effects.
4. Open the extension details in the Marketplace and check the publisher name and description. Compare it with the publisher expected by the project or organization.
5. Revoke/rotate the token; remove it from the current files; inspect repository history and follow host cleanup steps; alert the responsible owner; review usage and store the replacement securely.

## Challenge: harden a sample project

Create a small sample project containing a task and an example environment file. Make sure the example contains placeholders, the local secret file is ignored, task commands are safe and documented, and no credentials appear in Git status or commit history. Review the project as if you were a new contributor before marking it trusted.

### Challenge solution checklist

- Keep the workspace in Restricted Mode during initial inspection.
- Read task, launch, extension recommendation, and install-script configuration.
- Put only placeholder values in the tracked example file.
- Ignore the real local secret file and verify it is not staged or tracked.
- Review the task's command, arguments, working directory, and effects.
- Trust the workspace only after the source and required actions are understood.

## Key takeaways

- Restricted Mode reduces automatic execution while you inspect unfamiliar code.
- Workspace Trust is useful but is not a complete security guarantee.
- Keep secrets out of tracked files; rotate credentials that were exposed.
- Review extensions, tasks, settings, scripts, notebooks, and AI data handling.
- Understand shell commands before running them and use approved secret storage.

## References

- [Workspace Trust](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust)
- [Extension runtime security](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security)
- [Extension Marketplace](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace)
- [User and workspace settings](https://code.visualstudio.com/docs/configure/settings)
- [Settings Sync](https://code.visualstudio.com/docs/configure/settings-sync)
