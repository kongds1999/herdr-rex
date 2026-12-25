# Rex

Herdr's native `main` layout, plus a right panel for Search, Edit, Files, Changes and Git Graph. Dark uses Atom One Dark. Light is unchanged.

![Rex](preview.png)

## What you see

The window is Herdr's native `main` layout: original Spaces and Agents on the left, the native tab bar and terminal sheet, and the native margins.

Right, 368 px, hidden until opened: one of Search, Edit, Files, Changes or Graph. The tab bar's right side has those five buttons, in that order.

Dark follows Atom One Dark: terminal text `#abb2bf` on `#282c34`, chrome `#21252b`. Light uses Herdr's own theme.

## How it behaves

- Working agents spin, blocked and done agents keep Herdr's status dots, idle agents stay quiet. The Agents list is the original one.
- Click a space or agent to focus it. Cmd-B folds the sidebar. Cmd-Shift-L cycles layouts.
- The five right-hand buttons toggle that panel. Clicking the open one hides the panel.
- Click a file in Files to open it in Edit. A search match does the same, with the match selected. Cmd-click a path in a terminal opens it in Edit.
- Changes lists the working tree. Graph shows the commit graph, refs, and uncommitted files; a file click opens a diff pane beside the terminals.
- Cmd-Shift-E opens Edit. Cmd-Shift-F opens Search. Ctrl-Cmd-G opens Graph. Cmd-Shift-G opens Changes.
- Agent status, keys and space switching otherwise follow Herdr's main layout.

## Built from

Start from Herdr's `main` layout: keep `sheet-side` for the sidebar and `sheet-pane` for pane headers. Replace the tab bar with `rex-tabs`, cloned from `sheet-tabs`, with five panel buttons.

The right stack `panel-body` holds:

- `files`: `rex-files` (Power Tools File Explorer), `bare`
- `changes`: `rex-changes` (Herdr Changes), `bare`
- `edit`: `rex-editor` (Power Tools File Editor), following the focused tab
- `search`: `rex-search` (Power Tools Project Search), `bare`, back to Files
- `graph`: `rex-graph` (Power Tools Git Panel), `bare`

A zero-height `rex-search` copy with `keys: true` takes Cmd-Shift-F while Search is hidden. `rex-links` opens terminal file links in Edit. Diffs use `rex-diff`. Theme `one-dark` ships in `themes/` and is used only in dark mode.

Files, Search, Graph and links write `rex-editor.open` and show the Edit panel instead of splitting an editor pane.

## Watch out

- `rex-files`, `rex-editor`, `rex-search`, `rex-graph`, `rex-diff` and `rex-links` run `git`, `rg` or file reads, including on remote machines.
- Keep the `rex-*` names so install does not overwrite Power Tools mods.
- `rex-editor` as a layout panel has no pane props: it follows `focused().tab`.
- Search's keys copy must stay in the layout, or Cmd-Shift-F does nothing while Search is hidden.
- Graph still splits `rex-diff` beside the terminals.
- The One Dark theme file must be present, or dark mode falls back to the person's theme.

## Done when

- Switching to Rex shows Herdr's native Spaces, Agents, tabs and terminal sheet.
- The tab bar buttons read Search, Edit, Files, Changes, Graph.
- Opening a file from Files or Search shows it in Edit.
- Dark mode uses the One Dark colors.
- `herdr-app check` passes for every `mods/rex-*` folder.
- Cmd-Shift-L returns to the previous layout.
