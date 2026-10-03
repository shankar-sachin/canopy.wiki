# Keyboard shortcuts

> Every key in canopy console, by screen, generated from the app.

Every key canopy console understands, one table per screen. The tables are generated from canopy's own key tables, so they always match the app. Keys on a screen take priority over the "Everywhere" keys. Press <kbd>?</kbd> in the app for help, and <kbd>:</kbd> to open the command palette.

The last column is the action's name. Use it to remap a key in the `[keys]` table of your config: see [remapping keys](Console-config#remapping-keys).

> **Keys are shown the Mac way:** ⌃ is Control, ⌥ is Option (Alt on other keyboards), ⇧ is Shift. Option shortcuts work in any terminal, including macOS Terminal's default setup where Option types special characters. <kbd>⌃Q</kbd> and <kbd>⌥Q</kbd> quit from anywhere, even inside a dialog. In canopy itself, Linux shows `ctrl-q` / `alt-q` instead; set `mac_key_symbols` in the config to choose.

## Everywhere

|  |  |  |
| --- | --- | --- |
| <kbd>?</kbd> <kbd>⌥H</kbd> <kbd>f1</kbd> | help | `help` |
| <kbd>:</kbd> <kbd>⌃P</kbd> <kbd>⌃K</kbd> | command palette | `palette` |
| <kbd>q</kbd> <kbd>⌃Q</kbd> <kbd>⌥Q</kbd> <kbd>⌃C</kbd> | quit | `quit` |
| <kbd>1</kbd> <kbd>⌥1</kbd> | go to home | `goto_home` |
| <kbd>2</kbd> <kbd>⌥2</kbd> | go to changes | `goto_changes` |
| <kbd>3</kbd> <kbd>⌥3</kbd> | go to history | `goto_history` |
| <kbd>4</kbd> <kbd>⌥4</kbd> | go to branches | `goto_branches` |
| <kbd>5</kbd> <kbd>⌥5</kbd> | go to stash | `goto_stash` |
| <kbd>6</kbd> <kbd>⌥6</kbd> | go to workspace | `goto_workspace` |
| <kbd>7</kbd> <kbd>⌥7</kbd> | go to reflog | `goto_reflog` |
| <kbd>8</kbd> <kbd>⌥8</kbd> | go to pull requests | `goto_pull_requests` |
| <kbd>9</kbd> <kbd>⌥9</kbd> | go to issues | `goto_issues` |
| <kbd>0</kbd> <kbd>⌥0</kbd> | go to actions | `goto_actions` |
| <kbd>tab</kbd> <kbd>⌥→</kbd> <kbd>⌃→</kbd> | next tab | `next_screen` |
| <kbd>⇧tab</kbd> <kbd>⌥←</kbd> <kbd>⌃←</kbd> | previous tab | `prev_screen` |
| <kbd>⌃R</kbd> <kbd>⌥R</kbd> | refresh | `refresh` |
| <kbd>⌃L</kbd> | redraw the screen | `redraw` |
| <kbd>c</kbd> <kbd>⌥C</kbd> <kbd>⌃S</kbd> | commit | `commit` |
| <kbd>f</kbd> <kbd>⌥F</kbd> | fetch | `fetch` |
| <kbd>p</kbd> <kbd>⌥P</kbd> | pull | `pull` |
| <kbd>P</kbd> <kbd>⌥⇧P</kbd> | push | `push` |
| <kbd>z</kbd> <kbd>⌥Z</kbd> | undo last action | `undo` |
| <kbd>S</kbd> <kbd>⌥S</kbd> | stash changes | `stash_push` |
| <kbd>b</kbd> | bisect: find the commit that broke something | `bisect` |
| <kbd>!</kbd> <kbd>⌥G</kbd> | run git command | `raw_git` |
| <kbd>T</kbd> | toggle teach mode | `toggle_teach` |
| <kbd>⌃T</kbd> <kbd>⌥T</kbd> | cycle theme | `cycle_theme` |
| <kbd>⌥N</kbd> | notifications: your GitHub inbox, from any tab | `show_notifications` |
| <kbd>k</kbd> <kbd>↑</kbd> | up | `up` |
| <kbd>j</kbd> <kbd>↓</kbd> | down | `down` |
| <kbd>⌃U</kbd> <kbd>pageup</kbd> | page up | `page_up` |
| <kbd>⌃D</kbd> <kbd>pagedown</kbd> | page down | `page_down` |
| <kbd>g</kbd> <kbd>home</kbd> | top | `top` |
| <kbd>G</kbd> <kbd>end</kbd> | bottom | `bottom` |
| <kbd>esc</kbd> | back | `back` |

