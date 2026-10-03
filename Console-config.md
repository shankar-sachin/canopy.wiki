# Configuration

> Every setting in canopy console's config.toml, with its default.

canopy console reads one file, `config.toml`. Every setting is optional: leave a line out and you get the default. You never have to create the file by hand, because canopy writes a starter one the first time it runs.

## Where the file is

The file is `~/.canopy/config.toml`. On Windows it is `%USERPROFILE%\.canopy\config.toml`. Two things change that:

- `CANOPY_HOME` points canopy at a different folder instead of `~/.canopy`. The config, your themes and the settings canopy desktop shares all live there.
- `CANOPY_CONFIG` points at one specific file, and wins over the folder.

Not sure which file canopy is reading? `canopy --config-path` prints it, and `canopy --example-config` prints a starter file you can save there. Before 1.0.7 the folder was `$XDG_CONFIG_HOME/canopy` (usually `~/.config/canopy`); canopy copies it to `~/.canopy` the first time it runs and leaves the old one alone.

> **Typos.** If the file can't be read, canopy starts with the defaults and shows "Config error, using defaults" with the line that's wrong. Fix the line and restart. See [troubleshooting](Console-troubleshooting).

## Every setting

### Look and feel

|  |  |  |
| --- | --- | --- |
| `theme` | `"canopy"` | Color theme: `canopy`, `catppuccin`, `gruvbox`, `nord`, `light`, or the name of [your own theme](Themes#your-own-themes). <kbd>⌃T</kbd> cycles themes while canopy runs. See [Themes](Themes). |
| `compact` | `false` | Tighter layout: less padding and no gaps between panels. |
| `splash` | `true` | Play the short tree animation when canopy starts. Any key skips it. |
| `nerd_font` | `false` | Use Nerd Font icons. Only turn this on if your terminal font has them. |
| `mac_key_symbols` | macOS: `true`, otherwise `false` | Show modifier keys as `⌃ ⌥ ⇧` instead of `ctrl-` and `alt-`. |

### Behavior

|  |  |  |
| --- | --- | --- |
| `teach_mode` | `true` | Show the git command behind each action in the footer. <kbd>T</kbd> toggles it while canopy runs. |
| `confirm_destructive` | `true` | Ask before discarding changes, hard resets, force deletes and similar. |
| `watch` | `true` | Refresh the moment a file or git changes (an editor saving, git in another terminal). With `false`, canopy checks every few seconds instead. See [syntax highlighting and live refresh](Console-highlighting). |
| `syntax` | `true` | Color code in diffs by language: keywords, strings, comments, numbers, function and type names, in your theme's colors. |
| `log_page_size` | `300` | How many commits History loads at a time. More load as you scroll. |

### Editor, AI and GitHub

|  |  |  |
| --- | --- | --- |
| `editor` | unset | The editor <kbd>e</kbd> opens files in, for example `"code --wait"`, `"nvim"` or `"zed --wait"`. Unset means `$VISUAL`, then `$EDITOR`, then `vi` (Notepad on Windows). |
| `ai` | `"auto"` | What **Fix with AI** (<kbd>A</kbd> on a failed run in Actions) opens: `auto` (the first of Claude Code or Codex that's installed), `claude`, `codex`, `off`, or your own command line with `{prompt}` where the prompt goes, such as `"my-ai {prompt}"`. |
| `ai_open` | `"tab"` | Where it opens: `tab` (a new tab in tmux, Windows Terminal, iTerm, kitty or WezTerm; a new window in other terminals), `window`, or `here` (canopy steps aside until it exits). |
| `gh_program` | unset | Path to the GitHub CLI, if it isn't `gh` on your `PATH`. The `CANOPY_GH` environment variable does the same. |

### Workspace

|  |  |  |
| --- | --- | --- |
| `workspace_dirs` | `[]` | Folders the Workspace tab scans for repositories, for example `["~/code"]`. Empty means the folder above the repository you opened. |
| `workspace_depth` | `3` | How many folders deep to look. Folders named `node_modules`, `target`, `vendor`, `dist`, `build` and `Library` are skipped. |

### Keys and commands

|  |  |  |
| --- | --- | --- |
| `[keys]` | empty | Remap actions to different keys. See [Remapping keys](#remapping-keys). |
| `[[custom_commands]]` | none | Run your own commands from a key. See [Custom commands](#custom-commands). |

## Remapping keys

Under `[keys]`, map an action's name to a key, or to a list of keys. The names are in the last column of the [generated key list](https://shankar-sachin.github.io/canopy/keys.html), and the command palette (<kbd>:</kbd>) finds actions by name too.

```
[keys]
toggle_stage = "s"
commit = ["c", "ctrl-s"]
push = "alt-p"
```

A key is a character (`x`, `X`, `?`) or one of these names: `space`, `enter`, `esc`, `tab`, `backtab`, `backspace`, `delete`, `up`, `down`, `left`, `right`, `pageup`, `pagedown`, `home`, `end`, `f1` to `f12`. Put `ctrl-` in front, or `alt-`, or `ctrl-alt-` for both (in that order).

A key you assign is taken away from whatever used it before. If that leaves an action with no key at all, canopy warns you when it starts, so you can give that action a new one. An action name or key canopy doesn't know gets a warning too, and is ignored.

## Custom commands

A custom command runs a shell command from one key press:

```
[[custom_commands]]
key = "X"
cmd = "git push --force-with-lease"
description = "force push (safely)"
confirm = true
```

- `key` is a single character. It is checked before the built-in keys, so it also replaces a built-in key of the same name.
- `cmd` runs in the repository's root: with `sh -c` on macOS and Linux, and `cmd /C` on Windows.
- `description` is the label shown while it runs and in the command palette and help.
- `confirm` (default `false`) asks first, showing the command.

When the command finishes, canopy refreshes, and shows anything it printed. If it fails, you see its error output. Add more `[[custom_commands]]` blocks for more commands.

## Related pages

- [Keyboard shortcuts](Console-keys)
- [Command line](Console-cli)
- [Themes](Themes)
- [Syntax highlighting and live refresh](Console-highlighting)
- [Troubleshooting](Console-troubleshooting)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/config.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
