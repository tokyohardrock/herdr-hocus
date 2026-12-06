# Hocus

A calm, dark (graphite) Herdr window built around focus: the work sits on
one rounded card on the left, with Chrome-style tabs above it that merge
into the card, and a quiet sidebar on the **right** holding spaces and
agents. Agent "working" is shown in one place only (the agents list, as a
small liquid animation in soft blue); tabs and pane headers stay still and
only speak up for "needs you" and "done". A Files panel opens beside the
panes with a keyboard-driven tree and a read-only code viewer with find.

![Hocus](preview.png)

## What you see

Theme `graphite`, terminal and UI font **JetBrains Mono NL**, terminal text
13px, `working` color overridden to `#96b2d7`. Built and measured at zoom
1.2 on Linux. Root background `chrome`, no system titlebar.

Left to right: **work column** (fills) | **sidebar** (268px, right edge).

**Work column**, top to bottom:

1. **Tab bar**, 32px, `chrome`, draggable window area. Left padding 8, so
   the first tab starts exactly at the card's left edge. Tabs sit on the
   bar's bottom edge, 2px apart, 28px high, rounded top 9, text 12.8px, a
   14px program icon (an agent's icon wins over a shell's) and the name
   (a named tab's name, else the program name, else "Terminal"; max 170px,
   " Z" appended when zoomed).
   - Active tab: `canvas` background with a 1px `border` outline on
     top/left/right, `foreground` text, icon in `muted`, and an 18px `×`
     close button. Its bottom flows into the card below with inverted
     ("ear") 8px curves on both sides, like Chrome; the first tab has no
     left ear and squares off the card's rounded top-left corner.
   - Inactive tabs: no background, `muted` text; on hover only the text
     and one-color icon turn `foreground` (no hover background).
   - A blocked or done tab shows a 6px dot in `blocked` / `done` after the
     name. No working indicator.
   - `+` (22px, text 16) right after the last tab.
   - Far right: **Files** and **Changes** pill buttons (22px high, 12px
     text, 14px icon; `selected` background while that panel is open), only
     for panels listed in shared `workspace.panels`.
   - When the sidebar is hidden or narrower than 160px: a 1px divider and
     minimize / close window buttons at the far right.
2. **Card** (`work-body`): 8px gutter on its left, `canvas` background,
   1px `border`, radius 18, padding 8, gap 8. Inside:
   - **Panes** of the active tab: each framed with radius 10, 1px `border`
     (`accent` when focused), `background` fill, 8px gaps, framed even when
     alone; terminal padding 14×12.
   - Each pane has a 30px **header** on top (`background`, bottom border):
     14px program icon, name (medium weight, `foreground`, max 260px),
     folder in `dim` (home shortened to `~`), then a "Needs you" pill
     (blocked) or a 7px `done` dot. On hover four 14px buttons appear:
     split right, split down, zoom/unzoom, close.
   - **Side panel** (hidden by default, 368px, 280–900): a stack of **Files**
     (`my-files`) and **Changes** (shipped `changes`).
3. **Status bar**, 28px, `chrome`, 11.8px `muted`: monitor icon + "This
   computer" (or server icon + machine name), branch icon + branch when the
   active space has one, then a 6px `dim` dot + "N agents" and, if any are
   blocked, "· N needs you" in `blocked`.

**Sidebar** (right, `chrome`, 268px, min 44, max 480), top to bottom:

1. **Header**, 32px, draggable: Herdr logo (20px, radius 5) + "Herdr"
   semibold 13.5px, then minimize and close buttons (22px, radius 6).
