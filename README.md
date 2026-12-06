# Hocus

A calm, dark layout for the Herdr app.

![Hocus](preview.png)

## Features

- **File explorer** next to your panes. It shows the folder of the focused
  terminal and marks git changes (`A` added, `M` modified, `D` deleted).
- **Code viewer** with syntax colors, line numbers and find-in-file.
- **Agents list** sorted by priority or grouped by space. A working agent
  shows a small animation here only, so tabs and pane headers stay still.
  Tabs and pane headers only show "Needs you" and "done".
- **Spaces list** with colored marks, the git branch and ahead/behind
  counts. Git worktrees appear under their main checkout.
- **Chrome-style tabs** that merge into the pane area. Drag to reorder,
  double-click to rename, scroll the wheel over the bar to switch tabs.

## File explorer keys

| Key | Does |
|---|---|
| `Ctrl+Shift+E` | Open or close the file explorer |
| `Alt+Right` or a click | Focus the explorer, like moving to another pane |
| `Up` / `Down` | Move through files and folders |
| `Enter` | Expand a folder or open a file |
| `Ctrl+Up` / `Ctrl+Down` | Scroll the tree or the open file one line (hold to keep going) |
| `Ctrl+Shift+C` | Copy the selected file's or folder's name or path (`N` / `P`) |
| `Ctrl+Shift+F` | Find text in the open file (`Enter` / `Shift+Enter` for next / previous) |
| `Esc` | Close find, or leave the file view and go back to the tree |

Also: `Left` / `Right` collapse and expand folders, `Home` / `End` and
`PgUp` / `PgDn` jump through the tree, and `Backspace` leaves the file view.

## Install

The easiest way: ask your agent in Herdr to add this layout, and give it
this repo's link. It reads `RECIPE.md` and sets everything up.

By hand, copy these into Herdr's home folder (`~/.config/herdr-app` on
Linux):

1. `layouts/Hocus.json` → `layouts/`
2. Each folder in `mods/` → `mods/`
3. **Merge `keys.json` into your own `keys.json`.** Add its `"layout:Hocus"`
   section; if you already have that section, add the key to it. Don't
   replace your file. Without this step `Ctrl+Shift+E` does nothing. The
   binding only applies while Hocus is showing, so your other layouts
   keep their keys.

**Name clashes:** the mods are called `my-tabs`, `my-files`, `my-agents`
and so on. If you already have a mod with one of those names, rename the
new one, and change its name in `layouts/Hocus.json` and its own
`mods/<name>/` paths to match. Don't overwrite yours.
