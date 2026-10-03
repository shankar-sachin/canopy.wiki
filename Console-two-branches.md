# Work on two branches at once

> Check out a second branch in its own folder with a worktree, so you never have to stash to switch.

Switching branches with half-done work in your folder means committing it or stashing it first. A **worktree** avoids that: it is a second folder for the same repository with a different branch checked out. Each folder has its own files and changes, and both share the same history, so a commit made in one shows up in the other.

Use a worktree when you want to keep something running or half-finished in one folder (a long build, a dev server, an unfinished refactor) while you fix something urgent on another branch.

## In canopy console

1. Press <kbd>4</kbd> for Branches, then <kbd>]</kbd> until you reach **Worktrees**.
2. Press <kbd>n</kbd> and type a branch name, existing or new. The folder is made next to your repository: `acme-app` with `fix/login` becomes `acme-app-fix-login`.
3. Select the new worktree and press <kbd>↵</kbd> to open it in canopy, or open the folder in your editor.
4. When you are done, select the worktree and press <kbd>d</kbd>. Choose **Remove**, which only works if the worktree has no uncommitted changes. **Force remove** deletes the folder and throws those changes away.
5. If you deleted a worktree folder by hand, press <kbd>x</kbd> to tidy up the leftover record.

> **Stash instead.** For a quick switch you can stash: <kbd>S</kbd> puts your changes aside (new files included), and on Stash (<kbd>5</kbd>) <kbd>g</kbd> pops them back. See [Put work aside with the stash](Console-stash).

## What git runs

canopy passes a full folder path; `<folder>` stands for it here. A new branch gets `-b`.

```
$ git worktree add -b <new branch> <folder>
$ git worktree add <folder> <existing branch>
$ git worktree list --porcelain
$ git worktree remove <folder>
$ git worktree remove --force <folder>
$ git worktree prune --verbose
```

## If something goes wrong

- **Git will not check out a branch that another folder already has.** A branch can only be checked out in one worktree at a time. Use a different branch name, or remove the other worktree first.
- **"That's the main worktree; it can't be removed."** The first entry in the list is your original folder. Only the extra ones can be removed.
- **"canopy has this worktree open; open another one first."** Open a different worktree (or the original) with <kbd>↵</kbd>, then remove this one.
- **Remove refuses because of uncommitted changes.** Commit or stash them in that folder, or choose **Force remove** only if you are sure you do not need them.
- **Lost changes?** See [Undo a mistake](Console-undo) for getting work back.

## Related pages

- [Put work aside with the stash](Console-stash)
- [Branches, merging and rebasing](Console-branches)
- [Resolve a merge conflict](Console-conflicts)
- [Undo a mistake](Console-undo)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/two-branches.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