2. **Spaces** (half the height, min 90): "Spaces" heading (11.5px `dim`,
   31px row) with a `+`. Rows 26px, radius 8, `selected` when active:
   a plain 10px color square (radius 3, no letter) in a pale palette —
   teal `#8cbdc3`, gold `#d8be87`, blue `#93acd8`, violet `#b4a7d6`, green
   `#9fc392`, pink `#d49cb4` — the name (max 150px), then, right-aligned in
   11.5px `dim`, only what's unusual: the repo name if it differs from the
   space name, the branch unless it's main/master or matches the name,
   `↑n` in `ansi2`, `↓n` in `ansi1`. Git worktrees are listed indented
   (22px) under their main checkout with a branch icon instead of a square.
   Once any other machine is known, rows group under 26px machine headers
   (icon, name, `+` for a new space there, green `ansi2` / `dim`
   connection dot, fold chevron), with "New space there", "Loading…",
   login guidance with a Copy button, or "rebuilt · Connect" as needed.
3. **Agents** (other half, min 90, 1px top border): "Agents" heading
   (11.5px medium `dim`, 41px with 14px top padding) and a sort icon at
   right (clock = Priority, layers = Grouped by space). Rows 26px, radius
   8, gap 9, `selected` when focused: 16px program icon, name, time since
   its state last changed (`<1m`, `12m`, `3h`, `2d`, 11px `dim`), status.

## How it behaves

**File explorer keys** (the features this layout is shared for):

