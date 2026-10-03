# Fix your last commit

> A typo in the message, a forgotten file, or a fix that belongs in an older commit.

Everyone makes a small mistake in a commit: a typo in the message, a file you forgot to add, or a change that belongs in a commit from a few steps back. Git can fix all three, and canopy desktop keeps the first two to a few clicks.

Fixing a commit really *replaces* it with a new one (it gets a new id). That is harmless while the commit is only on your computer. If you have already pushed it, read [If something goes wrong](#if-something-goes-wrong) first.

## In canopy desktop

### Fix the message or add a forgotten file

Both jobs use the **Amend last commit** box under the file list on the **Changes** page.

1. Open **Changes** in the sidebar. To add a forgotten file or a small edit, select it and click **Stage file** (or press <kbd>space</kbd> while the file list has focus, or click **Stage all**). To fix only the message, stage nothing.
2. Tick **Amend last commit**. If the summary box is empty, canopy fills the summary and description boxes with the last commit's message. Change the words you want.
3. Click **Amend** (<kbd>⌘↵</kbd>, or Ctrl+↵ on Windows and Linux). The last commit is replaced by one with your new message and the staged files included. A notice says *Amended the last commit*.

![The Changes page with Amend last commit ticked, the last commit's message filled in above it, and the commit button reading Amend](https://shankar-sachin.github.io/canopy/assets/desktop/amend.png)

*Amend last commit fills in the old message, and the button changes to Amend.*

> **Only staged files are added.** Amend never stages anything for you. Files you have not staged stay out of the commit, so stage the forgotten file first. (A normal commit with nothing staged does stage everything; amend does not.)

### A change that belongs in an older commit

canopy desktop can't edit a commit that is older than the last one, because that needs an interactive rebase, which canopy console has (see [Fix your last commit in canopy console](Console-fix-last-commit)). In canopy desktop you have two choices:

1. **The simple way:** make the fix and commit it as a new commit with a clear message such as *Fix typo from the parser change*. Nothing is rewritten, so it is safe even after you have pushed.
2. **If nothing has been pushed:** open **History**, select the commit *just before* the one you want to fix, and click **Reset to here…**, then **Soft**. Every change after that commit comes back as staged changes. Make your fix and commit again. This turns all the later commits into one, so use it only when that is fine.

![The Reset dialog on the History page, with the buttons Cancel, Soft, Mixed and Hard](https://shankar-sachin.github.io/canopy/assets/desktop/reset.png)

*Soft keeps every undone change staged, ready to commit again.*

## What git runs

These are the commands canopy desktop runs for the fixes above:

```
$ git add -- <file>
$ git commit -m "the new message" --amend
$ git reset --soft <commit>
```

`--amend` replaces the last commit instead of adding a new one. With **Show git commands** turned on in Settings, each notice also shows the command it ran.

## If something goes wrong

- **You amended and it was the wrong thing.** Press <kbd>⌘Z</kbd> (Ctrl+Z on Windows and Linux) or click the undo arrow in the top bar. The branch goes back to the commit as it was before, with your changes staged. See [Undo a mistake](Desktop-undo).
- **"Write a short summary of what changed first."** The summary box is empty. Type a summary, then click again.
- **You already pushed the commit.** An amended commit is a different commit, so the branch now shows as diverged and **Push** asks what to do. **Force push** replaces the remote copy with yours (it uses `--force-with-lease`, so it stops if someone else pushed in the meantime). Only do that on a branch nobody else is using; otherwise leave the old commit alone and add a new commit with the fix. See [Sync with a remote](Desktop-syncing).
- **Amend picked up more than you wanted.** Undo, unstage what you did not mean to include (the **−** button on the file, or **Unstage all**), and amend again.
- **A rebase or merge is in progress.** Finish or abort it first. See [Resolve a merge conflict](Desktop-conflicts).

## Related pages

- [Undo a mistake](Desktop-undo)
- [Write good commits](Desktop-commits)
- [Sync with a remote](Desktop-syncing)
- [Fix your last commit in canopy console](Console-fix-last-commit) (can also fix older commits)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/desktop/fix-last-commit.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
