# Troubleshooting

> Fixes for the problems people run into with canopy console.

Fixes for the problems people actually run into with canopy console. If yours isn't here, the last section says how to report it.

## Starting canopy

### "No repository open"

You started `canopy` outside a git repository, or with `-w`. Go to the Workspace screen (<kbd>6</kbd>) and press <kbd>↵</kbd> on a repository, or `cd` into one and run `canopy` again. In a folder that isn't a repository, canopy offers to create one. `canopy -w ~/code` starts on the Workspace screen for the repositories under a folder. If the Workspace is empty, set `workspace_dirs` in [config.toml](Console-config).

### "Config error, using defaults"

The config file has a typo. The message names the problem. `canopy --example-config` prints a valid starting point, and `canopy --config-path` prints where the file lives; see [configuration](Console-config).

### "git" isn't found

canopy runs the real git, so it has to be installed and on your `PATH`. Install it from [git-scm.com](https://git-scm.com) (on Windows, `winget install --id Git.Git -e`), then start canopy again.

### Windows: "canopy" isn't recognized

The folder with `canopy.exe` isn't on your `PATH`, or the terminal was opened before you added it. Follow [the Windows steps](https://shankar-sachin.github.io/canopy/get-started.html#windows), then open a new terminal.

## GitHub screens

### The GitHub screens say gh isn't installed or logged in

canopy uses the GitHub CLI (`gh`) with your own login. Install it and log in, then reopen canopy: `brew install gh` and `gh auth login` (on Windows, `winget install --id GitHub.cli -e`, or see [cli.github.com](https://cli.github.com)). If `gh` lives somewhere unusual, set `gh_program` in [config.toml](Console-config). The git screens work without it.

## Keys and display

### Option shortcuts don't work

canopy understands both terminals that send Option as Alt/Meta and macOS Terminal's default, where Option types a special character on a US keyboard layout. With other keyboard layouts, turn on **Use Option as Meta key** (Terminal → Settings → Profiles → Keyboard) or the equivalent in iTerm2 (Profiles → Keys → Left Option key: Esc+). Every key is listed on [the keys page](Console-keys), and each has a plain-letter version that needs no Option.

### Borders or symbols look misaligned

canopy only draws characters that are one column wide in standard monospace fonts. If lines still don't meet, your terminal font may be missing box-drawing characters: try SF Mono, Menlo, JetBrains Mono or Fira Code. In iTerm2, turn off **Treat ambiguous-width characters as double width**.

### Colors look wrong or washed out

canopy uses 24-bit ("true") color. Some terminals, including older versions of macOS Terminal, don't support it and approximate the colors; iTerm2, kitty, WezTerm, Ghostty and Alacritty do support it. Trying another theme with <kbd>⌃T</kbd> can help too. Diff colors come from the same theme; you can turn them off with `syntax = false` (see [syntax highlighting](Console-highlighting)).

### Windows: odd characters or colors

Use **Windows Terminal**: the old console window (conhost) has limited color and character support. A font like Cascadia Mono (the default) shows every character canopy uses.

### A change I made elsewhere isn't showing

canopy usually notices right away (see [live refresh](Console-highlighting)). If it doesn't, press <kbd>⌃R</kbd>. If `watch` is `false` in your config, canopy only checks every 3 seconds.

## Git problems

### Push was rejected, or "your branch has diverged"

Someone pushed to the branch before you. Pull first with <kbd>p</kbd>. If your branch has diverged (you and the remote each have new commits), pushing with <kbd>P</kbd> asks what to do: **Pull with rebase**, **Pull with merge**, or **Force push (with lease)**. Force push replaces the remote branch with yours, so use it only on a branch nobody else uses; `--force-with-lease` stops if someone pushed since your last fetch. See [sync with a remote](Console-syncing).

### A merge, rebase or pull stopped with conflicts

That's normal: two changes touched the same lines and git wants you to choose. canopy lists the conflicted files and shows what to do next. See [resolve a merge conflict](Console-conflicts). To give up instead, abort the merge or rebase; that puts things back as they were before it started.

### I did something I didn't mean to

Press <kbd>z</kbd> to undo the last action, or see [undo a mistake](Console-undo). The exception is edits you discarded or lost to a hard reset: git never saved those.

## Something else

[Open an issue](https://github.com/shankar-sachin/canopy/issues) with what you did, what you expected, your canopy version (`canopy --version`), your operating system and which terminal you use.

## Related pages

- [FAQ](Console-faq)
- [Undo a mistake](Console-undo)
- [Configuration](Console-config)
- [Keyboard shortcuts](Console-keys)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/troubleshooting.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
