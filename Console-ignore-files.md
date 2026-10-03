# Ignore files with .gitignore

> Keep build output, secrets and editor clutter out of git, and stop tracking a file you committed by mistake.

Some files should never be in git: build output, downloaded packages such as `node_modules`, secrets like `.env`, and clutter your computer makes (`.DS_Store`). A file named `.gitignore` at the top of your project lists what git should leave alone. Ignored files stop showing up in your changes and can't be staged by accident.

Ignoring only works for files git is not tracking yet. If you already committed a file, ignoring it is not enough: see [Stop tracking a file you already committed](#stop-tracking-a-file-you-already-committed).

## In canopy console

1. Open Changes (<kbd>2</kbd>) and select the file you want git to leave alone.
2. Press <kbd>i</kbd>. canopy adds the file's path to the `.gitignore` in the top folder of the repository (creating it if needed) and shows *Ignored …*.
3. The file drops out of the list and `.gitignore` appears as a change. Stage and commit it (<kbd>space</kbd>, then <kbd>c</kbd>) so your teammates get the same list.

<kbd>i</kbd> adds one exact path (for example `/build/output.log`). To ignore a whole kind of file, such as every `*.log`, edit `.gitignore` yourself: select it on Changes and press <kbd>e</kbd>, or use any editor, with the patterns below.

A new repository can also start with a ready-made list (Rust, Node, Python or macOS); the setup asks which. See [Start a new repository](Console-new-repo).

## What git runs

Adding to `.gitignore` is a text edit, not a git command. <kbd>i</kbd> appends the path to the file, and the command log records it like this:

```
$ echo '/path/to/file' >> .gitignore
```

Git reads `.gitignore` on its own the next time it looks at your files.

## Patterns you'll use

| Line | Ignores |
| --- | --- |
| `.env` | Any file called `.env`, in any folder |
| `/target` | Only `target` at the top of the project (a leading `/` means "from the top") |
| `node_modules/` | Any folder called `node_modules` (a trailing `/` means folder) |
| `*.log` | Every file ending in `.log` |
| `!keep.log` | An exception: don't ignore this one |
| `# a note` | A comment |

## Stop tracking a file you already committed

If a file was committed before you ignored it, git keeps tracking it, and `.gitignore` has no effect on it. To make git forget the file without deleting it from your disk:

1. Add the file to `.gitignore` as above.
2. Press <kbd>!</kbd> to open the git command box and run `rm --cached path/to/file` (use `rm -r --cached folder` for a folder). canopy adds `git` in front for you.
3. The deletion shows up on Changes as a staged change. Commit it. From then on the file stays on your disk but out of git.

> **Secrets stay in history.** This stops tracking the file from now on, but earlier commits still contain it. If it held a password or a key, treat that secret as leaked and change it.

## Ignore files on every project

For clutter that comes from your own computer and editor, rather than the project, a global ignore file saves editing every repository. Run this once, in <kbd>!</kbd> or any terminal:

```
$ git config --global core.excludesFile ~/.gitignore_global
```

Then list patterns such as `.DS_Store` in `~/.gitignore_global`. This is plain git, not something canopy sets up for you.

## If something goes wrong

- **The file still shows up after you ignored it.** It is already tracked. Follow [Stop tracking a file you already committed](#stop-tracking-a-file-you-already-committed).
- **A pattern ignores too much.** Make it more specific (start with `/` to anchor it at the top of the project) or add an exception with `!`. Then look at Changes to see what came back.
- **You need to commit an ignored file once.** canopy console can't stage an ignored file. Remove or narrow its pattern first, or run `add -f file` in the <kbd>!</kbd> box.
- **You pressed <kbd>i</kbd> on the wrong file.** <kbd>z</kbd> does not cover edits to `.gitignore`. Select `.gitignore` on Changes, press <kbd>e</kbd> to open it, and delete the last line.

## Related pages

- [Start a new repository](Console-new-repo)
- [Write good commits](Console-commits)
- [Undo a mistake](Console-undo)
- [Troubleshooting](Console-troubleshooting)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/ignore-files.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
