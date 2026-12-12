# Chapter 031: Live Share and Collaborative Development

## Learning goals

Pair programming lets two people work through a problem together. VS Code Live Share can share an editing session so a host and guests can collaborate without sending a copy of the project. This chapter explains the host/guest model, sharing files and terminals, collaboration etiquette, access control, troubleshooting, and alternatives. Product status matters: the Live Share extension for VS Code is in maintenance mode, with no new features planned. Check its current support and alternatives before choosing it for a new team workflow.

## 1. Live collaboration versus Git collaboration

Git records changes as commits and supports asynchronous review. Live collaboration is a real-time session in which people can discuss and inspect work together. These approaches complement each other: use a shared session to pair or teach, then use normal Git branches and pull requests to record and review the final change.

Live Share uses a **host** who starts the session and **guests** who join. The host chooses what is shared and can end the session. A guest may be able to navigate shared files and follow the host's cursor, depending on the session settings. Sharing does not make every participant an owner of the repository; it grants access to parts of the active collaboration environment.

## 2. Set up and start a session

Install the Visual Studio Live Share extension from the Marketplace if it is available and permitted in your environment. Sign in using the supported account flow. Open the intended project folder, review what it contains, and remove or close sensitive files before sharing.

Start a session through the Live Share controls or Command Palette, then share the invitation through a private channel with the intended collaborator. Avoid publishing invitation links in a public issue or repository. Guests join using the link and may need to sign in or confirm access.

Before sharing, tell the guest the goal of the session, which files are relevant, and whether terminal or server access is included. The host should be ready to end the session immediately if the wrong folder or information is exposed.

## 3. Edit and navigate together

During a session, participants can inspect shared files and, when allowed, edit them. Use short verbal updates before making large changes. A guest can ask the host to follow their cursor or inspect a related file. Keep edits small enough that both people can understand the current state.

For effective pairing:

- Agree on the task and desired outcome before editing.
- Say what you are changing and why.
- Pause periodically to review the diff and run tests.
- Let the person learning drive the keyboard when teaching.
- Avoid simultaneous edits to the same lines without coordination.
- End by summarizing what changed and what remains.

Live presence is not a substitute for clear communication. A cursor moving around the screen may be confusing if the collaborators do not know the current question.

## 4. Share a terminal or local server carefully

Live Share can support collaboration features around terminals and forwarded servers, subject to extension settings and session behavior. A shared terminal can expose command output and may allow collaborators to run commands with the host environment's permissions. A forwarded server can make a host's local application reachable to guests.

Only share terminals and ports when they are required for the task. Do not share an elevated/admin shell, a terminal containing secrets, a production console, or a shell with access that guests should not have. Review the extension's current access controls and distinguish read-only access from write or terminal access. Stop servers and terminate shared terminals when finished.

Treat a forwarded port like any other remote access path. Verify which service is listening, avoid exposing private data, and close forwarding after the session. A local development server may lack authentication; do not assume the invitation link is a substitute for application security.

## 5. Roles, permissions, and host responsibility

The host controls the session and decides what to share. Guests should follow the host's instructions, avoid accessing unrelated files, and ask before running commands or changing configuration. Depending on options, guests may have read-only or editing capabilities. Confirm the current settings in the extension before inviting anyone.

The host remains responsible for the machine and repository. Review changes before committing. Keep credentials out of the workspace and terminal. If a secret appears in output or a shared file, stop sharing, remove it, and rotate it if it was exposed. Do not invite someone unless you recognize the identity and intend to grant access.

## 6. Use Git alongside collaboration

Live Share changes may appear in the host's working tree. Before and after a session, check Source Control and review the diff. Agree who will commit the change, use a descriptive message, and run tests. The guest should not assume that edits are permanently saved just because they were visible in the shared session.

For a longer collaboration, create a dedicated feature branch before the session. Commit coherent work afterward and use the repository's review process. This provides a durable history and avoids relying on a session transcript or memory.

### Example: pair on a validation bug

The host opens a disposable checkout and says: “The form accepts an empty email. Let's add one focused test and fix the behavior.” The guest first reads the test and asks what input is considered valid. Together they add an assertion for an empty value, run that test, and inspect the failure. The driver makes the implementation change while the other person reviews the diff. They run the full test command, stop the session, and the host commits the verified change on a feature branch. This sequence keeps the live edits focused and leaves a normal Git record.

