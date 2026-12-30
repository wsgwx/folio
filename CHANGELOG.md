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
- A vertical scroll bar on the right of the log view: the thumb's height shows how much of the
  file the view covers, a press on the bare track jumps to that part of the file, and dragging
  the thumb scrolls continuously. It is drawn over the list (through `pin_x`), so it costs the
  rows no width.
- Six themes, seven monospace families (CJK capable), zoom by key or wheel.
- Any family the app registers falls back per glyph to a small chain (DejaVu Sans, then Noto Sans
  CJK SC, then Noto Color Emoji), so a Latin-only face such as DejaVu Sans Mono still draws every
  Chinese label instead of empty boxes. The widths the layout measures use the same chain, so a
  button sized for its own label is not clipped.
- Dragging inside the search field selects its text, so a range can be removed with one Backspace
  instead of a character at a time.
- Window grips for resize and move, and minimize / maximize / close in the bar — all of them
  requests to the compositor, since GNOME/Wayland draws no frame (`xdg-decoration` is absent).
- Built-in file browser for `文件 → 打开…` (pure Blood: `std.os.DirFd`), with a path field that
  still accepts a typed path.
- A narrow window trims the font readout and shrinks the menu buttons rather than drawing over
  the window controls.

### Fixed

- `--zoom` was parsed as a window size (`WxH`), so a bare `--zoom 16` was silently ignored and the
  window always opened at the default 12.5 pt. It now parses a decimal point size, including the
  default's own `12.5`.
- Typing into a searched document cleared the hit list but left the status line showing the old
  count, and left the match panel's byte selection in place so it lit up whatever rows the next
  scan put at those offsets. An edit now rescans the current query (incrementally, one chunk per
  frame) and drops the panel's selection.
- A new query no longer inherits the previous query's match-panel selection.
- `保存` now copies the original file's mode onto the temporary before renaming it into place, so
  saving a 0600 file does not widen it back to 0644.

### Tests

- 62 tests over the data layer and the UI, all headless: a real `ui.Scene` with a fake shell, no
  GPU and no window. `blood lint` reports 0 findings on the project's own files.
