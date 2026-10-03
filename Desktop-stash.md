# Put work aside with the stash

> Save half-done changes without committing them, switch to something else, and bring them back later.

The stash is a shelf for half-done work. You have changes you are not ready to commit, but you need a clean folder right now: to switch branches, pull, or fix something urgent. Stash them, do the other thing, then bring them back.

A stash is stored inside your repository (not sent to GitHub), and you can keep several. Each one is named `stash@{0}`, `stash@{1}` and so on, newest first. The **Stash** page in the sidebar shows a count of how many you have.

## In canopy desktop

### Put changes aside

1. Open **Stash** in the sidebar and click **Stash changes…**.
2. In the **Stash changes** dialog, give it a name so you recognise it later (optional, for example *half-done refactor*). **Include new (untracked) files** is ticked for you when there are brand-new files; leave it ticked to put those aside too.
3. Click **Stash**. Your files go back to how they were at the last commit, and the stash appears in the list.

If nothing has changed, canopy says *Nothing to stash: the working tree is clean.*

### Bring it back

1. Open **Stash** and click the stash in the list. The right side shows exactly what is in it.
2. Click **Pop** to bring the changes back and remove the stash, or **Apply** to bring them back and keep the stash (handy to try the same changes on another branch).
3. Click **Drop…** and then **Drop** to delete a stash you don't need any more.

![The Stash page listing stash@{0} with its diff on the right and the buttons Drop, Apply and Pop](https://shankar-sachin.github.io/canopy/assets/desktop/stash.png)

*Pick a stash to see what is in it, then Pop, Apply or Drop.*

> **Drop can't be undone.** canopy's undo arrow covers commits, checkouts and resets, not stashes. Check the name in the confirm dialog (**Drop stash@{0}?**) before you click **Drop**.

## What git runs

The stash buttons run plain git. `--include-untracked` is what puts brand-new files aside too, and `-m` is the name you typed.

```
$ git stash push --include-untracked -m "half-done refactor"
$ git stash apply stash@{0}
$ git stash pop stash@{0}
$ git stash drop stash@{0}
```

## If something goes wrong

- **Apply or Pop stops with an error about local changes.** Git won't bring a stash back over files you have changed since. Commit those changes or stash them first, then try again. Nothing was lost; the stash is still in the list.
- **Pop leaves conflicts.** The stash and your current files changed the same lines. When that happens git keeps the stash, so nothing is lost. Fix the files on **Changes** and drop the stash when you are done. See [Resolve a merge conflict](Desktop-conflicts).
- **The notice says something like "Popped stash@{0} failed".** That is the error toast for a failed Pop, and the reason follows in the notice. The stash is still in the list, so read the reason, fix it, and try again.
- **The stash is on the wrong branch.** Stashes are not tied to a branch. Switch to the right branch and click **Apply** there.
- **You dropped one by mistake.** canopy can't bring it back. Git usually still holds the content for a while, but finding it takes advanced git commands, so double-check the name before you drop.
- **You popped and want it back on the shelf.** Click **Stash changes…** again. [Undo a mistake](Desktop-undo) covers commits and resets, not stashes.

## Related pages

- [Branches, merging and rebasing](Desktop-branches)
- [Resolve a merge conflict](Desktop-conflicts)
- [Undo a mistake](Desktop-undo)
- [Work on two branches at once](Console-two-branches) (canopy console: switch without stashing)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/desktop/stash.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
