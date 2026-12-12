# Chapter 027: Dev Containers and Containerized Workspaces

## Learning goals

A Dev Container is a container configured as a development environment. VS Code connects to it so the terminal, project tools, and many extensions run inside the container while the editor interface remains on your computer. This chapter introduces prerequisites, `.devcontainer/devcontainer.json`, Dockerfiles, lifecycle commands, extensions, persistence, ports, security, and troubleshooting. You do not need to adopt containers for every project; they are most useful when a project benefits from a consistent toolchain.

## 1. What problem does a Dev Container solve?

Developers on one project can have different operating systems, runtimes, and installed libraries. A Dev Container describes a shared environment with a known base image, tools, extensions, and setup steps. A contributor can reopen the repository in a container and get a similar development environment.

VS Code's Dev Containers extension uses a container engine such as Docker. The source code may be mounted from your local filesystem or cloned into a container volume. The terminal and extensions that need project files run inside the container. Confirm the remote indicator says Dev Container before using commands: they now run in the container context.

Containers improve consistency, but they do not guarantee perfect reproducibility. Images, dependencies, networks, and external services can change. Pin important versions, document prerequisites, and rebuild when configuration changes.

## 2. Prerequisites and first open

Install VS Code, the Dev Containers extension, and a supported container engine configured for your operating system. Confirm the engine is running before opening a container. On Windows, Docker Desktop can use WSL 2; Linux systems may need permissions and daemon configuration. Follow the engine's official installation guide and your organization's policies.

Open an existing project and run **Dev Containers: Open Folder in Container**. VS Code can offer a template, reuse a Dockerfile, or use a Compose configuration. For an existing project, **Add Dev Container Configuration Files** creates starter files without immediately opening the container. Review generated configuration before building it.

## 3. Understand the configuration location

The common layout is:

```text
project/
  .devcontainer/
    devcontainer.json
    Dockerfile
```

A root `.devcontainer.json` is another supported option. `devcontainer.json` tells VS Code how to create or attach to the environment. It can select a base image or Dockerfile, choose the workspace folder, list extensions, and run setup commands. The configuration is usually committed so the team can share the environment. Do not place credentials in it.

Example using a base image:

```jsonc
{
  "name": "Node learning project",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:1-20-bookworm",
  "customizations": {
    "vscode": {
      "extensions": ["dbaeumer.vscode-eslint"]
    }
  },
  "postCreateCommand": "npm install"
}
```

This demonstrates the shape; verify that the image tag is maintained and appropriate for your project. `postCreateCommand` runs after container creation, so it should be safe to repeat and suitable for a new checkout. Avoid long, opaque shell commands when a Dockerfile or project script is clearer.

## 4. Use a Dockerfile for system tools

When the environment needs operating-system packages or a custom setup, define them in a Dockerfile. This makes system dependencies explicit and rebuildable. For example:

```dockerfile
FROM mcr.microsoft.com/devcontainers/javascript-node:1-20-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*
```

Package names and image versions should match the intended environment. Minimize layers and avoid downloading unverified scripts. If the project already has a Dockerfile, consider whether the development image should extend it rather than duplicate application setup.

## 5. Lifecycle and persistence

The lifecycle has stages such as image build, container creation, and post-create setup. `postCreateCommand` is commonly used for setup after the workspace is available. `postStartCommand` can run after a container starts; `postAttachCommand` runs when VS Code attaches. Use lifecycle commands intentionally: a command that modifies state every attach can create confusing behavior.

Container filesystems can be temporary. Changes stored in a container layer may disappear when the container is rebuilt or removed. Keep source code in the mounted workspace or a named volume, and store durable data in the intended location. If in doubt, test by rebuilding a disposable container before depending on it.

## 6. Extensions and users

List workspace extensions under the VS Code customizations section when every contributor needs them. VS Code installs them in the container when required. UI-only extensions may remain local, while language servers and tools usually run remotely. Extension-specific setup can require system packages; read the extension documentation.

Container user settings determine file ownership and permissions. Running all development processes as root can create files that the host user cannot edit or can increase risk from untrusted scripts. Use an appropriate non-root user where supported and understand the image's default user.

