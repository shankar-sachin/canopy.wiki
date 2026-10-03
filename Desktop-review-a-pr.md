# Review a pull request

> Read a pull request, comment, and approve or ask for changes.

A pull request (PR) is a proposal to merge one branch into another, usually someone else's work into `main`. Reviewing it means reading what it does, leaving comments, and then approving it or asking for changes.

canopy desktop shows the pull requests waiting for you, lets you check a branch out to try it, and submits your review. It does not show the diff itself, so to read the changed lines use **View in GitHub**. You need GitHub connected first (see [Working with GitHub](Desktop-github-flow)).

## In canopy desktop

1. Open **Pull requests** in the sidebar, under GitHub. The tabs are **Open**, **Mine**, **To review** and **All**. Choose **To review** to see only the ones waiting for you. Drafts carry a "draft" label. On Home, the GitHub card also says how many pull requests are waiting for your review.
2. Click a pull request. The details show the title, who wants to merge which branch into which, the number of lines added and removed, the review decision, labels, the description, the checks ("Checks 3/3 passed", each with a **details** link), the reviews so far and the comments.
3. To read the changed code, click **View in GitHub**. To run it yourself, click **Check out**: canopy switches your working folder to that branch.
4. To just say something, click **Comment…**, type your text and click **Comment**.
5. To give your verdict, click **Review…**. In "Your review" pick **Approve**, **Request changes** or **Comment only**. Write your note in "Comment (needed unless approving)" and click **Submit review**.
6. To finish the pull request, click **Merge…** (see the choices below). To abandon it, click **Close…**.

![The Pull requests page with the list on the left and the details of pull request 12, Add top_words, on the right](https://shankar-sachin.github.io/canopy/assets/desktop/prs.png)

*The Pull requests page. The buttons under the title are View in GitHub, Check out, Comment…, Review…, Close… and Merge….*

![The Review dialog for pull request 12 with a choice of Approve, Request changes or Comment only, and a comment box](https://shankar-sachin.github.io/canopy/assets/desktop/review.png)

*The review dialog. Approving needs no comment; the other two do.*

### Merge choices

Merge… asks "Merge #N into main?" with a **How** choice and a box "Delete branch afterwards", which is ticked by default.

| Choice | What lands on the target branch |
| --- | --- |
| Squash and merge (one commit) | All the pull request's commits become one new commit. This is the default and keeps history tidy. |
| Create a merge commit | Every commit is kept, plus one commit that joins the two branches. |
| Rebase and merge | Every commit is kept and replayed on top of the target branch, with no join commit. |

> **Conflicts.** If the branch clashes with its target, **Merge…** shows a warning tooltip and a banner says "Conflicts with main. Check it out, merge main into it, resolve in Changes, then push." [Resolve a merge conflict](Desktop-conflicts) shows how.

> **Close is not delete.** Closing asks "Close #N without merging?" and says "You can reopen it on GitHub later." The branch itself stays.

## What git runs

canopy talks to GitHub through the `gh` command line tool, so these are the commands behind the buttons. `<n>` is the pull request number.

```
$ gh pr checkout <n>
$ gh pr comment <n> --body "..."
$ gh pr review <n> --approve
$ gh pr review <n> --request-changes --body "..."
$ gh pr merge <n> --squash --delete-branch
$ gh pr close <n>
```

Comment only uses `--comment`. Merge uses `--merge`, `--squash` or `--rebase` to match your choice, and `--delete-branch` only when its box is ticked.

## If something goes wrong

- **The page says "Log in to GitHub".** The GitHub CLI is installed but not signed in. Run `gh auth login` in a terminal, then reopen the page.
- **"Add a comment to explain what should change."** Request changes and Comment only need text. Only Approve can go without it.
- **Check out fails.** You have uncommitted changes that would be overwritten. Put them aside first (see [Put work aside with the stash](Desktop-stash)), then check out again. To go back to your own branch afterwards, use the Branches page.
- **Merge fails.** The branch has conflicts, a required check has not passed, or a required review is missing. Read the banner and the checks list first.
- **A check is red.** Click its **details** link, or see [Fix a failing CI run](Desktop-fix-ci).
- **You merged the wrong pull request.** A merge is a normal commit on the target branch. [Undo a mistake](Desktop-undo) shows how to take it back.
- **You closed one by accident.** Reopen it on GitHub, as the close dialog says.

## Related pages

- [Working with GitHub](Desktop-github-flow)
- [Fix a failing CI run](Desktop-fix-ci)
- [Resolve a merge conflict](Desktop-conflicts)
- [Branches, merging and rebasing](Desktop-branches)
- [Undo a mistake](Desktop-undo)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/desktop/review-a-pr.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
