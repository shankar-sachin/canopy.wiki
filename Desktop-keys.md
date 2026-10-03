# Keyboard shortcuts

> Every keyboard shortcut in canopy desktop, on macOS, Windows and Linux.

canopy desktop is a mouse-first app, so it has a short list of shortcuts: a few for the whole window and a few for lists. Everything else is a button. On macOS the shortcuts use <kbd>⌘</kbd> (Command); on Windows and Linux the same shortcuts use <kbd>Ctrl</kbd>.

canopy console has many more, because it is driven entirely from the keyboard. Its keys are different on purpose: see [the canopy console keys](Console-keys).

## Anywhere in the window

| macOS | Windows and Linux | What it does |
| --- | --- | --- |
| <kbd>⌘O</kbd> | <kbd>Ctrl+O</kbd> | Open a repository (a folder picker). |
| <kbd>⌘R</kbd> | <kbd>Ctrl+R</kbd> | Refresh: look at the repository again. |
| <kbd>⌘Z</kbd> | <kbd>Ctrl+Z</kbd> | Undo the last commit, reset or checkout. It shows what it will do and asks first. It only works when you aren't typing in a text box, so it doesn't get in the way of undoing text. |
| <kbd>⌘,</kbd> | <kbd>Ctrl+,</kbd> | Open [Settings](Desktop-settings). |
| <kbd>⌘1</kbd> to <kbd>⌘9</kbd> | <kbd>Ctrl+1</kbd> to <kbd>Ctrl+9</kbd> | Go to a page, counting down the sidebar (below). Only once a repository is open. |

The number shortcuts follow the order of the sidebar:

| Key | Page | Key | Page |
| --- | --- | --- | --- |
| <kbd>⌘1</kbd> | Home | <kbd>⌘6</kbd> | Pull requests |
| <kbd>⌘2</kbd> | Changes | <kbd>⌘7</kbd> | Issues |
| <kbd>⌘3</kbd> | History | <kbd>⌘8</kbd> | Actions |
| <kbd>⌘4</kbd> | Branches | <kbd>⌘9</kbd> | Notifications |
| <kbd>⌘5</kbd> | Stash |  |  |

## On the Changes page

| Key | What it does |
| --- | --- |
| <kbd>↓</kbd> or <kbd>j</kbd> | Select the next file. |
| <kbd>↑</kbd> or <kbd>k</kbd> | Select the previous file. |
| <kbd>space</kbd> | Stage the selected file, or unstage it if it is already staged. It does nothing for a file in conflict: resolve those first (see [resolve a merge conflict](Desktop-conflicts)). |
| <kbd>⌘↵</kbd> (<kbd>Ctrl+↵</kbd>) | Commit, from the summary or description box. The commit button shows this shortcut. |

## On the History page

| Key | What it does |
| --- | --- |
| <kbd>↓</kbd> or <kbd>j</kbd> | Select the next (older) commit. |
| <kbd>↑</kbd> or <kbd>k</kbd> | Select the previous (newer) commit. |
| <kbd>/</kbd> | Jump to the search box. |

The single keys on these two pages only work when you aren't typing in a text box, and only when no dialog is open.

## In dialogs

<kbd>esc</kbd> closes a dialog without doing anything, the same as **Cancel**. It closes Settings and your account panel too, and it leaves the new-repository steps unless canopy is in the middle of something. While a dialog is open, all the shortcuts above are switched off, so a stray key can't act on the page behind it.

## What has no shortcut

Fetch, Pull, Push, stash, branch and merge actions and the GitHub buttons are all clicks: there is no shortcut for them in canopy desktop, and no command palette. If you'd rather drive everything from the keyboard, use [canopy console](Console-guide), which has a key for every action. You can use both on the same repository.

> **Text boxes.** In a text box, the usual keys of your system work as always (<kbd>⌘C</kbd>, <kbd>⌘V</kbd>, <kbd>⌘A</kbd> and so on). The single-key shortcuts above are turned off while you type.

## Related pages

- [A tour of canopy desktop](Desktop-tour)
- [Settings](Desktop-settings)
- [Undo a mistake](Desktop-undo)
- [Your daily workflow](Desktop-daily-workflow)
- [canopy console keys](Console-keys)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/desktop/keys.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
