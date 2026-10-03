# FAQ

> Short answers to common questions about canopy console.

Short answers to common questions about canopy console. For the desktop app, see its own FAQ; for anything git-shaped, start with [Git in ten minutes](Git-basics).

## How do I install and update it?

canopy console runs on macOS, Linux and Windows. On macOS and Linux use Homebrew (`brew install shankar-sachin/canopy/canopy`) or the install script; on Windows use `winget install shankars.canopy`, the install script, or the .zip from GitHub Releases. See [Get started](https://shankar-sachin.github.io/canopy/get-started.html). The command is `canopy`; [Command line](Console-cli) lists every flag.

To update, run `brew upgrade canopy` for Homebrew, `winget upgrade shankars.canopy` for winget, or re-run the install command you used.

## Which key is <kbd>⌃</kbd>, and where is <kbd>⌘</kbd>?

The console uses <kbd>⌃</kbd> (Control) and <kbd>⌥</kbd> (Option or Alt), never <kbd>⌘</kbd>, because terminals do not pass Command through. So commit is <kbd>⌃S</kbd> and notifications are <kbd>⌥N</kbd>, on every system.

## How do I find a key?

Press <kbd>?</kbd> for the help for the screen you are on, or <kbd>:</kbd> for the command palette, which lists everything you can do and lets you search by name. [Keyboard shortcuts](Console-keys) has the full list.

## How do I undo something?

Press <kbd>z</kbd>. It undoes the last thing canopy did, such as a commit, a merge, a rebase or a pull. For older mistakes, the Reflog tab (<kbd>7</kbd>) remembers where every branch has been. See [Undo a mistake](Console-undo).

## What is teach mode?

A footer that shows the exact git command behind what you just did, so you learn git as you use it. Press <kbd>T</kbd> to turn it on or off. For a command canopy has no key for, press <kbd>!</kbd> to run raw git.

## Does it replace git?

No. canopy console runs the real `git` on your machine and reads the same repositories, so anything you do in it shows up in git and the other way round. You can drop back to the command line at any time.

## Is it safe?

Actions that lose work ask first, and <kbd>z</kbd> undoes most of the rest. Everything canopy does is a normal git command, and teach mode shows each one. Git cannot restore edits you threw away with a hard reset or discard, so those ask first and say so. Merge and rebase on the Branches tab run at once (undo with <kbd>z</kbd>), and force push is offered only from the diverged menu, where it is marked dangerous. See [Branches, merging and rebasing](Console-branches) and [Sync with a remote](Console-syncing).

## Does it send my code anywhere?

No. Git runs on your computer. The GitHub tabs use your own GitHub CLI (`gh`) login and only contact GitHub when you open one or act on it.

## Does it work with GitLab, Bitbucket and others?

Yes for the git parts: commits, branches, fetch, pull and push work with any remote. The PRs, Issues, Actions and Releases tabs are GitHub only.

## Where are my settings?

In `~/.canopy/config.toml`, described in [Configuration](Console-config). Themes are shared with canopy desktop; see [Themes](Themes). Press <kbd>⌃T</kbd> to change the theme from inside the app.

## Console or desktop?

They work on the same repositories and share settings and themes, so you can use both. Desktop is the friendlier one to start with; console is faster once your fingers know the keys, works over SSH, and has the extras: interactive rebase, bisect, blame, worktrees and the reflog.

## What is the license?

canopy is free and open source under the MIT license. The code is on [GitHub](https://github.com/shankar-sachin/canopy), and the licenses of everything it is built from are in THIRD-PARTY-LICENSES.txt.

## How do I report a bug?

[Open an issue](https://github.com/shankar-sachin/canopy/issues) with what you did, what you expected, the version, your terminal and your operating system. Pull requests are welcome; CONTRIBUTING.md has the rules.

## Related pages

- [A tour of canopy console](Console-tour)
- [Keyboard shortcuts](Console-keys)
- [Troubleshooting](Console-troubleshooting)
- [Configuration](Console-config)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/faq.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