## 7. Compose, services, and ports

Projects that need a database or cache can use Docker Compose to start multiple services. The Dev Container can connect to a service on the Compose network. Keep service credentials for local development out of public repositories, even if the database is “only for development.” Use safe sample values or environment mechanisms and document how developers supply secrets.

If an application listens on a port inside the container, VS Code may detect and forward it. Forwarding makes it reachable from the local machine; it does not replace authentication or safe network configuration. Confirm the port and service, and stop forwarding when no longer needed.

## 8. Rebuilds and safe changes

Changes to the Dockerfile or devcontainer configuration may require **Dev Containers: Rebuild Container**. A simple source edit usually does not. Rebuilds can take time and rerun setup commands, so commit or save work first. Review the configuration diff before rebuilding, especially if it adds mounts, privileged access, broad host paths, or external scripts.

Workspace Trust still matters. A repository's container setup can execute build steps and commands. Inspect configuration from unfamiliar repositories, and do not approve privileged mounts or scripts without understanding them.

## Troubleshooting

### Container engine is unavailable

Start the container engine and confirm its CLI can reach the daemon. Check operating-system integration such as WSL 2 or Linux permissions. Read the engine logs before changing system settings.

### Build fails during package installation

Check the base image, package names, network access, and package repository status. Prefer a reproducible Dockerfile step and rerun the build. Do not pipe an unknown download directly into a shell to bypass a failure.

### Extensions appear missing

Confirm the window is connected to the container and check the Local/Container extension groups. Install compatible extensions into the container. Some extensions need additional tools installed in the image.

### Changes disappear after rebuild

Identify where files were written. Persist project edits in the mounted workspace, not only in a temporary container layer. Use a named volume only for data that should survive according to the project design.

## Exercises

1. Open a small trusted project in a Dev Container using a starter template.
2. Locate its `devcontainer.json` and identify the image, extensions, and lifecycle command.
3. Add a harmless extension recommendation and rebuild the container.
4. Run `node --version` inside the container and compare it with the local terminal.
5. Explain which files should persist when the container is rebuilt and why.

## Exercise answers

1. Use **Dev Containers: Add Configuration Files** to create a starter, review it, then use **Open Folder in Container**. The container engine must be running.
2. Open `.devcontainer/devcontainer.json`; the `image` or `dockerFile` property describes the environment, `customizations.vscode.extensions` lists editor extensions, and lifecycle commands describe setup actions.
3. Add an extension ID under the VS Code customizations section. Rebuild, then confirm it appears in the container extension group. Only recommend tools appropriate to the project.
4. Run `node --version` in the container's integrated terminal, then open a local window/terminal and run the same command. Different versions show why environment selection matters.
5. Source code and intentionally persistent data should be in mounted workspace paths or designed volumes. Temporary files in the container layer may be lost; verify the configuration and test a rebuild.

## Challenge: create a reproducible project container

For a small Node project, add a `.devcontainer/devcontainer.json` with a maintained Node development image, the ESLint extension, and an idempotent dependency-install step. Open the project in the container, verify the runtime and tests, then rebuild once to confirm the setup repeats. Do not add secrets or privileged host mounts.

### Challenge solution checklist

- The engine and Dev Containers extension are installed and running.
- Configuration identifies the image or Dockerfile and required extensions.
- Setup commands are safe to repeat and documented.
- Source files remain in the workspace after a rebuild.
- Runtime version and test results are verified inside the container.
- No credentials, unnecessary host mounts, or unexplained privileged settings are present.

## Key takeaways

- A Dev Container defines a project environment that runs in a container.
- `devcontainer.json`, Dockerfiles, and Compose can describe setup at different levels.
- Understand where files persist and where extensions/commands execute.
- Rebuild after configuration changes, save work first, and review setup scripts.
- Treat container configuration as executable code and inspect unfamiliar repositories.

## References

- [Developing inside a Container](https://code.visualstudio.com/docs/devcontainers/containers)
- [Create a Dev Container](https://code.visualstudio.com/docs/devcontainers/create-dev-container)
- [Dev Container specification](https://containers.dev/implementors/spec/)
- [Docker documentation](https://docs.docker.com/)
