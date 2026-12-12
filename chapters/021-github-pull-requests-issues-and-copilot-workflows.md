# Chapter 021: GitHub Pull Requests, Issues, and Copilot Workflows

## What you will learn

This chapter connects local Git work to collaboration on GitHub. You will learn what the GitHub Pull Requests and Issues extension adds, how to create and review a pull request, how to work with issues, and how to use optional AI assistance responsibly. Git support in VS Code can clone, fetch, pull, and push without the pull request extension. The extension adds GitHub-specific issue and pull request workflows. Their features and labels can change, so confirm the current controls in the official documentation linked below.

## 1. Git and GitHub are different

Git is a version-control system that records changes and branches. GitHub is a hosting and collaboration service for Git repositories. VS Code's built-in Git support helps you stage, commit, and synchronize changes. For pull requests and issues, install the **GitHub Pull Requests and Issues** extension and sign in when prompted.

You do not need an extension merely to push a commit to GitHub. You do need an account with the appropriate repository permissions. Signing in does not grant write access to every project. For an open-source repository where you cannot push, use the project's contribution process, often by creating a fork and opening a pull request from your fork.

## 2. Prepare a branch for review

A pull request proposes changes from one branch into a target branch. Begin with a clean, up-to-date branch according to your team's workflow. Create a feature branch, make a focused change, test it, review the diff, and commit it. A small pull request is easier for others to understand than a large collection of unrelated edits.

Before creating the request, verify:

- the repository and current branch are correct;
- only intended files are changed;
- the code builds or tests pass as expected;
- no credentials, personal data, or unrelated files are included;
- your branch has been pushed to a remote you can use.

The source control view shows changed files and commits. `git status`, `git diff`, and `git log` are useful terminal checks when you want more detail. Keep the branch name descriptive, such as `fix/search-empty-state`.

## 3. Create a pull request

After installing the extension and signing in, open the Pull Requests view or run **GitHub Pull Requests: Create Pull Request** from the Command Palette. Choose the head branch containing your work and the base repository/branch that should receive it. Write a specific title and a description that explains the problem, solution, and verification.

A useful description can answer:

1. What user-visible problem does this change solve?
2. What important changes did you make?
3. How did you test it, and what remains uncertain?

If the repository has a pull request template, fill in its sections. Re-read the target repository and branch before creating the request; a correct change sent to the wrong project is still a mistake. The extension opens the new request for review. Confirm its files and destination on GitHub if the change is important or sensitive.

For unfinished work, use a draft pull request if the project supports it. Drafts let teammates see progress without implying that the change is ready to merge. Convert it to ready only after the checks and review requested by your team.

## 4. Review a pull request in VS Code

Use the Pull Requests view to find requests assigned to you, created by you, or available in the repository. Selecting a request can check out its branch or open a review experience. Read the description, changed-file list, and diff before leaving comments. Follow the project’s review conventions: identify the exact problem, explain why it matters, and suggest a clear next step.

When reviewing, consider:

- Does the code match the stated behavior?
- Are edge cases or errors handled?
- Are tests and documentation appropriate?
- Does the change introduce a security or privacy concern?
- Is a suggested change actually required, or only a preference?

The extension can help navigate and comment on a request, but the reviewer remains responsible for understanding the proposed change. Check the final diff after updates. A new commit can change code you reviewed earlier.

## 5. Work with issues

Issues track bugs, questions, and planned work. The GitHub Pull Requests and Issues extension can display and manage issues when signed in. Use the repository's templates and labels. A useful bug report includes reproducible steps, expected behavior, actual behavior, relevant environment details, and a small sanitized log or screenshot when appropriate.

Do not publish private customer information, passwords, access tokens, or personal data in an issue. Remove secrets from logs before sharing. Search existing issues first to avoid duplicates and follow project rules for security reports; some projects use a private vulnerability-reporting process instead of a public issue.

Link related work clearly. A commit or pull request may mention an issue identifier, but automatic closing syntax and permissions depend on the hosting platform and repository settings. Confirm the result rather than assuming a reference closed an issue.

## 6. Authentication and permissions

VS Code can use browser sign-in for GitHub operations. The pull request extension also needs GitHub access for its repository features. Use the account selector if you work with more than one GitHub account. Verify that the account has access to the intended repository before attempting a push or review action.

If an operation is denied, read the response and check the account, remote, branch protection rules, and repository permissions. Do not paste an access token into a chat, terminal transcript, settings file, or commit. If credentials were exposed, revoke or rotate them promptly through the account's official security controls.

## 7. Optional Copilot and AI-assisted work

