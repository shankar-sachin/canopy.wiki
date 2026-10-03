# Sync with a remote

> Fetch, pull and push, what "ahead" and "behind" mean, and what to do when your branch and the remote have both moved on.

Your repository lives on your computer. A **remote** (usually called `origin`) is another copy, for example on GitHub. Three actions move commits between the two: **fetch** looks, **pull** brings other people's commits to you, and **push** sends yours.

Home shows where you stand next to the branch's upstream. `↑1` means one commit only you have (ahead). `↓2` means two commits only the remote has (behind). **in sync** means neither.

## Fetch, pull and push

| Action | What it does | Changes your files? |
| --- | --- | --- |
| **Fetch** | Downloads what is new on every remote, so the ahead and behind counts are up to date. | No. |
| **Pull** | Fetches, then brings the remote's new commits into your current branch. | Yes: new commits are added, and a merge or rebase may happen. |
| **Push** | Sends your new commits to the remote. | No. It changes the remote. |

Fetch is always safe, so do it whenever you like. Pull before you push if the remote may have moved.

## When your branch has diverged

A branch has **diverged** when you and the remote both have commits the other lacks, for example 1 ahead and 2 behind. Git will not simply push, because that would overwrite the remote's commits. You have three choices:

| Choice | What happens | Use it when |
| --- | --- | --- |
| Pull with merge | Creates a merge commit joining the two lines. | You want to keep history exactly as it happened. |
| Pull with rebase | Replays your commits on top of the remote's, then you push again. | You want a straight line of history. Your commits get new hashes. |
| Force push | Replaces the remote branch with yours. The remote-only commits are lost from that branch. | You rewrote your own commits on purpose and nobody else has built on them. |

> **Force push is the dangerous one.** canopy uses `--force-with-lease`, which refuses if someone pushed since your last fetch. That protects their work, but it still discards whatever is on the remote branch that you have not seen. When unsure, choose a pull.

Both pulls can stop on a conflict; see [Resolve a merge conflict](Console-conflicts).

## In canopy console

1. Press <kbd>f</kbd> to fetch from all remotes. Branches deleted on the remote are pruned from your list.
2. Press <kbd>p</kbd> to pull. Git's own configuration decides between merge and rebase (`pull.rebase`). With no upstream, canopy tells you to push first.
3. Press <kbd>P</kbd> to push. If the branch has no upstream, canopy pushes with `--set-upstream` to `origin` (or your first remote).
4. If you are behind, <kbd>P</kbd> says "Behind by N — pull first (p)". If there is nothing to send it says "Up to date — nothing to push".
5. If the branch has diverged, <kbd>P</kbd> opens "Branch has diverged: N ahead, M behind" with three choices: <kbd>r</kbd> pull with rebase, <kbd>m</kbd> pull with merge, <kbd>f</kbd> force push (with lease). Press <kbd>esc</kbd> to cancel. The force push is marked as dangerous in the menu.
6. Home warns you too: "Your branch has diverged (N ahead, M behind). P shows options."

Teach mode (<kbd>T</kbd>) shows each command in the footer as it runs. Press <kbd>z</kbd> to undo a pull.

## What git runs

canopy adds `--progress` so it can show progress, which is left out below.

```
$ git fetch --prune --all
$ git pull
$ git pull --rebase
$ git pull --no-rebase
$ git push origin main
$ git push --set-upstream origin main
$ git push --force-with-lease origin main
```

The <kbd>p</kbd> key runs plain `git pull`; the diverged menu adds `--rebase` or `--no-rebase`. `--force-with-lease` overwrites the remote only if it is still where you last saw it.

## If something goes wrong

- **"This branch has no upstream to pull from — push it first (P)".** Push first. The push creates the branch on the remote and sets the upstream.
- **"No remote configured".** Add one with `git remote add origin <url>` (press <kbd>!</kbd> to run a raw git command), or set the repository up with [Start a new repository](Console-new-repo).
- **You are on a detached HEAD.** There is no branch to push. Press <kbd>n</kbd> on the History tab to create a branch first.
- **Pull fails saying the branches have diverged and you must choose merge or rebase.** Git has no `pull.rebase` setting to fall back on. Press <kbd>P</kbd> instead: its menu lets you pick.
- **A pull stops on a conflict.** Follow [Resolve a merge conflict](Console-conflicts), or press <kbd>X</kbd> on Changes to abort the merge or rebase.
- **Push is rejected for permission.** You are not logged in to that remote, or you lack write access. For GitHub, see [Working with GitHub](Console-github-flow).
- **You force pushed by mistake.** If you have the old commits locally, see [Undo a mistake](Console-undo); the reflog remembers where the branch was.

## Related pages

- [Branches, merging and rebasing](Console-branches)
- [Resolve a merge conflict](Console-conflicts)
- [Working with GitHub](Console-github-flow)
- [Undo a mistake](Console-undo)
- [Git in ten minutes](Git-basics)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/syncing.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
