# Syntax highlighting and live refresh

> How canopy console colors code in diffs and notices changes as you make them, and how to turn either off.

Two things make canopy console feel alive. **Syntax highlighting** colors the code in a diff, so keywords, strings and comments stand out from the plus and minus lines. **Live refresh** means that when you save a file in your editor, or run `git` in another terminal, canopy notices straight away instead of waiting for you to press <kbd>⌃R</kbd>.

## Syntax highlighting

In a diff, canopy colors the code by language: keywords, strings, comments, numbers, constants, function and type names, and (in HTML and XML) tags and attributes. The colors come from your theme, so they change when you change the theme with <kbd>⌃T</kbd> (see [themes](Themes)). The red and green background that marks removed and added lines stays, so you can still tell what changed.

A diff shows two versions of a file at once, so canopy reads the old side (unchanged and removed lines) and the new side (unchanged and added lines) separately. That keeps a multi-line string or comment colored correctly on both sides, even when only part of it changed.

### Which files

canopy picks the language from the file's extension, then from its name (a `Makefile` has no extension). It knows the common ones, for example Rust, Python, JavaScript, Go and Makefile. If it doesn't recognize the language, the diff is shown in plain text. Nothing is broken; there's just nothing to color.

Two limits keep it quick. A line longer than 2,000 characters (minified code, data) is left plain, and so is a change of more than 5,000 lines in one block (a generated file, a lock file). Binary files are never colored.

### Turning it off

Highlighting is on by default. To turn it off, set `syntax = false` in `~/.canopy/config.toml`. See [configuration](Console-config) for the file and every other setting.

## Live refresh

canopy watches the repository's folder. When something changes, it waits a quarter of a second for things to settle (saving a file or making a commit touches several files at once), then refreshes what's on screen. Your changed files, branch and counts update by themselves.

### What counts as a change

- Files in your working folder that git doesn't ignore. Saving a file in your editor counts. Build output and `node_modules`, which your `.gitignore` lists (see [ignore files](Console-ignore-files)), don't, so a build running in the background won't make canopy flicker.
- Git's own state: a new commit, a switched branch, a tag, the staging area, or a merge or rebase starting or finishing. Git's internal bookkeeping (its object store, logs and lock files) is filtered out.

So you can stage in canopy, commit from another terminal, edit in your editor, and all three stay in step.

### Settings

`watch = true` in `config.toml` is the default. With `watch = false`, canopy doesn't watch the folder. It still checks the status every 3 seconds, and you can refresh by hand at any time with <kbd>⌃R</kbd>.

## If something goes wrong

- **A file has no colors.** canopy doesn't recognize its language, the line is very long, or the change is very large (see above). The diff is still correct.
- **Colors look wrong or washed out.** That's your terminal's color support, not highlighting: see [troubleshooting](Console-troubleshooting).
- **A change didn't show up right away.** Press <kbd>⌃R</kbd> to refresh. If it keeps happening, [open an issue](https://github.com/shankar-sachin/canopy/issues) with your operating system, your terminal and where the repository lives.

## Related pages

- [Configuration](Console-config)
- [Themes](Themes)
- [A tour of canopy console](Console-tour)
- [Troubleshooting](Console-troubleshooting)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/highlighting.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
