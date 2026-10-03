# A tour of canopy desktop

> Every page of the desktop app, what it shows, and what you can do there.

canopy desktop is a window with a sidebar on the left and one page on the right. The sidebar lists the pages you use on the open repository, and the toolbar above every page has the buttons you use most: **Fetch**, **Pull**, **Push**, undo and refresh.

This page walks through the app in the order you meet it: the welcome screen, the window, then each sidebar page. Everything canopy does is a normal git command. With **Show git commands** on (Settings, General), a notice shows the command it ran after each action.

## The welcome screen

Until a repository is open, canopy shows the welcome screen.

![The welcome screen: the canopy logo, the buttons Open a repository and Start a new one, a Recent list with three repositories, and a Settings button](https://shankar-sachin.github.io/canopy/assets/desktop/welcome.png)

*The welcome screen, with the repositories you opened recently.*

- **Open a repository…** (<kbd>⌘O</kbd> (Ctrl+O on Windows and Linux)) picks a folder that is already a git repository.
- **Start a new one…** turns a folder into a repository and can put it on GitHub. See [Start a new repository](Desktop-new-repo).
- **Recent** lists the repositories you opened before. Click one to open it. The small x on a row removes it from the list, and **Settings** opens the settings.

## The window

- **Repository switcher** (top of the sidebar): shows the repository name and the branch you are on. Click it to close this repository and return to the welcome screen.
- **Sidebar pages**: Home, Changes, History, Branches and Stash, then a **GitHub** group with Pull requests, Issues, Actions and Notifications. A number beside a page is a count: changed files or conflicts, branches (shown when you have more than one), stashes, and unread notifications.
- **Toolbar**: the page title, then pills for commits to push (**↑N**) or pull (**↓N**), the **Fetch**, **Pull** and **Push** buttons, an undo button and a refresh button.
- **Bottom of the sidebar**: your GitHub account (click it to see your account, your git name and email, and whether git and the GitHub CLI are found), the gear for Settings, and the canopy version.

The first nine pages have shortcuts: <kbd>⌘1</kbd> to <kbd>⌘9</kbd> (Ctrl+1 to Ctrl+9 on Windows and Linux) go to them in sidebar order, so <kbd>⌘1</kbd> is Home and <kbd>⌘9</kbd> is Notifications. <kbd>⌘R</kbd> refreshes by hand, though canopy also notices changes on its own. See [keyboard shortcuts](Desktop-keys) for the full list.

## Home

The starting point. It shows where you are and what to do next.

![The Home page for the repository acme-app: a summary card, tiles for staged and changed files, a Next steps list, a GitHub card and the recent commits](https://shankar-sachin.github.io/canopy/assets/desktop/home.png)

*Home: the repository, its counts, and the next thing to do.*

- A card with the repository name, its folder, the branch you are on (**on main**), the branch it follows (**tracks origin/main**) and how far ahead or behind you are. During a merge or rebase it also shows a badge saying so.
- Tiles for **Staged**, **Changed**, **Conflicts**, **Stashes**, **Branches** and **Remotes**. Each has a small **?** that explains the word in plain language.
- **Next steps**: plain sentences such as "1 changed file(s). Stage what you want, then commit." with a button that does it, such as **Open Changes**, **Commit**, **Push**, **Pull**, **Open History** or **Open Branches**.
- A **GitHub** card when the repository is on GitHub and you are set up: the pull request for your branch, reviews waiting for you and unread notifications. If the latest CI run failed, a banner offers **Details**, **View in GitHub** and **Fix with** your AI assistant.
- **Recent commits** (the latest 12) and **Branches** (up to 10).

### The "New to git?" card

The first time, Home also shows a short card, "New to git? Four ideas": change, stage, commit and push. Dismiss it when you are done. **Show it again** in Settings, General brings it back.

![Home with the New to git card open and the Staged tile expanded to explain what staging means](https://shankar-sachin.github.io/canopy/assets/desktop/learning.png)

*The intro card, and the explanation that opens from a tile's question mark.*

## Changes

Where you stage and commit. Files are listed on the left in groups, and the diff of the selected file is on the right. The groups are **Conflicts** (only during a merge or rebase), **Staged** and **Changes**. A letter beside each file says what happened to it: M changed, A added, D deleted, R renamed.

![The Changes page: the changed files, a diff with three lines picked and a Stage 3 lines button, and the commit box](https://shankar-sachin.github.io/canopy/assets/desktop/changes.png)

*Changes: pick lines in the diff, stage them, and commit.*

- Click the **+** beside a file to stage it, or **&minus;** to unstage it. **Stage all** and **Unstage all** do every file. With the file list focused, <kbd>↑</kbd> and <kbd>↓</kbd> (or <kbd>j</kbd> and <kbd>k</kbd>) move the selection and <kbd>space</kbd> stages or unstages the selected file.
- Above the diff: **Open in editor**, **Stage file** (or **Unstage file**) and **Discard…**. Discard throws away your edits to the file, and for a new file deletes it. It asks first, because git cannot bring them back.
- Each block of changes has **Stage hunk** (or **Unstage hunk**). To stage single lines, click a **+** or **&minus;** line to pick it (shift-click for a range), then press **Stage N lines**.
- The commit box has a **Summary**, a **Description**, an **Amend last commit** checkbox and the commit button. The button says **Commit N files** when something is staged, **Stage all & commit** when nothing is, **Amend** when the checkbox is ticked, and is greyed out with **Nothing to commit** when the folder is clean. <kbd>⌘↵</kbd> (Ctrl+Enter on Windows and Linux) commits from either text box.
- During a merge, rebase, cherry-pick or revert, a banner says so and offers **Abort** and a continue button. Conflicted files come first, with **Keep mine (ours)**, **Take theirs** and **Mark resolved**.
- When there is nothing to show, the page says "Working tree clean".

The pages [Write good commits](Desktop-commits), [Fix your last commit](Desktop-fix-last-commit) and [Resolve a merge conflict](Desktop-conflicts) use this page.

## History

The commits on your branch, newest first, drawn as a graph. Click a commit to see its title and message, who made it and when, its full id, its parents and its diff. <kbd>↑</kbd> and <kbd>↓</kbd> (or <kbd>j</kbd> and <kbd>k</kbd>) move through the list.

![The History page: a search box and the commit graph on the left, and the selected commit's details, action buttons and diff on the right](https://shankar-sachin.github.io/canopy/assets/desktop/history.png)

*History: the graph, and the selected commit with its actions.*

- The search box finds commits by message, or by author with **@name**. <kbd>/</kbd> jumps to it. Tick **All branches** to include every branch, not only this one. **Load more** at the bottom shows 200 more.
- Buttons on the selected commit: **Check out**, **New branch here…**, **Tag…**, **Cherry-pick**, **Revert** and **Reset to here…**. The ones that can lose work explain what they will do first.
- A commit's parents are links; click one to jump to it.

![The Reset dialog on the History page with the choices Soft, Mixed and Hard](https://shankar-sachin.github.io/canopy/assets/desktop/reset.png)

*Reset to here…: Soft keeps changes staged, Mixed keeps them unstaged, Hard discards them.*

## Branches

Four tabs, each with a count: **Local** branches, **Remote** branches, **Tags** and **Remotes** (the servers you push to, with their addresses). **New branch…** starts one from where you are.

![The Branches page on the Local tab, listing the branches with how far ahead or behind each is](https://shankar-sachin.github.io/canopy/assets/desktop/branches.png)

*Branches: switch, merge, rebase, rename or delete.*

On a local branch you can **Check out**, **Merge into** the current branch, **Rebase onto** it, **Rename** or **Delete**. The branch you are on shows only **Rename**. Each of these asks first and says what it will do. The **Remote** tab can check a branch out as a local one, merge it, or delete it on the server. See [Branches, merging and rebasing](Desktop-branches).

The **Tags** tab lists tags with **Check out**, **Push** and **Delete**. Make a tag from History with **Tag…**. See [Tag a version and publish a release](Desktop-tags-releases).

![The Branches page on the Tags tab, listing the tag v0.1.0 with its buttons](https://shankar-sachin.github.io/canopy/assets/desktop/tags.png)

*The Tags tab.*

## Stash

A shelf for half-done work. **Stash changes…** puts your uncommitted changes aside (you can name it, and tick **Include new (untracked) files**) and leaves a clean folder. Pick a stash in the list to see what is in it, then **Apply** it (bring the changes back and keep the stash), **Pop** it (bring them back and remove it) or **Drop…** it. Dropping deletes it for good, so it asks first. See [Put work aside with the stash](Desktop-stash).

![The Stash page: the list of stashes and the diff of the selected stash with Drop, Apply and Pop buttons](https://shankar-sachin.github.io/canopy/assets/desktop/stash.png)

*Stash: what is on the shelf, and what is in each item.*

## The GitHub pages

These use the GitHub CLI (`gh`) with your own login; canopy never asks for a password or stores a token. If `gh` is not installed or you are not logged in, the page says so and shows the commands to run, with a **Try again** button. In a repository with no GitHub remote they say that instead. The git pages work either way. See [Working with GitHub](Desktop-github-flow).

### Pull requests

Filter by **Open**, **Mine**, **To review** or **All**. Each row shows the author, the branches, whether checks passed and the review state. Pick one for its description, checks, reviews and comments. Buttons: **View in GitHub**, **Check out**, **Comment…**, **Review…**, **Close…** and **Merge…**. **New PR…** opens one from your branch. See [Review a pull request](Desktop-review-a-pr).

![The Pull requests page: the list of pull requests and the selected pull request's checks, reviews and comments](https://shankar-sachin.github.io/canopy/assets/desktop/prs.png)

*Pull requests: the list, and everything about the selected one.*

### Issues

Filter by **Open**, **Assigned to me** or **All**. On the selected issue: **Comment…**, and **Close** or **Reopen**. **New issue…** is at the top.

### Actions

Recent CI runs for **This branch** or **All branches**, refreshed every 15 seconds while you look. Pick a run to see its jobs and steps. For a failed run you also get the end of its log, **Details**, **Re-run failed jobs** and **Fix with** your AI assistant, which writes a prompt from the failure and opens the assistant with it. See [Fix a failing CI run](Desktop-fix-ci).

![The Actions page: a list of CI runs and the failed log of the selected run](https://shankar-sachin.github.io/canopy/assets/desktop/runs.png)

*Actions: the runs, and why one failed.*

### Notifications

Your GitHub notifications, from **All repositories** (the default) or just **This repository**. Tick **Read too** to include the ones you have read. On one, **Open in canopy** jumps to the pull request or issue (when it belongs to the open repository), **View in GitHub** opens the browser and **Mark as read** clears it. **Mark all read** clears the lot after asking.

![The Notifications page: unread notifications for a pull request, an issue and a failed CI run, with the pull request selected](https://shankar-sachin.github.io/canopy/assets/desktop/notifications.png)

*Notifications: what needs you, with a button to jump to it.*

## Undo

The undo button in the toolbar (or <kbd>⌘Z</kbd>, Ctrl+Z on Windows and Linux) takes back the last commit, reset or checkout. It shows what it will change before it does anything, and your uncommitted changes are kept. See [Undo a mistake](Desktop-undo).

![The Undo dialog: it names the last action and says what will change, with Cancel and Undo buttons](https://shankar-sachin.github.io/canopy/assets/desktop/undo.png)

*The undo dialog explains before it acts.*

## Settings

The gear at the bottom of the sidebar (or <kbd>⌘,</kbd>, Ctrl+, on Windows and Linux) opens Settings, with four sections. **General** has the theme shortcut, your text editor, **Show git commands**, **Refresh** (how often canopy looks for outside changes), **Pull** (Default, Merge or Rebase), the AI assistant, and the recent list. **Appearance** picks and edits themes. **Updates** checks for a new version. **About** has the version and links. See [Settings](Desktop-settings) for every option.

![The General section of Settings, with rows for the text editor, Show git commands, Refresh, Pull and the AI assistant](https://shankar-sachin.github.io/canopy/assets/desktop/settings-general.png)

*Settings, General.*

## Related pages

- [Keyboard shortcuts](Desktop-keys)
- [Your daily workflow](Desktop-daily-workflow)
- [Git in ten minutes](Git-basics)
- [Syntax highlighting and live refresh](Desktop-highlighting)
- [Troubleshooting](Desktop-troubleshooting)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/desktop/tour.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