## 7. Maintenance mode and alternatives

Microsoft documentation states that the Live Share extension for VS Code remains in maintenance mode, with no new features planned. Existing users may continue to use it where it works, but teams should evaluate support expectations, security policies, and alternatives. Microsoft notes that Live Share is deprecated in Visual Studio 2026; that statement concerns Visual Studio and does not by itself mean the VS Code extension has been removed. Check the current official status before relying on any product.

Alternatives depend on the collaboration need:

- GitHub pull requests for asynchronous code review and a recorded history.
- Screen sharing plus a call for walkthroughs where direct edits are not needed.
- A remote development environment or shared Codespace when collaborators need a common runtime.
- Other organization-approved pair-programming tools with active support.

Do not install an alternative solely because it is popular. Check its permissions, data handling, availability, and organizational approval.

## Troubleshooting

### A guest cannot join

Confirm the extension is installed and enabled, the invitation is current, both people can sign in, and network policies permit the service. Regenerate an invitation through the supported flow rather than sending credentials.

### The wrong project is shared

End the session immediately. Reopen the intended project, verify its path and visible files, and start a new session. Do not assume closing a tab removes the file from the shared workspace.

### A guest cannot edit

Check the session's current permissions and whether the file is read-only or excluded. The host should grant only the minimum access necessary, and only to a known collaborator.

### A terminal or server is unavailable

Check whether the feature is enabled for the session, whether the correct terminal or port is shared, and whether the process is running. Avoid broadening access to solve an issue without understanding the security impact.

## Exercises

1. Draft a pre-session checklist that identifies the project folder, collaborators, files, and access level.
2. In a safe practice project, start a Live Share session with a trusted teammate, edit one harmless line, and review the host's Git diff afterward.
3. Explain why a shared terminal requires more caution than a read-only code view.
4. Find the current official Live Share maintenance-mode notice and list two alternatives for a future team workflow.
5. Practice ending a session and checking that any shared terminal/server has stopped or been unshared.

## Exercise answers

1. Include the goal, repository path, collaborators' identities, sensitive files to exclude, whether edits/terminal/server sharing is needed, and how to end the session.
2. Make one harmless change such as editing a sample README. The host should inspect Source Control, verify the exact changed line, and decide whether to keep or revert it.
3. A terminal can run commands using the host's filesystem access, environment, credentials, and permissions. A read-only editor view has a narrower effect, though it can still reveal source code.
4. Current official Microsoft documentation says VS Code Live Share is in maintenance mode. Alternatives can include pull-request review for asynchronous work, an approved screen-share tool, or a shared development environment. Validate active support and policy before selection.
5. Use the extension's stop-sharing action, then inspect terminal processes and forwarded ports. Stop any development server and confirm it is no longer accessible.

## Challenge: run a safe pair-programming session

Use a disposable project with no secrets. Agree on one small bug, start a session with a trusted collaborator, and decide whether they need edit access. Fix the bug together, run a test, review the resulting Git diff, stop the session, and write a short summary of the final change.

### Challenge solution checklist

- The project is safe to share and contains no credentials or private data.
- The intended guest is identified and receives the invitation privately.
- Access is limited to what the task requires.
- Commands and shared ports are discussed before use.
- The final diff and tests are reviewed after the session.
- The session ends and temporary terminals/ports are cleaned up.

## Key takeaways

- Live Share supports real-time pair work, while Git preserves durable history.
- The host controls the session and must think about code, terminals, and port access.
- Share only with known collaborators and only what the task needs.
- The VS Code extension is in maintenance mode; evaluate current support and alternatives.

## References

- [Live Share: What is it?](https://learn.microsoft.com/en-us/visualstudio/liveshare/)
- [Install and sign in to Live Share in VS Code](https://learn.microsoft.com/en-us/visualstudio/liveshare/use/install-live-share-visual-studio-code)
- [Share a project and join a session](https://learn.microsoft.com/en-us/visualstudio/liveshare/use/share-project-join-session-visual-studio-code)
- [Live Share FAQ and alternatives](https://learn.microsoft.com/en-us/visualstudio/liveshare/faq)
