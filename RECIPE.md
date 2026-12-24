# Rex

Herdr's original left sidebar of Spaces and Agents, a rounded terminal sheet like Rex, and a right panel that switches among Files, Changes, Edit, Search and Git Graph.

![Rex](preview.png)

## What you see

The window has no system title bar. macOS traffic lights sit at `[12, 16]` on the chrome (`#ececec` in Merino light, `#21252b` in Merino dark). The left sidebar and the right-side desk (tab bar, margins and panel gap) share the same `chrome` background.

Left, 268 px: Herdr's Spaces list above Agents (`rex-side`, cloned from `sheet-side`), with the fold button on top and the machine menu at the bottom. The search row is text only (no Herdr icon). Spaces use Herdr's letter marks. Sidebar labels are darker/brighter than the default muted gray for legibility.

The work area sits inset 8 px on the left, right and bottom over the `chrome` desk. The terminal sheet (`main-sheet`) and the expanded right panel (`panel`) each float as a `12` px rounded card (`background`, outside `chrome`) separated by an 8 px `chrome` gap with no divider line or square-ear shadow. The 46 px tab bar sits on `chrome`, and its active tab uses the terminal surface (or the full-screen program's background) with `12` px concave feet joining the terminal sheet. Each pane has a 32 px header with the folder and branch.

Right, 368 px, shown by default: one of Search, Edit, Files, Changes or Graph, drawn bare. The tab bar's right side has those five icon buttons, in that order.

The layout uses Merino light, matching Rex's built-in theme. Dark follows Atom One Dark: terminal text `#abb2bf` on `#282c34`, chrome `#21252b`. Terminal padding is `[12, 14]`.

## How it behaves

- Working agents spin, blocked and done agents keep Herdr's status dots, idle agents stay quiet. The Agents list is the original one.
- Click a space or agent to focus it. Cmd-B folds the sidebar. Cmd-Shift-L cycles layouts.
- The five right-hand buttons toggle that panel. Clicking the open one hides the panel.
- Click a file in Files to open it in Edit. A search match does the same, with the match selected. Cmd-click a path in a terminal opens it in Edit.
- Changes lists the working tree. Graph shows the commit graph, refs, and uncommitted files; a file click opens a diff pane beside the terminals.
- Cmd-Shift-E opens Edit. Cmd-Shift-F opens Search. Ctrl-Cmd-G opens Graph. Cmd-Shift-G opens Changes.
- Agent status, keys and space switching otherwise follow Herdr's main layout.

## Built from

Start from Herdr's `main` layout: clone `sheet-side` as `rex-side` for the sidebar top, Spaces, Agents and footer, and keep `sheet-pane` for pane headers. Keep `root`, `sidebar`, `tabs` and `sheet` on `chrome`. Wrap `main` in `main-sheet` (`12` px corners on `chrome`) and give `panel` its own `12` px corners on `chrome`, separated by an 8 px gap on `sheet` with no divider. The search row has no Herdr icon. Replace the tab bar with `rex-tabs`, cloned from `sheet-tabs`, with five panel buttons.

The right stack `panel-body` holds:

- `files`: `rex-files` (Power Tools File Explorer), `bare`
- `changes`: `rex-changes` (Herdr Changes), `bare`
- `edit`: `rex-editor` (Power Tools File Editor), following the focused tab
- `search`: `rex-search` (Power Tools Project Search), `bare`, back to Files
- `graph`: `rex-graph` (Power Tools Git Panel), `bare`

A zero-height `rex-search` copy with `keys: true` takes Cmd-Shift-F while Search is hidden. `rex-links` opens terminal file links in Edit. Diffs use `rex-diff`. Themes `merino-light` and `merino-dark` ship in `themes/`. Dark terminal colors match Herdr's `atom-one-dark`.

Files, Search, Graph and links write `rex-editor.open` and show the Edit panel instead of splitting an editor pane.

## Watch out

- `rex-files`, `rex-editor`, `rex-search`, `rex-graph`, `rex-diff` and `rex-links` run `git`, `rg` or file reads, including on remote machines.
- Keep the `rex-*` names so install does not overwrite Power Tools mods.
- `rex-editor` as a layout panel has no pane props: it follows `focused().tab`.
- Search's keys copy must stay in the layout, or Cmd-Shift-F does nothing while Search is hidden.
- Graph still splits `rex-diff` beside the terminals.
- The Merino theme files must be present, or the layout falls back to the person's theme.

## Done when

- Switching to Rex shows original Spaces and Agents on the left, with letter marks.
- Left sidebar and right desk share the same `chrome` background; the terminal sheet and expanded right panel sit as clean `12` px rounded floating cards with no square ears or divider seam.
- The right panel shows Files, and the tab bar buttons read Search, Edit, Files, Changes, Graph.
- Opening a file from Files or Search shows it in Edit.
- `herdr-app check` passes for every `mods/rex-*` folder.
- Cmd-Shift-L returns to the previous layout.
