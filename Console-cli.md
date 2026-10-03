# Command line

> The canopy command's flags, arguments and environment variables.

You start canopy console by typing `canopy` in a terminal. Most of the time that's all you need: run it inside a repository and it opens that repository. The options below help when you want a different folder, theme or setup.

## Usage

```
$ canopy [OPTIONS] [PATH]
```

|  |  |
| --- | --- |
| `PATH` | The repository to open. Defaults to the current folder. If the folder isn't a repository yet, canopy offers to [create one](Console-new-repo). |
| `-w`, `--workspace DIR` | Start on the Workspace tab, scanning `DIR` for repositories. |
| `-t`, `--theme THEME` | Use a theme for this run only: `canopy`, `catppuccin`, `gruvbox`, `nord`, `light`, or [one of yours](Themes#your-own-themes). |
| `-V`, `--version` | Print the version. |
| `-h`, `--help` | Print help. |

## Options that print something and exit

These don't open the app. They print to the terminal, so you can save the output to a file with `>`.

|  |  |
| --- | --- |
| `--list-themes` | List the built-in themes and your own, then exit. |
| `--export-theme THEME` | Print a theme as JSON, to start your own from. |
| `--export-settings` | Print the settings canopy desktop shares (theme, editor, AI assistant, teach mode) as JSON. |
| `--import-settings FILE` | Apply a settings file from `--export-settings` or canopy desktop to your config, then exit. Only those settings change. |
| `--config-path` | Print where canopy reads its config. |
| `--example-config` | Print a starter config. See [configuration](Console-config). |

### Examples

```
$ canopy ~/code/my-project        # open a repository from anywhere
$ canopy -w ~/code                 # pick from every repository under ~/code
$ canopy -t nord                  # try a theme for this run
$ canopy --example-config > ~/.canopy/config.toml
```

> **Careful with that last one.** It overwrites an existing config file. Run `canopy --config-path` first to see where the file is, and only use it when you don't have one yet.

## Environment variables

|  |  |
| --- | --- |
| `CANOPY_CONFIG` | Read the config from this file instead of the default location. |
| `CANOPY_HOME` | Use this folder instead of `~/.canopy` for the config, your themes and canopy desktop's shared settings. |
| `CANOPY_GH` | Path to the GitHub CLI. Same as `gh_program` in the config, which wins if both are set. |
| `VISUAL`, `EDITOR` | The editor <kbd>e</kbd> opens files in, for example `code --wait`, when `editor` isn't set in the config. Without either, canopy uses `vi` (Notepad on Windows). |

## If something goes wrong

- **Nothing opens, and canopy just prints a line about itself.** canopy only draws its screens when it's running in a real terminal. Started from a script or a pipe, it prints its version and how to run it, then exits. Run `canopy` directly in a terminal window.
- **"git was not found on your PATH".** canopy runs the real git, so install it and open a new terminal. See [troubleshooting](Console-troubleshooting).
- **"is not a folder".** The `PATH` you gave doesn't exist, or is a file. Check the spelling.
- **"No theme called ...; using canopy".** The name in `-t` or your config doesn't match a theme. `canopy --list-themes` shows every name canopy found. A theme file with a mistake in it is skipped.

## Related pages

- [Configuration](Console-config)
- [Themes](Themes)
- [Start a new repository](Console-new-repo)
- [Troubleshooting](Console-troubleshooting)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/cli.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