| Key | Does |
|---|---|
| `ctrl-shift-e` | open / close the Files panel; opening it gives it the keyboard |
| `alt-right` or a click | focus the Files panel like a pane (Herdr's default `pane.go:right`; the panel is right of the panes) |
| `up` / `down`, `enter` | move through files and folders; `enter` expands a folder or opens a file |
| `ctrl-up` / `ctrl-down` | scroll the tree, or the open file, one row/line |
| `ctrl-shift-c` | copy the selected file's or folder's name or path (small menu: `N` / `P`) |
| `ctrl-shift-f` | find text in the open file |
| `escape` | leave the file view, back to the tree |

Only `ctrl-shift-e` needs a key binding (`keys.json`, section
`layout:Hocus`); everything else is handled inside `my-files`.

**Agent statuses** (agents list / tab / pane header):

| Status | Agents list | Tab | Pane header |
|---|---|---|---|
| working | 16×12 "liquid" animation in `#96b2d7`: two drops slide together, melt into one blob, split again (1400ms, ease-in-out) | nothing | nothing |
| blocked | "Needs you" pill (`blocked` text on `blocked`+`26` alpha, 18px, radius 5, 10.5px semibold); a 14px "!" square under a "Needs you" section header | 6px `blocked` dot | same pill |
| done | 7px filled `done` dot | 6px `done` dot | 7px `done` dot |
| idle | 7px ring, 1.5px `idle` border; name in `muted` unless focused | nothing | nothing |

**Agents list.** Priority view (default): sections "Needs you", "Done",
"Working", "Idle" headed in their status color with a count; newest change
first inside each; each row reads "space · detail". Grouped view: one header
per space. Pinned agents come first under "Pinned". A parent ranks by its
most urgent sub-agent; live sub-agents show under it as a tree (1.5px lines
in `input`, rounded elbows, 26px rows indented 39px) with a fold chevron and,
folded, a count colored by the most urgent child. Clicking a header folds
the group. Hovering a row swaps the time for a pin/unpin button. Click a row
→ `pane.focus`; a sub-agent without a pane → `terminal.peek`. The list's
order is pushed to `alt-n` / `alt-p` (`setAgentOrder`). Times refresh every
30s and survive restarts. Empty: a short "No agent status yet…" note.

**Spaces.** Click selects; drag reorders within its machine (an `accent`
2px line shows where it lands; the dragged row dims to 50%); right-click
opens the shipped space menu. New spaces get the least-used palette color
(the `~` space keeps the default teal). Git info updates after a command
or agent turn ends in that space, when the repo's `.git` changes, and at
most every 60s while the window is in front.

**Tabs.** Click selects, double-click renames, drag onto another tab moves
it, right-click opens the shipped tab menu, wheel over the bar switches
tabs, `×` closes the active tab. `+` opens the **new menu** (250px popup,
`popover`, 31px rows): Terminal (with its shortcut), "Start an agent"
(installed agents numbered 1–9, plus up to two "not installed"; pressing a
digit starts one), New space, New worktree…, Open worktree…, Add machine….

**Side panel.** The Files / Changes buttons or `ctrl-shift-e` (Files)
toggle it. Each space remembers which panel it had open (or none) and
restores it when you switch back. Opening Files gives it the keyboard.

**Files panel** (a card: radius 10, `background`, 1px `border`, `accent`
border while focused). Header 30px: "files" + the folder name. Shows the
focused pane's folder (on its machine), refreshes on file changes and every
10s, and remembers open folders, selection, scroll and open file per folder.
Tree rows 28px, 18px indent per level, git marks at right: `A` `ansi2`,
`D`/`U` `ansi1`, `M` `blocked`. Keys while focused: up/down, home/end,
pgup/pgdn (15 rows), enter/space (open folder or file), right/left
(expand/collapse; left on a child jumps to its parent), ctrl-up/down
(scroll exactly one row; held: repeats after 250ms at ~30 rows/s),
escape/backspace (back from a file), `ctrl-shift-c` (a small Copy name /
Copy path menu by the selected row: up/down + enter, N or P, escape or a
click outside closes). Wheel and a 6px drag thumb scroll the tree.

Opening a file shows a read-only code view: `←` back and the path as
selectable text in the header, a fixed line-number gutter, no wrapping,
syntax colors `#d2d4d9` text, `#dc8c95` keywords/operators, `#d8be87`
strings, `#a6bd91` functions, `#8cbdc3` types, `#b5a2ce` numbers/constants,
`#6c6f77` comments, `#818793` punctuation (`accent` for Markdown markers).
Wheel scrolls (shift+wheel sideways), vertical and horizontal drag thumbs,
ctrl-up/down one line. `ctrl-shift-f` (Cmd-F on macOS) opens a find bar
(340×34, top-right under the header): live case-insensitive search,
Enter / Shift-Enter next/previous with wrap, "3/17" count or "No results"
in `ansi1`, matches boxed in `#d8be8755`, the current one `#e8a75ccc` and
selected. Escape closes find, then returns to the tree. `.proto` files are
colored with keywords and scalar types painted on top. Binary files and
files over 400,000 characters get a note / are truncated.

## Built from

**Layout** `layouts/Hocus.json` (cloned from `main`), root `row`:
`theme: graphite`, `font`/`ui_font: JetBrains Mono NL`, `font_size: 13`,
`colors: { working: #96b2d7 }`, `background: chrome`,
`titlebar: none`, `traffic_lights: [12, 16]`, `terminal_padding: [14, 12]`.

```
root (row)
├─ work (column, resizable false)
│  ├─ tabs        block 32px  mod my-tabs   window_drag
│  ├─ work-frame  (row, resizable false)
│  │  ├─ work-gutter  column 8px, empty, resizable false
│  │  └─ work-body    row: canvas, border 1 border, radius 18, padding 8, gap 8
│  │     ├─ main   block { tab: active, pane: { header { mod my-pane, height 30,
│  │     │         top, reveal always }, background, border 1 border,
│  │     │         focus 1 accent, radius 10, gap 8, lone true } }
│  │     └─ panel  column 368px (min 280, max 900), hidden
│  │        └─ panel-body stack, active files
│  │           ├─ files    block mod my-files
│  │           └─ changes  block mod changes (shipped)
│  └─ status      block 28px  mod my-status
└─ sidebar (column 268px, min 44, max 480, chrome, resizable false)
   ├─ brand          block 32px mod my-chrome  window_drag
   └─ sidebar-lists  column
      ├─ spaces  block weight 1, min 90, mod my-spaces
      └─ agents  block weight 1, min 90, mod my-agents
```

**Mods** (all `place: "none"`, no props from the layout except where noted):

- `my-tabs` (clone of `tabs`): the tab bar. Commands `my-tabs.files` /
  `my-tabs.changes` via `nextCommand()`. Uses `layout.select` /
  `layout.show` / `layout.hide` on `panel` / `panel-body`, `tab.select`,
  `tab.move`, `tab.rename`, `tab.close`, `tab.next`/`prev`,
  `window.minimize`/`close`. Per-space panel memory in `localStorage`.
  Sets shared `my-files.focus` (a timestamp) when Files is opened. Opens
  `my-new-menu` (popup), the shipped `menu` (tab), and `my-tab-foot`.
- `my-tab-foot` (new): a frameless `kind: "window"` overlay my-tabs opens at
  the active tab's bottom (`at: {x, y}`), props in device px
  `{ zoom, ear, tab, first, depth, side, corner, x, y }`. Draws the two
  ears, a `canvas` strip hiding the card's top border under the tab, and
  for the first tab a `canvas` column with a left border squaring the
  card's radius-18 corner. Closes itself unless its overlay id equals
  shared `my-tab-foot.id`.
- `my-new-menu` (clone of `new-menu`): `knownAgents({ on })` cached in shared
  `new-menu.agents`; `tab.new`, `space.new`, shipped `worktree` dialog,
  `mod.open machine-add`.
- `my-pane` (clone of `pane`): pane header, props `{ pane, terminal }`;
  `pane.focus`, `pane.split`, `pane.zoom`, `pane.close`. Own SVGs
  (split-right/down, zoom, unzoom, close).
- `my-files` (clone of `files`, `"focusable": true`): tree scrolled by its
  own `top` offset (no native scroll area) so steps are exact; preview is a
  read-only `Editor` (`EditorState`, soft wrap off, line numbers and
  folding off) drawn at full size inside a clipped div moved by
  `ftop`/`fleft`. Commands `my-files.focus`, `my-files.copy-path`,
  `my-files.copy-menu`. Lists folders with `exec("sh", …)` (PowerShell on
  Windows), `git status`/`rev-parse`, `readTextFile`, `watchFolder`,
  `notify` for copy toasts.
- `my-status` (clone of `workspace-status`): status bar.
- `my-chrome` (clone of `workspace-chrome`): sidebar header (its footer
  mode isn't used in Hocus). Most of its SVGs are unused leftovers.
- `my-spaces` (clone of `spaces`): `exec git` (rev-parse, symbolic-ref,
  rev-list), `hc machine ls/rm/add`, `watchFolder`, `space.select`,
  `space.move`, `space.new`, shared `space.colors`, localStorage
  `machines.folded` / `machines.reconnecting`.
- `my-agents` (clone of `agents`): `agents()`, `terminals()`,
  `setAgentOrder`, `pane.focus`, `terminal.peek`, `terminal.pin`, shared
  `agents.sort`; opens itself as a popup with `props: { sortMenu: true }`.

**Shipped pieces used:** mods `changes`, `menu`, `worktree`, `machine-add`;
icons from `mods/workspace-chrome/` (server, monitor, branch, plus,
chevron-down/right, pin, pin-off, clock, layers, check),
`mods/files/file.svg`, `mods/changes/changes.svg`, `icons/shell.svg`,
`frame/welcome/herdr.png`.

**Keys** (`keys.json` here): section `"layout:Hocus"` with `ctrl-shift-e` →
`my-tabs.files`. Scoped to the layout so it touches no other layout and
wins over a global `ctrl-shift-e`.

**Installing:** copy `layouts/Hocus.json` to `layouts/` and each folder in
`mods/` to `mods/`, then **merge `keys.json` into the person's `keys.json`**
(add the `layout:Hocus` section; if it exists, add the key). Herdr's layout
install steps only copy layouts and mods, so without this step
`ctrl-shift-e` does nothing. Then `layout.switch {name: "Hocus"}`.

**Programs run:** `git`, `sh` (or `powershell`), `hc`. Nothing reaches the
network; files are read only under the focused pane's folder.

## Watch out

- **The tab foot is fragile geometry.** my-tabs computes it in whole device
  pixels: start at `round(8 × zoom)`, each next tab at
  `round(prevLeft + prevWidth + 2 × zoom)` with widths from
  `on_size_change`; rounding once at the end drifted 1px at zoom 1.2.
  Constants `BAR 32, AREA_X 8, AREA_RADIUS 18, AREA_DEPTH 8 (border 1 +
  padding 8 → depth), GAP 2, EAR 8` must match the layout; change one,
  change both. An ear is a clipped `2e+1` box because GPUI caps a radius
  at half the box. Don't open the foot during `herdr-app check`
  (`checking()`). A reload of my-tabs can leave an old foot open: the
  shared id check closes it.
- Track tab hover yourself (`on_hover` + state, set to the clicked tab on
  click); `.hover()` left the previously active tab lit after a click.
- **my-files scroll math:** rows must stay 28px (`ROW`, `PAD 6`). Preview
  line pitch = `round(font_size × zoom × 1.6) / zoom` (27 screen px at 13px
  × 1.3); column width = `font_size × 0.6` (JetBrains Mono); text starts
  5px in (`TEXT_X`), first line at 0 (`EDIT_PAD_Y`). Re-measure if the font
  or editor changes. A transparent `files-wheel` layer over the editor must
  eat vertical wheel events, or the editor's own scroll-past-end kicks in.
  Find boxes assume tabs = 4 columns; wide (CJK) characters aren't handled.
  No proto grammar is built in: `.proto` uses `go` plus painted words
  (skipping comments, strings, `to = 3` field names, `.to` parts and the
  selection). Dockerfiles use `bash`.
- Focus can't move while drawing: my-files takes the keyboard in a
  `cx.spawn` after seeing a new `my-files.focus` value.
- The liquid indicator uses only native `.loop()`s. Keep the middle blob
  centered by flex and animate only its size and opacity (from 0, else a
  stray dot shows between the drops); separate `left`/`top` loops drift.
- A person's own **global** `ctrl-shift-c` or `ctrl-shift-f` binding may
  catch the key before `my-files` sees it (untested which runs first).
- **Panel buttons depend on shared `workspace.panels`** (set by the
  welcome screen; missing → both). If it's `[]`, neither button shows and
  switching spaces closes the panel; `ctrl-shift-e` still toggles Files,
  Changes has no key.
- The sidebar is on the right but the sidebar mods' rail logic and my-tabs'
  macOS traffic-light padding were inherited from a left-sidebar layout.
  Only tested on Linux: on macOS the traffic lights at [12, 16] may overlap
  the first tab, and my-chrome adds a useless 76px left inset.
- The sidebar has `resizable: false`; the rail (<160px) only comes from
  `layout.resize` (the `»` in the agents rail returns from it). In the rail,
  spaces and agents show numbered compact cells. `ctrl-shift-b` hides it.
- Not handled: a tab strip scrolled sideways (too many tabs) — the foot
  will be misplaced. The tree caps at 500 entries per folder, 5,000 total.
- The original machine kept theme, fonts and the `working` color in
  `settings.json` with zoom 1.2; this build puts them on the layout root.

## Done when

- `herdr-app check mods/<name>` passes for all nine mods, `layout.error`
  stays absent, and `layout.switch {name: "Hocus"}` shows the window above.
- The active tab's outline runs into the card with curved ears and no
  visible line under it, at zoom 1 and 1.2, for the first and a later tab
  (inspect with `herdr-app shot`).
- An agent that is working shows the liquid animation only in the agents
  list; blocking it shows "Needs you" in the list and pane header and a
  dot on its tab; `alt-n` follows the list's order.
- Clicking `+` opens the new menu; pressing `1` starts the first installed
  agent in a new tab.
- `keys.json` has a `layout:Hocus` section with `ctrl-shift-e`, and it's
  merged into the person's `keys.json` (`keys.error` absent).
- From a focused terminal, `alt-right` focuses the open Files panel.
- `ctrl-shift-e` opens Files with the tree focused; down/enter opens a
  file; `ctrl-down` moves the preview exactly one line; `ctrl-shift-f`
  finds and Enter cycles; escape twice returns to the tree;
  `ctrl-shift-c` then `P` copies the full path.
- Switching to another space and back restores whether Files was open.
- A space in a git worktree appears indented under its main checkout with
  its branch, and `↑1` appears after a local commit.
