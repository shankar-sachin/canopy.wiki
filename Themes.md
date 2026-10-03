# Themes

> The built-in themes, how to switch in each app, and how to make your own.

canopy desktop and canopy console share their themes: the same built-in five, and the same folder for your own. Pick one in either app, or make one and use it in both.

## Switching theme

### In canopy desktop

Open Settings (the gear at the bottom of the sidebar, <kbd>⌘,</kbd> or Ctrl+, on Windows and Linux), choose **Appearance**, and click a theme's card. **Auto** follows your computer's light or dark setting. The change applies at once and is saved.

### In canopy console

Press <kbd>⌃T</kbd> to cycle through the themes (built-in and your own). To make one stick, set `theme = "nord"` in [config.toml](Console-config), or start with `canopy --theme nord` for a single run. `canopy --list-themes` lists everything canopy found.

## The built-in themes

Five come with canopy: canopy (dark), catppuccin, gruvbox, nord and light. The samples below use the colors canopy console draws with; canopy desktop uses the same colors.

## canopy

`#101612` background · `#d6e2d6` text · `#7ac878` accent · `#e6be6e` highlight · `#7ac878` added · `#e86e64` removed · `#e6be6e` modified · `#a096e6` commit · `#6ec8c8` branch · `#78a0e6` remote

## catppuccin

`#1e1e2e` background · `#cdd6f4` text · `#cba6f7` accent · `#89b4fa` highlight · `#a6e3a1` added · `#f38ba8` removed · `#f9e2af` modified · `#b4befe` commit · `#94e2d5` branch · `#89b4fa` remote

## gruvbox

`#282828` background · `#ebdbb2` text · `#fabd2f` accent · `#83a598` highlight · `#b8bb26` added · `#fb4934` removed · `#fabd2f` modified · `#d3869b` commit · `#8ec07c` branch · `#83a598` remote

## nord

`#2e3440` background · `#d8dee9` text · `#88c0d0` accent · `#b48ead` highlight · `#a3be8c` added · `#bf616a` removed · `#ebcb8b` modified · `#b48ead` commit · `#8fbcbb` branch · `#81a1c1` remote

## light

`#fafaf6` background · `#282c28` text · `#2e8c46` accent · `#b06e14` highlight · `#288c3c` added · `#c83232` removed · `#b06e14` modified · `#6450be` commit · `#14828c` branch · `#285ab4` remote

## Your own themes

A theme is a small JSON file in `~/.canopy/themes/` (on Windows, `%USERPROFILE%\.canopy\themes`). Both apps read that folder, so a theme made in one shows up in the other.

Start from a built-in one:

```
mkdir -p ~/.canopy/themes
canopy --export-theme nord > ~/.canopy/themes/ocean.json
```

Then change its name and any colors you like. Colors you leave out come from `base`:

```
{
  "name": "Ocean",
  "base": "nord",
  "colors": {
    "bg": "#0f1b2a",
    "accent": "#4fc1e9",
    "selection_bg": "#1d3350"
  }
}
```

Use it with `theme = "Ocean"` in the config or `canopy -t Ocean`; <kbd>⌃T</kbd> cycles through your themes too. A file with a mistake in it is skipped with a note.

| Color | Used for |
| --- | --- |
| `bg`, `fg`, `muted` | Background, text, and quieter text (times, hints) |
| `border`, `border_focus` | Panel borders, and the focused panel's border |
| `accent`, `accent_alt` | Titles and highlights, and a second highlight |
| `selection_bg` | The selected row |
| `added`, `removed`, `modified`, `conflict` | File states and diff lines |
| `added_bg`, `removed_bg` | Behind added and removed diff lines |
| `hash`, `branch`, `remote`, `tag` | Commit ids, branches, remotes, tags |
| `warn`, `error` | Warnings and errors |

### With the theme editor in canopy desktop

In Settings → Appearance, **Customize…** opens an editor: a name, and a color picker plus hex box for each color. The app changes as you pick, and **Save theme** stores only the colors that differ from the theme you started from. Themes you made appear under **Your themes**, with **Edit…**, **Edit JSON**, **Export…**, **Import…** and **Delete**. Saved themes go in the same folder, so canopy console can use them straight away. See [the desktop Settings page](Desktop-settings).

### Moving settings between the apps

canopy console is set up in `config.toml`; canopy desktop has its own Settings page. They can swap the settings they share (theme, text editor, AI assistant, showing git commands) as one JSON file:

```
canopy --export-settings > my-canopy.json   # theme, editor, ai, teach_mode
canopy --import-settings my-canopy.json     # updates config.toml (and saves the theme)
```

In canopy desktop, Settings → General has **Import from canopy console** and **Send to canopy console**, which do the same through `config.toml` directly, and **Export…** / **Import…** for the file. Importing only changes those keys; your comments and the rest of the config stay as they are.

canopy console uses 24-bit color. If colors look wrong, your terminal may not support it; see [its troubleshooting page](Console-troubleshooting#colors-look-wrong-or-washed-out).

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/themes.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
