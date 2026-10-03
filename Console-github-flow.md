# Working with GitHub

> Connect canopy console to GitHub, then handle pull requests, CI runs and notifications without opening a browser.

canopy console talks to GitHub through the [GitHub CLI](https://cli.github.com) (`gh`). Once you are logged in, pull requests, issues, CI runs, releases and notifications each get a tab, and you never need a browser for the everyday loop.

This page covers the whole loop: connect, open a pull request, check CI, merge. For the details of reviewing and CI, see the two recipes it links to.

## Connect to GitHub

Run `gh auth login` once in any terminal and follow the prompts. canopy checks with `gh auth status`; if you are not logged in, the GitHub tabs tell you so. Nothing else is stored by canopy. If the folder is not on GitHub yet, see [Start a new repository](Console-new-repo).

## In canopy console

1. **Push your branch.** Press <kbd>P</kbd>. A pull request needs a branch that is not the default branch and that has an upstream; otherwise canopy says "Push this branch first (P), then open the pull request".
2. **Open the PR.** Press <kbd>8</kbd> for the **PRs** tab, then <kbd>n</kbd>. The form is headed "New pull request: your-branch → base". Fill in the title and description, then submit.
3. **Watch CI.** Press <kbd>0</kbd> for **Actions**. Runs show as passing, failing or in progress. <kbd>f</kbd> filters them.
4. **If a run failed:** select it and press <kbd>e</kbd> for details or <kbd>L</kbd> for the full log. <kbd>R</kbd> re-runs only the failed jobs. <kbd>A</kbd> asks your AI assistant to fix it. See [Fix a failing CI run](Console-fix-ci).
5. **Review.** On the PRs tab, <kbd>f</kbd> cycles the filter, <kbd>↵</kbd> opens a PR and <kbd>D</kbd> toggles its diff. <kbd>r</kbd> opens the review menu: <kbd>a</kbd> approve, <kbd>c</kbd> comment, <kbd>x</kbd> request changes. <kbd>C</kbd> adds a plain comment. <kbd>space</kbd> checks the PR's branch out locally. See [Review a pull request](Console-review-a-pr).
6. **Merge.** Press <kbd>M</kbd>: <kbd>m</kbd> merge commit, <kbd>s</kbd> squash, <kbd>r</kbd> rebase. If checks are failing, the menu title says "! checks are failing". Then press <kbd>p</kbd> on your default branch to bring the merge down.

<kbd>o</kbd> opens the selected PR, issue or run in your browser if you want the full page.

## Issues, releases and notifications

- **Issues** (<kbd>9</kbd>): <kbd>n</kbd> opens a new one, <kbd>C</kbd> comments, <kbd>X</kbd> closes or reopens.
- **Releases:** on the Actions tab, <kbd>]</kbd> switches to Releases, where <kbd>n</kbd> writes a new one. See [Tag a version and publish a release](Console-tags-releases).
- **Notifications** (<kbd>⌥N</kbd>): <kbd>↵</kbd> opens one in the browser, <kbd>m</kbd> marks it read, <kbd>M</kbd> marks all read, <kbd>u</kbd> switches between unread and all.

Every key for these tabs is in [Keyboard shortcuts](Console-keys).

## What runs underneath

Each action is one `gh` command; canopy only fills in the details.

```
$ gh auth status
$ gh pr list
$ gh pr create --title "Add word counter" --body "..." --base main
$ gh pr checkout 42
$ gh pr review 42 --approve
$ gh pr merge 42 --squash --delete-branch
$ gh issue create --title "Crash on empty file"
$ gh run list
$ gh run rerun 123456 --failed
$ gh release create v1.2.0
```

## If something goes wrong

- **The GitHub tabs say you are not logged in.** Run `gh auth login` in a terminal, then press <kbd>⌃R</kbd> to refresh.
- **"gh" is not found.** The GitHub CLI is not installed. Install it from cli.github.com, then reopen canopy.
- **You cannot open a PR.** You are on the default branch, or the branch has no upstream. Make a branch ([Branches, merging and rebasing](Console-branches)) and push it with <kbd>P</kbd>.
- **Push is denied.** Your GitHub account lacks write access to that repository. Fork it, or ask the owner.
- **You merged the wrong way.** A merge on GitHub cannot be undone from canopy. Revert the merge commit with a new commit, or see [Undo a mistake](Console-undo).
- **The PR list is empty but you expect one.** Press <kbd>f</kbd> to change the filter: it may be showing only one kind.

## Related pages

- [Review a pull request](Console-review-a-pr)
- [Fix a failing CI run](Console-fix-ci)
- [Sync with a remote](Console-syncing)
- [Tag a version and publish a release](Console-tags-releases)
- [Start a new repository](Console-new-repo)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/github-flow.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
