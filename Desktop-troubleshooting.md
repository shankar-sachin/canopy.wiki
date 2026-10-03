# Troubleshooting

> Fixes for the problems people run into with canopy desktop.

The problems people run into with canopy desktop, grouped by where they show up. Each one says what you'll see and what to do. canopy never changes history without asking first, so most of these are about setup rather than lost work. If your problem isn't here, see the end of the page.

## Opening the app

### macOS says the app can't be opened

canopy desktop isn't signed with an Apple developer certificate yet, so macOS asks you to confirm it the first time. Open **System Settings**, go to **Privacy & Security**, scroll down and press **Open Anyway** next to the message about canopy, then open the app again. Or remove the quarantine flag from a terminal:

```
$ xattr -dr com.apple.quarantine /Applications/canopy.app
```

### Windows shows a blue SmartScreen warning

Same reason. Choose **More info**, then **Run anyway**. On Linux there is no such prompt.

### "git wasn't found"

canopy runs your own git, so it needs git installed. The account panel (click your name at the bottom of the sidebar) shows the git version canopy found, or says it wasn't found. Install git, quit canopy and open it again.

## GitHub pages

The pull requests, issues, Actions and notifications pages need the GitHub CLI (`gh`). When something is missing, the page shows a setup card instead of a list.

- **The GitHub CLI isn't installed.** The card shows the command for your system (`brew install gh` on macOS, `winget install --id GitHub.cli -e` on Windows) or a **GitHub CLI website** button. Install it, then press **Try again**.
- **You aren't logged in.** Run `gh auth login` in a terminal, follow the prompts, then press **Try again**. canopy never sees your token; it only asks `gh`.
- **"Not a GitHub repository."** The folder's remote isn't on GitHub, or it has no remote yet. Every git page still works; only the GitHub ones are unavailable. See [start a new repository](Desktop-new-repo) to connect one.
- **Wrong account.** The account panel shows who `gh` is logged in as. Run `gh auth logout` then `gh auth login` to switch, and press **Check again**.

The whole story is on [working with GitHub](Desktop-github-flow).

## Fix with AI or Open in editor does nothing (macOS)

These open a new Terminal window for your AI assistant or a terminal editor, and macOS asks once whether canopy may control Terminal. If you pressed **Don't Allow**, canopy shows a message saying it was denied. Turn it back on in **System Settings**, **Privacy & Security**, **Automation**, and switch on Terminal under canopy. Then try again.

If nothing opens even with permission, open [Settings](Desktop-settings) and check the **AI assistant** row lists one you have installed. For Fix with AI, canopy saves the prompt it built to `.git/canopy/fix-ci.md` inside the repository, so you can paste it into any assistant by hand.

## Changes and history

### The page didn't update

canopy watches for changes and refreshes by itself (see [live refresh](Desktop-highlighting)). If it lags, press <kbd>⌘R</kbd> (Ctrl+R on Windows and Linux). If that always fixes it, your repository may be on a network drive or a synced folder (Dropbox, iCloud, OneDrive) that doesn't report changes; set **Refresh** to 2s in Settings.

### A file I changed isn't listed

It is probably ignored by git (in `.gitignore`), so git doesn't track it. See [ignore files](Desktop-ignore-files). Also check you opened the right repository.

### The commit button says "Nothing to commit"

Nothing is staged. Stage files with the **+** next to each one, **Stage all**, or press <kbd>space</kbd> on a selected one. See [write good commits](Desktop-commits).

## Fetch, pull and push

- **"Nothing to push."** Your branch has no commits the remote lacks. Nothing is wrong.
- **"This branch isn't on the remote yet."** Use the Push button: canopy publishes the branch for you.
- **Push is rejected, or the Push dialog offers three choices.** The remote has commits you don't have. Choose **Pull with merge** or **Pull with rebase**, then push again. **Force push** overwrites the remote, so only use it on a branch of your own that you rewrote on purpose; canopy uses `--force-with-lease`, which refuses if someone else pushed in the meantime. See [sync with a remote](Desktop-syncing).
- **Asked for a password, or authentication fails.** git needs credentials for the remote. Run `gh auth login` and pick HTTPS or SSH, or set up a credential helper. See [start a new repository](Desktop-new-repo).

## Merges and conflicts

A merge, rebase or cherry-pick that stops on a conflict is not an error: git is asking you to choose. The Changes page shows the conflicting files with help for each. Pick a side (or both) for every conflict, then finish. See [resolve a merge conflict](Desktop-conflicts). You can also back out completely: press **Abort** on the banner at the top of Changes (it asks first), and you're back where you started.

## I made a mistake

Press <kbd>⌘Z</kbd> (Ctrl+Z) or the undo button in the toolbar. It shows what it will take back (the last commit, reset or checkout) and asks before doing it. It only works when the cursor isn't in a text box. For anything older, see [undo a mistake](Desktop-undo), which also covers getting back work you thought was lost.

## A shortcut does nothing

- A dialog is open. Shortcuts are off while one is; press <kbd>esc</kbd> first.
- Your cursor is in a text box. The single-key shortcuts (<kbd>j</kbd>, <kbd>k</kbd>, <kbd>space</kbd>, <kbd>/</kbd>) and undo are off while you type.
- No repository is open, so page shortcuts (<kbd>⌘1</kbd> to <kbd>⌘9</kbd>) have nowhere to go.

The full list is on [keyboard shortcuts](Desktop-keys).

## Updating

Check Settings, then Updates, for the command that matches how you installed: `brew upgrade --cask canopy-desktop` or `winget upgrade shankars.canopy-desktop`. For an AppImage, the .deb package or a hand-built copy, download the new version from the release page. If canopy can't reach GitHub, **Check now** says so and you can try again later.

## Still stuck

Open **Settings**, then **About**, and press **Report a problem**. Say what you did, what you expected and what happened, and include the version shown in About. If a message had a "detail" line under it, copy that too. To start over with settings, quit canopy and delete `~/.canopy/desktop.json`; your repositories are untouched.

## Related pages

- [Settings](Desktop-settings)
- [Keyboard shortcuts](Desktop-keys)
- [Undo a mistake](Desktop-undo)
- [Working with GitHub](Desktop-github-flow)
- [FAQ](Desktop-faq)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/desktop/troubleshooting.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
