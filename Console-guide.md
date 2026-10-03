# The canopy console guide

> Everything in canopy console, page by page: guides for the daily loop, recipes for everyday fixes and power tools, and reference for keys and config.

The keyboard-driven half of canopy runs in your terminal. It shows your repository as ten tabs and puts the git command behind every action in the footer, so you learn as you go. This guide covers everything canopy console can do.

New to git? Read [Git in ten minutes](Git-basics) first, then [the tour](Console-tour) and [your daily workflow](Console-daily-workflow). Already comfortable with git? Jump to a recipe, or look up a key on [Keyboard shortcuts](Console-keys).

## How this guide is organised

- **Start here** is a tour of every screen and the key that opens it.
- **Guides** follow the day-to-day loop: commit, branch, sync, and work with GitHub.
- **Recipes** fix one problem each: undo a mistake, resolve a conflict, find a bug, and so on. Every guide and recipe has the same parts: the steps with their keys, the git commands that run, what to do if something goes wrong, and related pages.
- **Reference** lists every key, every config option and every command-line flag, with troubleshooting and a FAQ.

> **Prefer clicking?** The same recipes, with buttons and screenshots, are in [the canopy desktop guide](Desktop-guide).

## Start here

- [A tour of canopy console](Console-tour): Home, Changes, Log, Refs, Stash, Repos, Reflog, PRs, Issues and CI, one at a time.

## Guides

- [Your daily workflow](Console-daily-workflow): Pull, branch, edit, stage, commit, push, open a PR: the loop you'll do every day.
- [Write good commits](Console-commits): Small commits, clear messages, and staging just the lines that belong together.
- [Branches, merging and rebasing](Console-branches): Why branches, how merging and rebasing differ, and what to do when they collide.
- [Sync with a remote](Console-syncing): Fetch, pull and push; ahead and behind; a diverged branch; force-with-lease.
- [Working with GitHub](Console-github-flow): Connect GitHub, then pull requests, CI and notifications.

## Recipes

- [Fix your last commit](Console-fix-last-commit): Typo in the message, a forgotten file, or a fix for an older commit.
- [Undo a mistake](Console-undo): Undo a commit, a reset, a merge or a checkout, and get back "lost" work.
- [Resolve a merge conflict](Console-conflicts): Pick a side (or both) for each conflict, then finish the merge or rebase.
- [Put work aside with the stash](Console-stash): Save half-done work, switch tasks, and bring it back later.
- [Ignore files with .gitignore](Console-ignore-files): Keep build output, secrets and clutter out of git.
- [Tidy up commits before sharing](Console-clean-history): Squash, reorder, reword or drop commits with a visual interactive rebase.
- [Find the commit that broke something](Console-find-a-bug): Bisect to the breaking commit, then blame and file history to understand it.
- [Work on two branches at once](Console-two-branches): Check out a second branch in its own folder with worktrees.
- [Tag a version and publish a release](Console-tags-releases): Tag a commit, push the tag, and publish a GitHub release.
- [Review a pull request](Console-review-a-pr): Read the diff, comment, then approve or request changes.
- [Fix a failing CI run](Console-fix-ci): Find why CI failed, fix it, push, and re-run.
- [Start a new repository](Console-new-repo): Set up a folder, then connect GitHub over HTTPS or SSH.

## Reference

- [Keyboard shortcuts](Console-keys): Every key, by screen.
- [Configuration](Console-config): Every setting in config.toml, with its default.
- [Command line](Console-cli): Flags, arguments and environment variables.
- [Syntax highlighting and live refresh](Console-highlighting): Colored diffs and instant updates, and the settings.
- [Troubleshooting](Console-troubleshooting): Fixes for the problems people actually hit.
- [FAQ](Console-faq): Short answers to common questions.

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/index.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
