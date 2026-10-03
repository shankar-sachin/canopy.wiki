# Write good commits

> Small, focused commits with clear messages, and how to stage exactly the lines that belong together.

A commit saves a snapshot of what you have *staged*, together with a message saying why. This page covers writing the message, choosing exactly what goes in, and where to fix a commit you have just made.

If the words working tree, staging area and commit are new, read [Git in ten minutes](Git-basics) first.

## Writing a good message

- **Summary:** one short line, about 50 characters. Say what the change does: "Ignore case when counting words".
- **Description** (optional): why you did it, or what a reader might miss. canopy leaves the blank line between the two for you.
- Say *why*, not just *what*. "Fix crash on an empty file" beats "update main.rs".

> **Only commit related changes together.** If a summary needs the word "and", you probably have two commits. Staging single lines or hunks (below) is how you split them.

## In canopy console

1. Press <kbd>2</kbd> for the **Changes** tab. Move with <kbd>j</kbd> and <kbd>k</kbd>.
2. Press <kbd>space</kbd> on a file to stage or unstage it, or <kbd>a</kbd> to stage everything.
3. For part of a file, press <kbd>↵</kbd> to open its diff. Move to a line and press <kbd>space</kbd> to stage or unstage it. Press <kbd>v</kbd> to select a range first, or <kbd>↵</kbd> to stage the whole hunk. <kbd>n</kbd> and <kbd>N</kbd> jump between hunks, and <kbd>s</kbd> switches to a split view. <kbd>h</kbd> goes back to the list.
4. Press <kbd>c</kbd> to open the commit box. (<kbd>⌃S</kbd> opens it too, and submits it once it is open.)
5. Type a summary. A counter beside it shows the length: green up to 50, "keep it short" up to 72, then "too long for a summary". Press <kbd>tab</kbd> to move to the description.
6. Press <kbd>↵</kbd> on the summary (or <kbd>⌃S</kbd>) to commit. <kbd>esc</kbd> cancels without committing.

If nothing is staged, the box says "Nothing staged: all changes will be staged and committed (git add --all)." Otherwise it says it commits what is staged and leaves the rest in your working tree. With a clean tree, <kbd>c</kbd> says "Nothing to commit — working tree clean".

### Fixing the last commit

Press <kbd>A</kbd> on the Changes tab. The box rewrites the last commit with the message you give it and anything you have staged. See [Fix your last commit](Console-fix-last-commit) for the full walkthrough.

### Teach mode

Teach mode is on by default: the footer shows the git command behind each action, such as the `git commit` you just ran. Press <kbd>T</kbd> to hide or show it.

## What git runs

Staging and committing map to a few plain commands. Line and hunk staging builds a small patch and applies it to the index only, so your files are untouched.

```
$ git add -- src/main.rs
$ git add --all
$ git restore --staged -- src/main.rs
$ git apply --cached --unidiff-zero --whitespace=nowarn -
$ git commit -m "Ignore case when counting words"
$ git commit -m "Ignore case when counting words" --amend
```

## If something goes wrong

- **"Nothing to commit".** There are no changes, or you have not saved your files. Save in your editor and try again.
- **You committed too much or too little.** If you have not pushed, amend it ([Fix your last commit](Console-fix-last-commit)) or press <kbd>z</kbd> to undo it. Your changes stay in your files.
- **You committed a file that should be ignored.** See [Ignore files with .gitignore](Console-ignore-files).
- **Git says it does not know who you are.** Set `user.name` and `user.email` with `git config --global` (press <kbd>!</kbd> to run a git command from inside canopy), then commit again.
- **A commit is already pushed.** Do not rewrite it. Make a new commit that fixes it, or see [Undo a mistake](Console-undo).

## Related pages

- [Git in ten minutes](Git-basics)
- [Fix your last commit](Console-fix-last-commit)
- [Undo a mistake](Console-undo)
- [Ignore files with .gitignore](Console-ignore-files)
- [Tidy up commits before sharing](Console-clean-history)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/commits.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
