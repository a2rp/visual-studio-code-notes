# Chapter 020: Source Control, Git, and Merge Conflicts

## Learning goals

VS Code includes a Source Control view for working with Git repositories. You will learn how to recognize repository state, inspect changes, stage and commit files, create and switch branches, compare versions, resolve basic merge conflicts, and use the terminal when the interface does not show the action you need. The examples assume Git is installed and a repository is open. Source Control makes Git easier to inspect; it does not remove the need to understand what a command or commit changes.

## 1. Open the right repository

Open a project folder that contains a `.git` directory, or clone a repository using **Git: Clone** from the Command Palette. VS Code detects Git when the executable is installed and available. The Source Control icon in the Activity Bar opens the changes view. If the folder is not a repository, VS Code may offer **Initialize Repository**. Initialize only the intended project folder; starting Git in a parent directory can accidentally include unrelated projects.

Check the repository name shown in the status bar and the files listed in Explorer. When uncertain, use the integrated terminal:

```bash
git status
git rev-parse --show-toplevel
```

The first command summarizes changes; the second prints the repository root. Confirm that root before staging or committing.

## 2. Understand working tree, staging, and commits

Git tracks snapshots. Files you edit are in the **working tree**. The **staging area** is a proposed set of changes for the next commit. A **commit** records that staged snapshot with a message. Staging lets you commit only part of your work or group related files together.

In Source Control, changed files appear under categories such as Changes and Staged Changes. Selecting a file opens a diff, where additions and removals are highlighted. Use the plus icon beside a file to stage it, or stage all only after reviewing every listed change. The minus icon can unstage a file without deleting it from disk.

Before a commit:

1. Read the full change list.
2. Open diffs and check for accidental secrets, generated files, or unrelated edits.
3. Stage only the intended files.
4. Write a short message describing the change.
5. Commit, then check the resulting status.

Example terminal workflow:

```bash
git status
git diff
git add README.md src/app.js
git diff --cached
git commit -m "Add greeting to home page"
git status
```

`git diff --cached` shows the exact staged snapshot. A commit is local until you push it to a remote.

## 3. Make commits in VS Code

Enter a commit message in the Source Control message box and select **Commit**. If there are no staged changes, VS Code may ask whether to stage all changes and commit. This is convenient for a small, reviewed change, but explicitly staging files is safer when several unrelated files are modified.

A useful commit message starts with an action and names the outcome: `Add validation to signup form` or `Document local setup`. Avoid vague messages such as `changes` or `update`. If hooks or signing are configured, Git may ask for additional setup or reject a commit; read the message instead of repeatedly clicking Commit.

After committing, the changes list may become empty, while an outgoing indicator shows commits that have not been pushed. Use **Push** or **Sync Changes** only after confirming the destination remote and branch. Pulling or syncing can bring remote changes into the current branch, so inspect prompts and conflicts.

## 4. Review diffs and history

The diff editor compares one version with another. The default view is often side-by-side; use the toolbar to switch to inline when that is easier to read. Select a line to see which part changed. For a new file, the diff displays all lines as additions.

Open the file timeline or use **View File History** if available through the Git tools/extension in use. Git's built-in commands provide a reliable fallback:

```bash
git log --oneline --decorate -10
git show --stat HEAD
git show HEAD -- README.md
```

History helps answer “when did this line change?” and “what else was in that commit?” Review the author, message, and diff before reverting or cherry-picking. Do not assume that a file's current content is identical to the last commit just because its tab is saved.

## 5. Branches for separate work

A branch is a movable name for a line of commits. It lets you work on a feature or fix without changing the main branch immediately. Use the branch indicator in the status bar to create or switch branches. The Source Control view can also provide branch actions.

Example:

```bash
git switch -c feature/contact-form
# edit and test files
git status
git add src/contact.js
git commit -m "Add contact form handler"
```

Return to the main branch only after considering uncommitted changes. Git may prevent a switch if doing so would overwrite edits. Commit, stash, or carefully discard only after reviewing the changes. Stashing temporarily stores working-tree changes, but it is not a substitute for a meaningful commit in shared work.

## 6. Merge conflicts

A merge conflict occurs when Git cannot automatically combine edits to the same region. In a conflicted file, Git may write markers:

```text
&lt;&lt;&lt;&lt;&lt;&lt;&lt; HEAD
your current branch version
&#61;&#61;&#61;&#61;&#61;&#61;&#61;
the incoming branch version
&gt;&gt;&gt;&gt;&gt;&gt;&gt; feature/change
```

VS Code recognizes common conflict markers and may show actions such as **Accept Current**, **Accept Incoming**, **Accept Both**, or **Compare Changes**. These buttons insert text; they cannot decide which behavior is correct. Read both versions and the surrounding code, then produce the intended final result. “Accept both” may duplicate a function or break syntax.

