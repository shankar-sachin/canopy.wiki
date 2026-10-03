# A tour of canopy console

> Every screen of canopy console, what it shows, and the key to get there.

Everything in canopy console lives in one window with ten tabs. Each tab is a screen, usually with a list on the left and details on the right. This page shows every screen, what it is for, and the key that gets you there. On a narrow terminal the tab names shorten to Log, Refs, Repos, PRs and CI.

The examples come from a small demo repository. Run `canopy` inside any git repository to see your own.

## Moving around

| Key | What it does |
| --- | --- |
| <kbd>1</kbd> to <kbd>9</kbd>, <kbd>0</kbd> | Jump to a tab: Home, Changes, History, Branches, Stash, Workspace, Reflog, Pull requests, Issues, Actions. |
| <kbd>tab</kbd> and <kbd>⇧tab</kbd> | Next and previous tab. |
| <kbd>j</kbd> <kbd>k</kbd> or <kbd>↓</kbd> <kbd>↑</kbd> | Move down and up a list. <kbd>g</kbd> and <kbd>G</kbd> jump to the top and bottom. |
| <kbd>↵</kbd> and <kbd>esc</kbd> | Open the selected item, and go back. |
| <kbd>?</kbd> | Every key that works on the screen you are on. |
| <kbd>:</kbd> | The command palette: type a few letters of any action and press <kbd>↵</kbd>. <kbd>⌃P</kbd> and <kbd>⌃K</kbd> open it too. |
| <kbd>T</kbd> | Show or hide teach mode, the footer that shows the git command behind each action. |
| <kbd>⌃T</kbd> | Cycle through the themes. |
| <kbd>q</kbd> | Quit. |

The bar at the bottom always lists the most useful keys for the screen you are on. Actions that work everywhere have the same key on every tab: <kbd>c</kbd> commit, <kbd>p</kbd> pull, <kbd>P</kbd> push, <kbd>f</kbd> fetch, <kbd>z</kbd> undo and <kbd>S</kbd> stash.

## Home (1)

Where you are and what to do next. The top panel shows the branch, what it tracks, how far ahead or behind it is, and counts of staged, changed, conflicted and stashed files. **Next steps** turns that into plain advice with the key to press: "2 file(s) staged and ready. Press c to commit." Recent commits with a graph are below. On a wide terminal, a GitHub card on the right shows the pull request and checks for your branch.

## Changes (2)

Everything you have edited, in three groups: **Conflicts**, **Changes** and **Staged**. The right side shows the diff of the selected file.

| Key | Action |
| --- | --- |
| <kbd>space</kbd> | Stage or unstage the file. |
| <kbd>a</kbd> | Stage or unstage everything. |
| <kbd>↵</kbd> | Open the diff to stage single lines or hunks. |
| <kbd>c</kbd> | Commit what is staged. |
| <kbd>A</kbd> | Amend the last commit. |
| <kbd>d</kbd> | Discard your edits to the file (asks first, and cannot be undone). |
| <kbd>e</kbd> | Open the file in your editor. |
| <kbd>i</kbd> | Add the file to `.gitignore`. |
| <kbd>L</kbd> and <kbd>B</kbd> | History of the file, and blame. |

Details: [Write good commits](Console-commits). While a merge or rebase has conflicts, this tab also shows the conflict panel: see [Resolve a merge conflict](Console-conflicts).

## History (3)

Every commit, newest first, with a branch graph, the short hash, message, author and age. The commit's changes show on the right; <kbd>↵</kbd> moves into them and <kbd>h</kbd> moves back. <kbd>/</kbd> searches. From here you can act on a commit:

| Key | Action |
| --- | --- |
| <kbd>space</kbd> | Check out the commit. |
| <kbd>n</kbd> | Start a new branch at the commit. |
| <kbd>T</kbd> | Tag the commit. |
| <kbd>C</kbd> and <kbd>t</kbd> | Cherry-pick the commit, and revert it. |
| <kbd>r</kbd> | Reset the branch to the commit (a menu asks how). |
| <kbd>i</kbd> | Interactive rebase from the commit. |
| <kbd>F</kbd> | Fold staged changes into the commit as a fixup. |
| <kbd>y</kbd> | Copy the hash. |

Related: [Tidy up commits before sharing](Console-clean-history) and [Undo a mistake](Console-undo).

## Branches (4)

Local and remote branches with their ahead and behind counts. <kbd>]</kbd> and <kbd>[</kbd> switch the list between **Branches**, **Tags**, **Remotes**, **Worktrees** and **Submodules**.

| Key | Action |
| --- | --- |
| <kbd>space</kbd> or <kbd>↵</kbd> | Check out the branch. |
| <kbd>n</kbd> | New branch. |
| <kbd>M</kbd> and <kbd>r</kbd> | Merge the selected branch into the current one, and rebase the current one onto it. |
| <kbd>R</kbd> and <kbd>u</kbd> | Rename, and set the upstream. |
| <kbd>d</kbd> | Delete. |

Details: [Branches, merging and rebasing](Console-branches), [Tag a version and publish a release](Console-tags-releases) and [Work on two branches at once](Console-two-branches).

## Stash (5)

Work you have put aside. Press <kbd>S</kbd> anywhere to stash your changes (untracked files included); here <kbd>space</kbd> applies the selected stash, <kbd>g</kbd> pops it and <kbd>d</kbd> drops it.

Details: [Put work aside with the stash](Console-stash).

## Workspace (6)

Every repository canopy can find in your workspace folders, with its branch, whether it has changes, and how far ahead or behind it is. <kbd>↵</kbd> opens one, <kbd>F</kbd> fetches all of them, and <kbd>/</kbd> filters the list. Set the folders with `workspace_dirs` in [the config](Console-config).

## Reflog (7)

Every place `HEAD` has been: commits, checkouts, resets, merges. It is your safety net, because a commit that looks lost is usually still listed here. The right side shows what an entry changed, and <kbd>r</kbd> resets to it.

Details: [Undo a mistake](Console-undo).

## Pull requests (8)

The repository's pull requests from GitHub, through the `gh` command. <kbd>f</kbd> cycles open, mine, review requested and all. <kbd>↵</kbd> opens one, <kbd>space</kbd> checks it out, <kbd>r</kbd> reviews, <kbd>M</kbd> merges and <kbd>n</kbd> opens a new one for your branch.

## Issues (9)

Issues, with <kbd>n</kbd> to create one, <kbd>C</kbd> to comment, <kbd>X</kbd> to close or reopen, <kbd>o</kbd> to open it in your browser and <kbd>f</kbd> to cycle the filter.

## Actions (0)

CI runs for your branch, updating live. <kbd>e</kbd> shows what went wrong, <kbd>L</kbd> the whole log, <kbd>R</kbd> re-runs the failed jobs and <kbd>A</kbd> hands a failure to your AI assistant. <kbd>]</kbd> switches to **Releases**. Your GitHub inbox is not a tab: <kbd>⌥N</kbd> opens Notifications from anywhere.

Details: [Working with GitHub](Console-github-flow), [Review a pull request](Console-review-a-pr) and [Fix a failing CI run](Console-fix-ci).

## The command palette

Forgot a key? Press <kbd>:</kbd> and type what you want to do, such as "stash" or "tag". The palette lists the matching actions for the screen you are on, with their keys, and <kbd>↵</kbd> runs the one you select. Your own custom commands from the config are in it too.

## Where to next

- [Your daily workflow](Console-daily-workflow) puts these screens together into one loop.
- [Keyboard shortcuts](Console-keys) lists every key.
- [Configuration](Console-config) shows how to change keys, themes and behaviour.

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/tour.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
