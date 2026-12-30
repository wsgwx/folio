# Changelog

Folio's own history. The Blood compiler it builds against changes much faster; see the
[upstream changelog](https://blood-lang.org/changelog) for that.

## 0.1.0

First version that does the whole job: view a log, search it, and edit a small file.

### Document and search

- Memory-mapped read-only view with a one-pass line index built by a 64-byte-at-a-time sweep, so a
  multi-hundred-MB log opens immediately.
- Virtualized line list: each frame declares only the rows on screen, so the cost per frame does
  not grow with the file.
- Whole-file search in 8 MiB chunks advanced once per frame, capped at 200 000 hit lines.

### Selection and editing

- Character-level selection as a pair of byte offsets (`anchor` / `caret`): drag, Shift+click,
  double click for a word, triple click for a line, `Ctrl+A`.
- Editing with a copy-on-write edit buffer (up to 256 MiB), undo / redo, clipboard, and an atomic
  save (temporary beside the target, then rename).
- Caret with IME support: the composition text is drawn at the caret until the IME commits.

### UI

- kate-like layout: menu bar, log view, search field, match panel, status line.
- Match panel with its own character-level selection (kept apart from the log's), a draggable
  split between the two lists, and copy of exactly the rows or columns selected there.
- Six themes, seven monospace families (CJK capable), zoom by key or wheel.
- Window grips for resize and move, and minimize / maximize / close in the bar — all of them
  requests to the compositor, since GNOME/Wayland draws no frame (`xdg-decoration` is absent).
- Built-in file browser for `文件 → 打开…` (pure Blood: `std.os.DirFd`), with a path field that
  still accepts a typed path.
- A narrow window trims the font readout and shrinks the menu buttons rather than drawing over
  the window controls.

### Tests

- 54 tests over the data layer and the UI, all headless: a real `ui.Scene` with a fake shell, no
  GPU and no window. `blood lint` reports 0 findings on the project's own files.