## Changes

|  |  |  |
| --- | --- | --- |
| <kbd>space</kbd> | stage/unstage | `toggle_stage` |
| <kbd>a</kbd> | stage/unstage all | `stage_all` |
| <kbd>d</kbd> | discard changes | `discard` |
| <kbd>↵</kbd> <kbd>l</kbd> | open | `enter` |
| <kbd>A</kbd> | amend last commit | `amend` |
| <kbd>e</kbd> | open in editor | `open_editor` |
| <kbd>i</kbd> | add to .gitignore | `ignore` |
| <kbd>o</kbd> | resolve: keep ours | `take_ours` |
| <kbd>t</kbd> | resolve: take theirs | `take_theirs` |
| <kbd>C</kbd> | continue merge/rebase | `continue_op` |
| <kbd>X</kbd> | abort merge/rebase | `abort_op` |
| <kbd>L</kbd> | history of this file | `file_history` |
| <kbd>B</kbd> | blame: who changed each line | `blame` |

## Diff panel (after ↵)

|  |  |  |
| --- | --- | --- |
| <kbd>space</kbd> | stage/unstage line(s) | `stage_line` |
| <kbd>↵</kbd> | stage/unstage hunk | `stage_hunk` |
| <kbd>v</kbd> | select range | `range_select` |
| <kbd>n</kbd> <kbd>]</kbd> | next hunk | `next_hunk` |
| <kbd>N</kbd> <kbd>[</kbd> | previous hunk | `prev_hunk` |
| <kbd>s</kbd> | toggle split view | `toggle_side_by_side` |
| <kbd>h</kbd> <kbd>←</kbd> | back | `back` |
| <kbd>L</kbd> | history of this file | `file_history` |
| <kbd>B</kbd> | blame: who changed each line | `blame` |
| <kbd>C</kbd> | comment on this line of a pull request | `line_comment` |

## Conflict panel

|  |  |  |
| --- | --- | --- |
| <kbd>o</kbd> | keep ours for this conflict | `keep_ours` |
| <kbd>t</kbd> | take theirs for this conflict | `keep_theirs` |
| <kbd>b</kbd> | keep both (ours, then theirs) | `keep_both` |
| <kbd>j</kbd> <kbd>↓</kbd> <kbd>n</kbd> | next conflict | `next_conflict` |
| <kbd>k</kbd> <kbd>↑</kbd> <kbd>N</kbd> | previous conflict | `prev_conflict` |
| <kbd>u</kbd> | restore conflict markers | `restore_conflict` |
| <kbd>e</kbd> | open in editor | `open_editor` |
| <kbd>h</kbd> <kbd>←</kbd> | back | `back` |

## History

|  |  |  |
| --- | --- | --- |
| <kbd>↵</kbd> <kbd>l</kbd> | open | `enter` |
| <kbd>space</kbd> | checkout commit | `checkout_commit` |
| <kbd>C</kbd> | cherry-pick | `cherry_pick` |
| <kbd>t</kbd> | revert commit | `revert` |
| <kbd>r</kbd> | reset to commit | `reset_menu` |
| <kbd>i</kbd> | interactive rebase from here | `rebase_interactive` |
| <kbd>n</kbd> | new branch here | `branch_from_commit` |
| <kbd>T</kbd> | tag commit | `tag_commit` |
| <kbd>F</kbd> | fixup staged into commit | `fixup_commit` |
| <kbd>y</kbd> | copy hash | `copy_hash` |
| <kbd>/</kbd> | search | `search` |

## Branches

|  |  |  |
| --- | --- | --- |
| <kbd>space</kbd> <kbd>↵</kbd> | checkout | `checkout` |
| <kbd>n</kbd> | new branch | `new_branch` |
| <kbd>d</kbd> | delete branch | `delete_branch` |
| <kbd>M</kbd> | merge into current | `merge` |
| <kbd>r</kbd> | rebase current onto | `rebase` |
| <kbd>R</kbd> | rename branch | `rename_branch` |
| <kbd>u</kbd> | set upstream | `set_upstream` |
| <kbd>/</kbd> | search | `search` |
| <kbd>]</kbd> | next view (branches/tags/remotes) | `next_refs_view` |
| <kbd>[</kbd> | previous view (branches/tags/remotes) | `prev_refs_view` |

## Tags

|  |  |  |
| --- | --- | --- |
| <kbd>space</kbd> <kbd>↵</kbd> | checkout tag | `checkout_tag` |
| <kbd>n</kbd> | new tag at HEAD | `new_tag` |
| <kbd>d</kbd> | delete tag | `delete_tag` |
| <kbd>P</kbd> | push tag | `push_tag` |
| <kbd>]</kbd> | next view (branches/tags/remotes) | `next_refs_view` |
| <kbd>[</kbd> | previous view (branches/tags/remotes) | `prev_refs_view` |
| <kbd>/</kbd> | search | `search` |

## Remotes

|  |  |  |
| --- | --- | --- |
| <kbd>f</kbd> | fetch this remote | `fetch_remote` |
| <kbd>n</kbd> | add remote | `add_remote` |
| <kbd>d</kbd> | remove remote | `remove_remote` |
| <kbd>e</kbd> | change remote URL | `edit_remote_url` |
| <kbd>R</kbd> | rename remote | `rename_remote` |
| <kbd>]</kbd> | next view (branches/tags/remotes) | `next_refs_view` |
| <kbd>[</kbd> | previous view (branches/tags/remotes) | `prev_refs_view` |

## Worktrees

|  |  |  |
| --- | --- | --- |
| <kbd>↵</kbd> <kbd>space</kbd> | open worktree in canopy | `open_worktree` |
| <kbd>n</kbd> | new worktree for a branch | `new_worktree` |
| <kbd>d</kbd> | remove worktree | `remove_worktree` |
| <kbd>x</kbd> | prune missing worktrees | `prune_worktrees` |
| <kbd>]</kbd> | next view (branches/tags/remotes) | `next_refs_view` |
| <kbd>[</kbd> | previous view (branches/tags/remotes) | `prev_refs_view` |

## Submodules

|  |  |  |
| --- | --- | --- |
| <kbd>↵</kbd> <kbd>space</kbd> | open submodule in canopy | `open_submodule` |
| <kbd>u</kbd> | update submodule to recorded commit | `update_submodule` |
| <kbd>U</kbd> | update all submodules | `update_all_submodules` |
| <kbd>]</kbd> | next view (branches/tags/remotes) | `next_refs_view` |
| <kbd>[</kbd> | previous view (branches/tags/remotes) | `prev_refs_view` |

## Stash

|  |  |  |
| --- | --- | --- |
| <kbd>space</kbd> | apply stash | `stash_apply` |
| <kbd>g</kbd> | pop stash | `stash_pop` |
| <kbd>d</kbd> | drop stash | `stash_drop` |
| <kbd>↵</kbd> <kbd>l</kbd> | open | `enter` |

## Workspace

|  |  |  |
| --- | --- | --- |
| <kbd>↵</kbd> <kbd>space</kbd> | open repository | `open_repo` |
| <kbd>F</kbd> | fetch all repos | `fetch_all` |
| <kbd>/</kbd> | search | `search` |

## Reflog

|  |  |  |
| --- | --- | --- |
| <kbd>↵</kbd> <kbd>l</kbd> | open | `enter` |
| <kbd>r</kbd> | reset to this entry | `reset_to_entry` |

## Pull requests

|  |  |  |
| --- | --- | --- |
| <kbd>↵</kbd> <kbd>l</kbd> | open | `enter` |
| <kbd>space</kbd> | check out this pull request | `pr_checkout` |
| <kbd>n</kbd> | create a pull request for this branch | `pr_create` |
| <kbd>r</kbd> | review: approve / comment / request changes | `pr_review` |
| <kbd>M</kbd> | merge pull request | `pr_merge` |
| <kbd>C</kbd> | comment | `comment` |
| <kbd>X</kbd> | close / reopen | `close_item` |
| <kbd>D</kbd> | show diff / details | `toggle_diff` |
| <kbd>o</kbd> | view in GitHub (in your browser) | `open_in_browser` |
| <kbd>f</kbd> | cycle filter | `cycle_filter` |

## Issues

|  |  |  |
| --- | --- | --- |
| <kbd>]</kbd> | next view (branches/tags/remotes) | `next_refs_view` |
| <kbd>[</kbd> | previous view (branches/tags/remotes) | `prev_refs_view` |
| <kbd>↵</kbd> <kbd>l</kbd> | open | `enter` |
| <kbd>n</kbd> | new issue | `issue_create` |
| <kbd>C</kbd> | comment | `comment` |
| <kbd>X</kbd> | close / reopen | `close_item` |
| <kbd>o</kbd> | view in GitHub (in your browser) | `open_in_browser` |
| <kbd>f</kbd> | cycle filter | `cycle_filter` |

## Actions

|  |  |  |
| --- | --- | --- |
| <kbd>]</kbd> | next view (branches/tags/remotes) | `next_refs_view` |
| <kbd>[</kbd> | previous view (branches/tags/remotes) | `prev_refs_view` |
| <kbd>↵</kbd> <kbd>l</kbd> | open | `enter` |
| <kbd>R</kbd> | re-run failed jobs | `rerun_failed` |
| <kbd>e</kbd> | details: what went wrong, in your editor | `run_details` |
| <kbd>A</kbd> | fix with AI: open Claude Code / Codex with a prompt from this failure | `fix_with_ai` |
| <kbd>L</kbd> | read the whole log (failed jobs first) | `run_log` |
| <kbd>o</kbd> | view in GitHub (in your browser) | `open_in_browser` |
| <kbd>f</kbd> | cycle filter | `cycle_filter` |

## Releases

|  |  |  |
| --- | --- | --- |
| <kbd>↵</kbd> <kbd>l</kbd> | open | `enter` |
| <kbd>n</kbd> | create a release | `release_create` |
| <kbd>o</kbd> | view in GitHub (in your browser) | `open_in_browser` |
| <kbd>]</kbd> | next view (branches/tags/remotes) | `next_refs_view` |
| <kbd>[</kbd> | previous view (branches/tags/remotes) | `prev_refs_view` |

## Notifications

|  |  |  |
| --- | --- | --- |
| <kbd>↵</kbd> <kbd>o</kbd> | view in GitHub (in your browser) | `open_in_browser` |
| <kbd>m</kbd> | mark notification read | `mark_read` |
| <kbd>M</kbd> | mark all notifications read | `mark_all_read` |
| <kbd>f</kbd> | cycle filter | `cycle_filter` |
| <kbd>u</kbd> | show read notifications too | `toggle_unread` |
| <kbd>]</kbd> | next view (branches/tags/remotes) | `next_refs_view` |
| <kbd>[</kbd> | previous view (branches/tags/remotes) | `prev_refs_view` |

Looking for canopy desktop's shortcuts? They're on [the desktop keyboard shortcuts page](Desktop-keys).

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/console/keys.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