Resolve each conflict by editing the file, remove all conflict markers, save, and run relevant tests. Then stage the resolved file. Use `git status` to verify no unmerged paths remain, and complete the merge or rebase as directed. If unsure, stop and preserve the current work rather than choosing a side blindly.

### Conflict example

Suppose one branch changes a welcome message to “Welcome back” and another adds the user's name. A correct resolution might combine both intentions:

```js
console.log(`Welcome back, ${user.name}`);
```

This is only correct if both requirements still apply. Read the feature context and tests before combining.

## 7. Discarding, reverting, and recovering

Discarding a change replaces working-tree content with another version and can lose edits. Use it only after reading the diff and confirming the change is unwanted. Source Control offers per-file discard actions; the terminal equivalent can be destructive, so avoid commands such as `git reset --hard` unless you understand exactly which work will be removed.

Reverting a commit creates a new commit that undoes an earlier commit's effect. This is often safer for shared history than rewriting or deleting published commits. In VS Code, use the relevant command only after identifying the exact commit. Git's `git revert <commit>` is explicit; inspect the result and resolve any conflict.

For uncommitted work, regular backups and small commits are the easiest recovery strategy. Git cannot recover edits that were never saved or staged/committed in some form.

## 8. Authentication and remotes

The remote is where commits are sent, often GitHub. Verify the remote before pushing:

```bash
git remote -v
git branch --show-current
```

VS Code may use a credential manager or ask you to sign in. Never paste a token into a source file, task, or commit. If authentication fails, use the supported credential flow and inspect the error; repeated pushes will not repair an expired or misconfigured credential. Check that the remote URL and account are the intended ones.

## Common problems

### Source Control shows no changes

Confirm that you edited files inside the open repository and saved them. Check `git status`; ignored files or a nested repository can also explain why a file is absent.

### A file is staged but still listed as modified

The file changed again after staging. Review both the staged and unstaged diffs; stage the additional intended changes before committing.

### Push is rejected because the remote has new commits

Fetch/pull according to the project's workflow, review incoming commits, and resolve any conflicts. Do not force-push to a shared branch unless you are explicitly responsible for that branch and understand the effect.

### Merge editor actions are confusing

Use **Compare Changes**, inspect both sides, edit the final file manually, remove markers, save, and run tests. The buttons are shortcuts, not a correctness guarantee.

## Exercises

1. In a practice repository, modify one text file. Inspect its diff, stage only that file, inspect the staged diff, and commit it.
2. Create a branch named `practice/readme-edit`, make a small README change, and commit it.
3. Run `git remote -v` and `git branch --show-current`. Explain what each output tells you.
4. Create a conflict in a temporary practice repository by changing the same line on two branches. Merge them and resolve the conflict in VS Code.
5. Find the most recent commit and inspect its changes without editing the repository.

## Exercise answers

1. Use the Source Control file diff, stage the selected file, then inspect Staged Changes before committing. `git diff --cached` is the terminal equivalent for the staged review.
2. Use the status-bar branch menu or `git switch -c practice/readme-edit`; edit and save README, inspect the diff, stage the file, and commit with a descriptive message.
3. `git remote -v` lists fetch/push destination URLs. `git branch --show-current` prints the checked-out branch. Verify both before pushing.
4. Make separate commits on two branches that alter one line differently, switch to one branch, and merge the other. Choose/compose the intended final line in VS Code, remove markers, save, test, stage, and finish the merge.
5. Use the Source Control history/timeline if available, or run `git log -1` and `git show --stat HEAD`; inspect the actual diff with `git show HEAD`.

## Challenge: a safe feature workflow

In a disposable repository, create a feature branch, make a small change, and commit it. Switch to the main branch, make a different change to the same area, and commit. Merge the feature branch, resolve the conflict by preserving both intended behaviors, run the available checks, and inspect the final diff before pushing.

### Challenge solution

Create the feature branch first and commit its change. Return to the main branch, make and commit the second change. Merge the feature branch from the main branch. Use VS Code's merge editor to compare both edits, but decide the final content yourself. Save the file, search for `<<<<<<<`, `=======`, and `>>>>>>>` to ensure no markers remain, run tests/build, inspect `git status` and the diff, and commit the merge. Push only to the intended remote branch.

## Key takeaways

- Review working-tree and staged diffs separately; a commit records staged content.
- Branches isolate work, while commits create inspectable checkpoints.
- Conflict buttons do not understand your requirements; validate the merged result.
- Discard and reset actions can destroy work; inspect before using them.
- Check the current branch and remote before pushing.

## References

- [Using Git source control in VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [Git support](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git)
- [Resolve merge conflicts](https://code.visualstudio.com/docs/sourcecontrol/overview#_merge-conflicts)
- [Git documentation: branches and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
