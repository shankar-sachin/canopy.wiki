# Branches, merging and rebasing

> What branches are for, the two ways to combine them, and what to do when they collide.

A branch is a movable name for a commit. When you commit, the branch you are on moves forward. That is all it is, which is why branches are cheap: make one for every change, and `main` stays working while you experiment.

This page covers making, switching, renaming and deleting branches, bringing two branches together with a merge or a rebase, and what to do when they collide.

## Merge or rebase?

Both bring one branch's commits into another. They differ in the history they leave.

|  | Merge | Rebase |
| --- | --- | --- |
| What it does | Joins the two lines with a **merge commit** that has two parents. | Replays your commits on top of the other branch, as if you had started from its latest commit. |
| History | Keeps what really happened, including the fork. | A straight line, no merge commit. |
| Your commits | Unchanged. | Rewritten: they get new hashes. |
| Best for | Bringing a finished branch into `main`, or any commits others already have. | Tidying your own unshared branch before you open a pull request. |

> **The one rule.** Never rebase commits other people have already pulled. Rebasing rewrites them, and their copies will no longer match yours.

## In canopy console

Press <kbd>4</kbd> for the **Branches** tab. <kbd>]</kbd> and <kbd>[</kbd> switch between branches, tags, remotes, worktrees and submodules.

1. **Create:** press <kbd>n</kbd>, type a name (spaces become hyphens) and press <kbd>↵</kbd>. It is created from where you are now (HEAD) and checked out. On the History tab (<kbd>3</kbd>), <kbd>n</kbd> starts a branch at the selected commit instead.
2. **Switch:** select a branch and press <kbd>space</kbd> or <kbd>↵</kbd>.
3. **Merge:** check out the branch that should receive the changes, select the branch to bring in and press <kbd>M</kbd>. It runs at once, without asking.
4. **Rebase:** check out your branch, select the branch you want to build on and press <kbd>r</kbd>. Also runs at once.
5. **Rename:** select a local branch, press <kbd>R</kbd>, edit the name, press <kbd>↵</kbd>.
6. **Upstream:** press <kbd>u</kbd>; the box is prefilled with `origin/<branch>`. Pushing a new branch with <kbd>P</kbd> also sets it.
7. **Delete:** press <kbd>d</kbd>. A menu offers **Delete** (only if fully merged) and **Force delete** (even with unmerged commits); the letters in the menu are <kbd>d</kbd> and <kbd>D</kbd>. You cannot delete the branch you are on. Deleting a remote branch asks first, because it removes it for everyone.

> **Merge and rebase do not ask first.** Press <kbd>z</kbd> straight afterwards if it was not what you meant.

## What git runs

```
$ git switch -c feature/my-idea
$ git switch main
$ git merge --no-edit feature/my-idea
$ git rebase main
$ git branch -m old-name new-name
$ git branch --set-upstream-to origin/feature/my-idea
$ git branch -d feature/my-idea
$ git branch -D feature/my-idea
$ git push origin --delete feature/my-idea
```

`-d` refuses to delete unmerged work; `-D` does not.

## If something goes wrong

- **The merge or rebase stops and Changes shows a conflict.** Both branches changed the same lines. Follow [Resolve a merge conflict](Console-conflicts), or press <kbd>X</kbd> on Changes to abort and go back to where you were.
- **Git refuses to switch branches.** You have changes it would overwrite. Commit them, or stash them with [the stash](Console-stash), and switch again.
- **Git refuses to delete a branch.** It has commits that are not merged anywhere. Merge it first, or force delete only if you are sure you do not need them.
- **You deleted a branch you needed.** Its commits are still in the reflog for a while. See [Undo a mistake](Console-undo).
- **You merged or rebased the wrong way.** Press <kbd>z</kbd> to undo it.
- **After a rebase, push is refused.** Your commits were rewritten, so the branch has diverged from the remote. See [Sync with a remote](Console-syncing).

## Related pages

- [Resolve a merge conflict](Console-conflicts)
- [Sync with a remote](Console-syncing)
- [Work on two branches at once](Console-two-branches)
- [Tidy up commits before sharing](Console-clean-history)
- [Undo a mistake](Console-undo)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/branches.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
