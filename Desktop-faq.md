# FAQ

> Short answers to common questions about canopy desktop.

Short answers to common questions about canopy desktop. If something is not working, try [Troubleshooting](Desktop-troubleshooting).

## Choosing and installing

### Which app should I use?

New to git, or you prefer a window? Use canopy desktop. It explains each git word, gives you a button for the next step, and asks before anything destructive. Want everything from the keyboard? [canopy console](Console-guide) is the power tool: interactive rebase, bisect, worktrees, every repository at once and your own commands. You can use both on the same repository; they share themes in `~/.canopy`.

### How do I install it?

On a Mac: `brew install --cask shankar-sachin/canopy/canopy-desktop`. On Windows: `winget install shankars.canopy-desktop`. On Linux, download the `.deb` or AppImage from [Downloads](https://shankar-sachin.github.io/canopy/download.html). See [canopy desktop](https://shankar-sachin.github.io/canopy/desktop.html) for details.

### Why does my computer say the app isn't trusted?

canopy desktop is a release preview and isn't signed or notarized yet. On a Mac, open System Settings → Privacy & Security and click **Open Anyway** once. On Windows, SmartScreen may say it doesn't recognize the app: click **More info**, then **Run anyway**. Linux builds don't need this.

### How do I update it?

Settings → **Updates** checks for a newer version once a day when canopy starts (you can turn that off, or press **Check now**) and tells you how to update for the way you installed it. On a Mac with Homebrew that is `brew upgrade --cask canopy-desktop`; with winget, `winget upgrade shankars.canopy-desktop`.

## Using it

### What shortcuts does it have?

A short list: open, refresh, undo, settings, and <kbd>⌘1</kbd> to <kbd>⌘9</kbd> (Ctrl+1 to Ctrl+9 on Windows and Linux) to jump between pages. See [Keyboard shortcuts](Desktop-keys).

### Can I undo a mistake?

Most of them. The undo button in the top bar, or <kbd>⌘Z</kbd> (Ctrl+Z on Windows and Linux), takes back the last commit, reset or checkout; it shows what it will do and asks first. For anything older, the reflog remembers where every branch has been. See [Undo a mistake](Desktop-undo).

### How do I see the git commands it runs?

Turn on **Show git commands** in Settings. canopy then shows the command behind each action.

### Can I turn off the colors in diffs, or the automatic refresh?

Not the colors: highlighting is always on. The instant refresh has no off switch either, but you can slow the timer down or turn it off in Settings → General → **Refresh**. See [Syntax highlighting and live refresh](Desktop-highlighting).

### Can an AI assistant help fix a failing CI run?

canopy can hand a failed CI run to an AI assistant you have installed, with **Fix with** on the Actions page or the Home banner. Pick the assistant in Settings. See [Fix a failing CI run](Desktop-fix-ci).

## About canopy in general

### Does canopy replace git?

No. canopy runs the real `git` for everything, so your hooks, config, signing and credential helpers all work, and you can mix it freely with the command line. Nothing is stored in a separate format.

### Is it safe to use on important repositories?

canopy asks before anything destructive, and undo takes back most actions. Everything it does is a normal git command, and you can have it show you each one. Git can't restore edits you discarded with a hard reset or **Discard…**, so those ask first and say so.

### Does it send my code anywhere?

No. Git runs on your computer. The GitHub features use your own GitHub CLI (`gh`) login and only contact GitHub when you open a GitHub page or act on one. Checking for a new version only asks GitHub which version is latest.

### Can I use it with GitLab or Bitbucket?

All the git features work with any remote. The GitHub pages are GitHub-only for now.

### Do canopy desktop and canopy console share settings?

They share the theme files in `~/.canopy`. In Settings → General, **Share settings** can copy the theme, text editor, AI assistant and git-command setting to or from canopy console, on request. Everything else is set separately: canopy console's options are in [its config.toml](Console-config), and canopy desktop's are in its Settings page.

### What does it cost, and what's the license?

canopy is free and open source under the MIT license. The code is on [GitHub](https://github.com/shankar-sachin/canopy), and contributions are welcome as pull requests; see CONTRIBUTING.md in the repository.

### How do I report a bug?

[Open an issue](https://github.com/shankar-sachin/canopy/issues) with what you did, what you expected, which app and version, and your operating system.

## Related pages

- [Troubleshooting](Desktop-troubleshooting)
- [A tour of canopy desktop](Desktop-tour)
- [Settings](Desktop-settings)
- [Git in ten minutes](Git-basics)
- [canopy console FAQ](Console-faq)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/desktop/faq.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