VS Code can provide AI features through GitHub Copilot when the feature is available to your account and permitted by your organization. AI can help explain code, suggest a test, summarize a diff, or draft documentation. Availability, model selection, usage limits, and data handling depend on the current product and account policy. Review official setup and privacy information before sending work code to an AI service.

Treat generated output as a proposal. A safe workflow is:

1. Give a narrow task and relevant, non-sensitive context.
2. Ask for a small change or explanation rather than an unbounded rewrite.
3. Inspect every changed file and understand the logic.
4. Run tests, linters, and security checks appropriate to the project.
5. Review the final diff and remove unrelated changes before committing.

AI suggestions can be incorrect, outdated, insecure, or inconsistent with project conventions. Do not accept code you cannot explain. Do not use an AI assistant as the only reviewer of safety-critical code. Never send credentials, private user data, or code prohibited by your organization's policies. A generated pull request summary is a draft; verify that it accurately describes the real change.

## Example: write a pull request description

Imagine a web page shows an empty table with no guidance. You add a message and a link to create the first item. A clear request might look like:

```markdown
## Problem
New users saw a blank table and did not know how to add their first item.

## Change
Show an empty-state message with a link to the create form.

## Verification
- Ran the table component tests.
- Checked the empty and populated states in the browser.
```

The exact template varies by project. Mention limitations honestly; do not say tests passed unless you ran them.

## Common problems

### Pull Request view is missing

Install or enable the GitHub Pull Requests and Issues extension, open a Git repository, and sign in. If organizational policy restricts the extension, follow that policy instead of bypassing it.

### You can see a repository but cannot push

Read access is not write access. Confirm your account and permissions. If you are contributing to another person's project, create a fork or follow its contribution guide.

### The wrong branch appears as the source

Check the current branch in the status bar and compare the base/head selectors in the create view. Cancel and correct them before creating the request.

### AI produces a plausible but incorrect change

Inspect the diff, ask for reasoning or tests, and verify behavior yourself. Revert or edit changes that do not meet the requirement. Never merge solely because the suggestion looks polished.

## Exercises

1. In a practice repository, create a feature branch, make a small change, and prepare a pull request title and description without submitting it.
2. Find a public repository's contribution guide and identify its pull request template or review expectations.
3. Draft a bug report with reproducible steps and expected/actual behavior. Use fictional data only.
4. Ask an AI assistant to explain a small non-sensitive function. Verify the explanation against the code and write down one limitation or uncertainty.
5. Review a sample diff and list one correctness question, one test suggestion, and one possible privacy/security concern.

## Exercise answers

1. A reasonable title names the change, such as `Add empty state to item table`. The body should state the problem, change, and checks. Keep the branch and target correct; leave the request unsubmitted if the exercise says so.
2. Look for `CONTRIBUTING.md`, a pull request template under `.github`, and documented tests or code style. Requirements differ by project, so follow that project's own instructions.
3. Include steps such as “open the sample page, select Save with an empty title”; expected: validation explains the missing title; actual: the form silently closes. Do not include real personal details.
4. Compare each claim with the function's parameters, branches, and return values. A limitation could be an untested edge case or a dependency on behavior outside the function.
5. Answers depend on the selected diff. Good questions ask about actual behavior, request tests for changed branches, and check whether logs or examples reveal private data.

## Challenge: contribute a reviewed change

In a repository where you have permission, make one small, tested change on a feature branch. Inspect the diff, push the branch, and create a pull request using the project's template. Ask a teammate to review it, respond to feedback with another commit, and confirm the final base branch and changed files before merging. If you do not have a suitable repository, perform the preparation steps locally and leave the pull request as a draft or do not submit it.

### Challenge solution checklist

- A separate feature branch contains the focused change.
- The working tree and staged diffs contain only intended files.
- The relevant checks have been run and their results are described truthfully.
- The request has a useful title, accurate description, and correct base branch.
- Review comments are answered, and the latest diff is rechecked before merge.
- Any AI-assisted code was independently understood and tested; no secret or prohibited data was shared.

## Key takeaways

- Git handles local history; GitHub hosts collaboration workflows.
- Pull requests propose branch changes, and issues organize discussion and bug reports.
- Check repository, branch, account, and permissions before publishing.
- AI assistance is optional and must be checked like any other proposed code.
- Follow the project's contribution, security, and data-handling policies.

## References

- [Work with GitHub in VS Code](https://code.visualstudio.com/docs/sourcecontrol/github)
- [Using Git source control in VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [Set up GitHub Copilot in VS Code](https://code.visualstudio.com/docs/setup/copilot)
- [Work with chat messages and responses](https://code.visualstudio.com/docs/chat/chat-overview)
- [GitHub documentation: About pull requests](https://docs.github.com/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
