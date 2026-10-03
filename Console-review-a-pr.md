# Review a pull request

> Read a pull request, comment, and approve or ask for changes.

A **pull request** (PR) is a proposal to merge one branch into another. Reviewing one means reading the changes, then telling the author to go ahead (approve), to change something (request changes), or just leaving a comment.

canopy console uses GitHub's command line, `gh`, so you need to be signed in with `gh auth login` first. Everything you do shows up on GitHub as you.

## In canopy console

1. Press <kbd>8</kbd> for Pull requests. Press <kbd>f</kbd> to cycle the list between open, mine, review requested and all.
2. Select a PR and press <kbd>D</kbd> to show its diff. Move with <kbd>j</kbd> and <kbd>k</kbd>. <kbd>D</kbd> again hides the diff.
3. To comment on a line, move to it in the diff and press <kbd>C</kbd>. Write the comment and press <kbd>⌃S</kbd>. If you press <kbd>C</kbd> on the list instead of the diff, it adds a general comment on the PR.
4. To test the code, press <kbd>space</kbd> on the PR to check out its branch. Commit or stash your own changes first.
5. Press <kbd>r</kbd> to review. Choose **Approve**, **Comment** or **Request changes**. Write your message and press <kbd>⌃S</kbd>. A message is required unless you approve. <kbd>esc</kbd> cancels.
6. Press <kbd>M</kbd> to merge and choose **Merge commit**, **Squash** or **Rebase**. If checks are failing, the menu title warns "! checks are failing".
7. Press <kbd>X</kbd> to close a PR without merging, <kbd>o</kbd> to open it in your browser, and <kbd>n</kbd> to start a new one.

> **The branch is deleted.** Merging from canopy console always deletes the PR's branch afterwards. The commits are still in the merged history.

### Which merge to pick

| Choice | What ends up on the main branch |
| --- | --- |
| Squash | One new commit holding all the PR's changes. Keeps history short. |
| Merge commit | All the PR's commits, plus a merge commit joining them. |
| Rebase | All the PR's commits, replayed one by one on top of the main branch. No merge commit. |

A merge happens on GitHub, so canopy's own undo (<kbd>z</kbd>) does not reverse it. If it was a mistake, use the Revert button on the merged PR on GitHub, or see [Undo a mistake](Console-undo).

## What git runs

Pull requests are GitHub's, so canopy runs `gh`. `<n>` is the PR number.

```
$ gh pr checkout <n>
$ gh pr diff <n> --color never
$ gh pr comment <n> --body "..."
$ gh pr review <n> --approve
$ gh pr review <n> --request-changes --body "..."
$ gh pr review <n> --comment --body "..."
$ gh pr merge <n> --squash --delete-branch
$ gh pr merge <n> --merge --delete-branch
$ gh pr merge <n> --rebase --delete-branch
```

A line comment goes through `gh api` to the pull request's comments endpoint, with the file, the line and which side of the diff it is on.

## If something goes wrong

- **Nothing loads, or a `gh` error appears.** Run `gh auth status` in a terminal. If you are not signed in, run `gh auth login`.
- **"Line comments work on a pull request's diff".** You pressed <kbd>C</kbd> outside the diff view. Press <kbd>D</kbd> on the PR first, then move to a line.
- **"a review needs a message".** Request changes and Comment reviews need text. Only Approve can go without.
- **Merge is refused.** The branch may be out of date, in conflict, or protected by rules that need approvals or passing checks. Fix that on GitHub or in the branch, see [Resolve a merge conflict](Console-conflicts), then merge again.
- **Check out fails because of your local changes.** Commit or stash them first, see [Put work aside with the stash](Console-stash).
- **Checks are red.** See [Fix a failing CI run](Console-fix-ci).

## Related pages

- [Working with GitHub](Console-github-flow)
- [Fix a failing CI run](Console-fix-ci)
- [Resolve a merge conflict](Console-conflicts)
- [Undo a mistake](Console-undo)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/review-a-pr.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
