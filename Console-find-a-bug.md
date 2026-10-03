# Find the commit that broke something

> Bisect to the commit that introduced a bug, then use blame and file history to understand it.

Something worked last week and doesn't now. Somewhere in between, a commit broke it. You can find that commit without reading every change: pick a commit where things still worked, and git narrows the range by half each time you test one.

That search is called **bisect**. Blame and file history help once you have found the commit: they show who changed a line, and what happened to a file over time.

## In canopy console

### Bisect: let git do the halving

1. Commit or stash your changes. canopy stops with a message if there are uncommitted changes to tracked files, because bisect checks out other commits.
2. Press <kbd>3</kbd> for History and select a commit where things still worked. It has to be older than the newest commit.
3. Press <kbd>b</kbd>. canopy asks **Start bisect?** and shows the good commit you picked and that HEAD, what you have now, counts as bad. Confirm with <kbd>↵</kbd>.
4. Git checks out a commit halfway between. Build it, run it, do whatever shows the bug.
5. Press <kbd>b</kbd> again and choose **Good**, **Bad** or **Skip** (skip if you cannot test that commit). The prompt shows about how many steps are left.
6. When git finds it, canopy says **Found it** and names the commit. Choose **Finish and show it** to stop bisecting and jump to that commit in History.
7. To give up at any point, choose **Stop bisecting**. That takes you back to where you started.

### Blame: who changed this line

On Changes (<kbd>2</kbd>), or on a file in a commit's diff, press <kbd>B</kbd>. Each line shows the commit that last changed it. <kbd>↵</kbd> jumps to that commit. <kbd>B</kbd> again shows the file as it was just before that change, so you can keep digging back.

### File history

Press <kbd>L</kbd> on a file to see only the commits that touched it, following renames. <kbd>esc</kbd> goes back to the full history.

## What git runs

Bisect starts with your current commit as bad and the commit you picked as good. Blame and file history are read-only.

```
$ git bisect start HEAD <good commit>
$ git bisect good
$ git bisect bad
$ git bisect skip
$ git bisect reset
$ git blame --porcelain -- <file>
$ git log --follow -- <file>
```

The log line also carries canopy's own format and paging options.

## If something goes wrong

- **"Commit or stash your changes first."** Bisect will not start with uncommitted changes to tracked files. Commit them, or stash them and bring them back afterwards ([stash](Console-stash)).
- **"Select an older commit where things still worked."** You selected the newest commit. Select an older one, then press <kbd>b</kbd>.
- **You are in the middle of a bisect and want out.** Press <kbd>b</kbd> and choose **Stop bisecting**. It runs `git bisect reset` and returns you to your branch.
- **Blame shows "not committed".** Those lines are edits you have not committed yet, so no commit owns them.
- **You checked out an old commit while testing and lost track of your branch.** Go to Branches (<kbd>4</kbd>), select your branch and press <kbd>space</kbd>. Work done on a checkout with no branch is not on any branch; see [Undo a mistake](Console-undo) for finding it again.

## Related pages

- [Put work aside with the stash](Console-stash)
- [Undo a mistake](Console-undo)
- [Branches, merging and rebasing](Console-branches)
- [Write good commits](Console-commits)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/find-a-bug.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
