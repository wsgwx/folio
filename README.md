# folio

<p align="center">
  <img src="assets/folio.svg" alt="Folio" width="128" height="128">
</p>

<p align="center">
  <a href="https://awesome-blood.com/"><img src="https://awesome-blood.com/badges/written-in-blood.svg" alt="Written in Blood" width="115" height="20"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
</p>

**Folio** —— 一个能看也能改的文本 / 日志编辑器：几百 MB 的日志秒开、滚动流畅、全文件搜索不卡窗口；
可以像普通编辑器一样拖选任意字符、打字修改、撤销重做、保存回文件。界面为中文，支持 CJK 等宽
字体、缩放、六套主题、边缘拖动改变窗口大小。

(Folio is a log viewer that doubles as a plain text editor, written in
[Blood](https://github.com/anomalyco/blood) with `pkg/ui`. It opens multi-hundred-MB log files
instantly, scrolls at a steady frame rate, and searches the whole file without freezing the
window — and a 256 MB document can be edited in place: drag to select any character range, type,
undo, save. The UI is in Chinese; CJK monospace faces, zoom, six themes and drag-to-resize edges
are all built in.)

The name: a *folio* is a leaf of a book or a manuscript page — something you both read and write
on, which is exactly what this is.

## Build and run

```sh
export PATH="$HOME/.blood/bin:$PATH"
export BLOOD_CC="$HOME/.local/blood-tools/bin/wgpu-clang"   # clang + wgpu-native for pkg/ui

blood check                       # type/ownership check
blood test                        # 54 tests, no GPU or window needed
blood lint                        # 0 findings
blood build folio.main -o ./folio

./folio /var/log/syslog
./folio --query ERROR /var/log/syslog
./folio --size 1400x900 --theme 2 /var/log/syslog
```

Options:

| Flag | Meaning |
| --- | --- |
| `--query TEXT` | Start with `TEXT` in the search field and scan for it immediately. |
| `--size WxH` | Window size in points (default `1100x720`). |
| `--theme N` | Start on theme `N` (0 Midnight, 1 Light, 2 Nord, 3 Gruvbox, 4 Solarized, 5 Monokai). |
| `--font N` | Start on font `N` of the list below. |
| `--zoom PT` | Starting font size in points (default `12.5`). |
| `--panel NAME` | Open with a panel showing: `menu`, `settings`, `open`, `about`. Also freezes input, so it exists for headless screenshots. |
| `--headless-render PNG --frames N` | Paint `N` frames offscreen and write a PNG (no window). |

### Install for the desktop

The launcher and the icon live in `assets/` and `packaging/`. Installing them puts Folio in the
application grid under its own icon and lets a file manager open a log with it:

```sh
install -Dm755 ./folio ~/.local/bin/folio

ICON=$HOME/.local/share/icons/hicolor
install -Dm644 assets/folio.svg           "$ICON/scalable/apps/folio.svg"
install -Dm644 assets/folio-symbolic.svg  "$ICON/symbolic/apps/folio-symbolic.svg"
install -Dm644 packaging/folio.desktop    "$HOME/.local/share/applications/folio.desktop"

gtk-update-icon-cache -f -t "$ICON" 2>/dev/null || true
update-desktop-database "$HOME/.local/share/applications" 2>/dev/null || true
```

`packaging/folio.desktop` uses `Icon=folio` and `Exec=folio %f`, so it works wherever `folio` is
on `PATH`; to pin an absolute path, edit `Exec=` to point at the binary.

### The icon

`assets/folio.svg` is a folio sheet — a page folded once, so two leaves show: the line-number
gutter on the left, one row marked in the app's own amber with dark ink, and the caret in the
app's accent red. The plate is the deep palette the window opens on.

`assets/folio-symbolic.svg` is the same drawing in `currentColor`, for symbolic panels that
follow the system theme. Rasterised sizes for the hicolor theme come from Rsvg, the same library
the desktop uses:

```sh
python3 - <<'ICON'
import gi, os
gi.require_version('Rsvg', '2.0')
from gi.repository import Rsvg
import cairo

base = os.path.expanduser('~/.local/share/icons/hicolor')
h = Rsvg.Handle.new_from_file('assets/folio.svg')
for size in (16, 24, 32, 48, 64, 128, 256, 512):
    d = f'{base}/{size}x{size}/apps'
    os.makedirs(d, exist_ok=True)
    surf = cairo.ImageSurface(cairo.FORMAT_ARGB32, size, size)
    cr = cairo.Context(surf)
    vp = Rsvg.Rectangle(); vp.x = vp.y = 0; vp.width = vp.height = size
    h.render_document(cr, vp)
    surf.write_to_png(f'{d}/folio.png')
ICON
```

## What it does

The layout is kate-like, top to bottom: **menu bar**, **log view**, **search field**,
**match panel**, **status line**.

- **Menu bar** (in Chinese, like the rest of the UI): `文件` (打开…, 保存, 重新载入, 退出), `编辑`
  (复制, 粘贴, 剪切, 全选, 撤销, 重做, 复制全部匹配, 清除选区), `视图` (放大, 缩小, 重置缩放,
  下一个主题, 全屏), `设置` (主题, 字体, 字号), `帮助` (关于 / 快捷键). Each menu drops a card over the window; a
  scrim dims everything behind it and clicking the scrim or pressing `Esc` closes it. The menu
  that is open keeps the accent colour. The right end of the bar shows the current font and
  the three window controls: **minimize** (`−`), **maximize / restore** (`□`) and **close**
  (`✕`, red on hover). Every one of them is only a request to the window manager or compositor
  — a Wayland client cannot iconify or maximize itself, and GNOME draws no frame of its own
  (`xdg-decoration` is absent), so these buttons are the only way to get those actions.
- **Log view**: virtualized line list. Each frame declares only the rows that are on screen
  (plus two of slack), so a 3-million-line file costs the same per frame as a 100-line one.
  Line numbers are drawn in a right-aligned gutter sized to the largest line number.
- **Search field**: type to search the raw bytes of the whole file. The scan runs in 8 MiB
  chunks advanced once per frame, so a 400 MB file stays responsive while it scans and stops
  early at 200 000 hit lines (the panel then says `(已达上限)`). `上一个` / `下一个` page the
  log from the search row; `复制` copies the selected lines.
- **Match panel**: one row per *line* that contains the query, with the line number and the
  line's text. Click a row to scroll the log to that line and select it. The panel scrolls on
  its own wheel, and its own character-level selection works the same way as the log's: drag to
  select a fragment of a hit line, double click for the word, triple click for the whole line,
  `Ctrl+C` copies exactly what is selected there (a selection in the panel is kept apart from the
  log's, so the two never move one another; the last press decides which one `Ctrl+C` takes).
  Dragging across several rows copies those *hit* rows one per line — never the non-matching
  lines that sit between them in the file, since the panel does not show those; dragging inside
  one row copies just the columns under the band.
  `Edit → Copy all matches` copies every hit line. Its header reads `200 个匹配` (`(已达上限)`
  once the 200 000 cap is hit). The grip strip between the log and the panel drags the split up
  and down, so the panel can be sized to the log you are reading; both ends are clamped
  (54 pt minimum, at most 520 pt or 72% of the window).
- **Opening a file**: `文件 → 打开…` opens a built-in file browser (pure Blood: `std.os.DirFd`
  lists the directory, no external dialog program). It starts in the directory of the file you
  are viewing (or `$HOME`), lists directories first then files, both sorted by name, with
  dot-entries hidden. Click a directory to enter it, `上级` to go back up, click a file to open
  it; the path field above still accepts a typed path so a hidden directory is reachable too.
- **Highlighting**: a hit line gets a faint full-width band and the log text turns bright;
  every occurrence of the query inside a line gets an amber mark sized to the characters it
  covers (counted in display columns, so UTF-8 text such as `处理完成` lines up).
- **Character-level selection**: the selection is a pair of byte offsets (`anchor` / `caret`),
  so it starts and ends anywhere inside a line. Drag to select, Shift+click to extend, double
  click to take the word under the pointer, triple click to take the whole line, `Ctrl+A` for
  everything. The band on screen is drawn per line from the selection's display columns, and
  runs to the window edge while the selection continues below. `Ctrl+C` copies exactly the
  selected bytes. `Edit → Copy all matches` copies every hit line instead.
- **Editing**: a document up to 256 MB becomes editable: the mapping is copied into an owned
  buffer the first time you type. Type to replace the selection, `Backspace` / `Delete`, arrow
  keys / `Home` / `End` / `PageUp` / `PageDown` (with Shift to extend), `Ctrl+Z` / `Ctrl+Shift+Z`
  to undo and redo, `Ctrl+V` / `Ctrl+X` for the clipboard, and `Ctrl+S` (or 文件 → 保存) to write
  the buffer back. Saving writes a temporary next to the target and renames it into place, so a
  failure never leaves a half-written file. Every edit rebuilds the line index, so the gutter,
  the search hits and the match panel stay consistent with the text. Larger files stay
  read-only, which is what keeps opening a multi-GB log instant.
- **Caret and IME**: clicking the log gives it keyboard focus — a caret is drawn on its line and
  typing goes in. Chinese input works there too: the composition text is drawn in the accent
  colour at the caret until the IME commits it. While the log view has focus it takes the
  editing keys; `PageUp` / `Home` / `↑` / `↓` scroll the view when it does not.
- **Zoom**: `Ctrl+=` / `Ctrl+-` / `Ctrl+0`, Ctrl + the wheel (two notches per point), or the
  size row in Settings. The row height, the gutter, the mark rectangles and the hit panel all
  follow the font size, from 8 to 28 points.
- **Themes and fonts**: `设置` offers six palettes (Midnight, Light, Nord, Gruvbox, Solarized,
  Monokai — the Light one also tells the native window chrome to go light) and seven monospace
  families, CJK-capable ones first: Sarasa Mono SC, Noto Sans Mono CJK SC, Noto Sans Mono,
  DejaVu Sans Mono, Liberation Mono, Ubuntu Mono, FreeMono. The size row is the same zoom as
  the keys above.

### Keys

| Key | Action |
| --- | --- |
| `Ctrl+F` | Focus the search field. |
| `Ctrl+C` / `Ctrl+V` / `Ctrl+X` | Copy / paste / cut the selection. |
| `Ctrl+A` | Select the whole file. |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / redo. |
| `Ctrl+S` | Save. |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Zoom in / out / reset. |
| `PageUp` / `PageDown` | Move about one viewport (moves the caret when the log has focus). |
| `Up` / `Down` | Move one row (moves the caret when the log has focus). |
| `Home` / `End` | Top / bottom of the file (line start / end when the log has focus). |
| Shift+arrows | Extend the selection. |
| `F11` | Toggle full screen (also View → Full Screen). |
| `Ctrl+Q` / `Esc` | Quit / close the open panel. |
| Wheel | Scroll the log (over the log) or the matches (over the panel). |
| Ctrl + Wheel | Zoom in / out. |
| Drag any window edge | Resize the window. |
| Drag the empty menu bar | Move the window. |
| `−` / `□` / `✕` at the top right | Minimize / maximize-restore / close. |
| Drag / Shift+click | Select any character range. |
| Drag the divider | Resize the match panel up or down. |
| Double / triple click | Select the word / the whole line. |

`F11`, or 视图 → 全屏, toggles full screen. Leaving full screen asks for
the pre-full-screen window size back: a Wayland compositor answers `unset_fullscreen` with
`configure(0, 0)`, i.e. "pick your own size", which the toolkit shell leaves alone, so without
the explicit `set_logical_size` the window would keep the full-screen viewport and look gone.

### Moving and resizing the window

This GNOME/Wayland session exposes no `xdg-decoration`, so the compositor draws no frame and no
title bar: there is no border to grab, and a client that wants its window moved or stretched has
to ask for it. Both requests are missing from the published `ui` package, so `vendor/ui` is a
copy of it patched with `blood_ui_toplevel_drag` (Wayland `xdg_toplevel_move` /
`xdg_toplevel_resize`, using the serial of the pointer press that is still held).

On that, the app draws its own handles:

- a 6pt invisible strip along each of the **four** window edges. Hovering one sets the resize
  cursor; pressing one asks the compositor to run the interactive resize of that edge, so the
  window follows the pointer the way any decorated window would (and the compositor enforces the
  420×240 pt minimum asked for at window open).
- three dots in the bottom-right corner as the "drag me" tell.
- the empty middle of the **menu bar** is the move handle: dragging it asks the compositor for an
  interactive move.

Everything reflows with the window: the log view and the match panel split the remaining height
and both recompute how many rows are on screen.

### Chinese support

The UI text is Chinese, and the log view handles CJK text properly:

- The default face is a CJK monospace family (Sarasa Mono SC, then Noto Sans Mono CJK SC); it is
  registered into `ui.FACE_USER` before the first frame, because the Linux text backend refuses
  to overwrite a system slot such as `FACE_MONO`, and its built-in fallback has no CJK glyphs.
- Column arithmetic counts **display columns**, not bytes: `doc.scalar_cols` maps East-Asian
  Wide/Fullwidth, Hangul, Kana, fullwidth forms and emoji to 2 columns, combining marks and
  zero-width joiners to 0. `doc.col_of` and the UI's `adv_cols` both use it, so a match mark
  under `处理完成` covers exactly the four glyphs it matched and nothing gets clipped.

## Performance

Measured on a 400 MB / 3 149 321-line generated log on this machine (`/tmp/big.log`):

| Step | Time |
| --- | --- |
| Open: mmap + build the line index with a 64-byte-at-a-time `mask64` sweep | **120 ms** |
| Search `ERROR` → 200 000 hit lines (cap reached) | **73 ms** (15 chunks) |
| Search `处理完成` → 200 000 hit lines | **37 ms** (3 chunks) |
| Startup + 4 painted frames (headless render) | **0.21 s** |
| Launch to idle, window mapped (`VmRSS` 537 MB) | **0.62 s** |

Against `kate` (KDE 6 default editor) opening the same file, both measured as "launch to the
point the process stops burning CPU" with the page cache warm:

| | folio | kate |
| --- | --- | --- |
| Load to idle | **0.62 s** | 3.24 s |
| `VmRSS` | **537 MB** | 1349 MB |
| `VmPeak` | 1.3 GB | 2.5 GB |

folio keeps the whole file mapped and never copies it (the RSS is the mapping's resident
pages, not a heap copy); kate loads the file into its document buffer and builds an undo
stack, which is why it costs ~5x the time and ~2.5x the memory on a 400 MB file.

## How it works

`doc.blood` (data layer) holds everything that touches the file:

- `std.os.mmap_ro` maps the file read-only into a `std.ReadMap` — no copy, no read loop.
- `Doc.index` sweeps the mapping once with `std.bytes.mask64`, so newlines are found 64 bytes
  per step; `starts` is the byte offset of every line. A trailing newline ends the last line
  instead of starting an empty one.
- `Doc.line_bounds` / `Doc.line_text` slice a line out of the mapping and decode it lossily,
  cutting on a UTF-8 scalar boundary so a pathological line cannot blow up the frame.
- `Doc.start_search` / `Doc.search_step` scan for the query one chunk at a time. Each chunk
  scans `query.len - 1` bytes past its end so a match straddling the boundary is still found,
  and hits are recorded as line indexes (`hits` is unique and ascending, so `Doc.is_hit_line`
  is one binary search).
- `Doc.selection` folds `anchor` and `caret` (byte offsets) into an ordered range, and
  `Doc.selected_text` hands back exactly those bytes, so a drag, a double click and a `Ctrl+A`
  all mean the same thing to the clipboard. `Doc.sel_cols` turns the range into the display
  columns of one line for the band; `Doc.offset_at` / `Doc.col_of` convert a click back to a
  byte offset.
- `Doc.insert_text` / `Doc.delete_back` / `Doc.delete_fwd` / `Doc.undo` / `Doc.redo_edit` splice
  the owned buffer, record an `EditRec` for undo, and rebuild the line index. Before the first
  edit `Doc` reads the `ReadMap` and never copies it; the edit materialises the buffer once
  (`Doc.begin_edit`), refused past `EDIT_LIMIT` so a multi-GB file stays read-only.
- `list_window` + `clamp_scroll` turn a scroll offset into the rows to realize and the
  anchor's top offset, which is what the `ui.ListAt` handed to `open_list` needs.

`main.blood` (UI layer) is a single window:

- `App` is `@derive(Copy)` and holds three `u64` handles (the document, the UI state, the
  window host). Both the `Doc` and the `Ui` live in `std.hot` boxes because the doc owns
  linear resources (`std.ReadMap`); `draw` and `on` take them out with `box_take`, use them,
  and put them back with `box_put`. The host handle is what the clipboard, the font
  registration and the native chrome theme go through.
- Rows are drawn with `View.paint_rect` (bands, marks, selection) and `View.paint_text` (line
  numbers, line text) on retained-node-free groups, so a frame with 40 visible rows emits 40
  groups and no per-row retained nodes; `skip_text_measure` keeps the host out of the layout
  path.
- Text width is measured once per frame (`measure_text("0000000000", font) / 10`), which
  gives the column width used for the gutter, the mark rectangles, and the row text extents.
- Every overlay is one `ui.Style { overlay: true, blocks_input: true }` scrim that fills the
  window, holds the centred card, and closes on a click; `Esc` closes it through a `View.key`
  binding. The keys are declared inside the root scope, so an open overlay's modal backdrop
  gates them.
- A theme change calls `ui.WindowHost.set_theme(host, light)` so the native window chrome
  follows the palette; a font change registers the family through `ui.WindowHost.font` (which
  bumps the text-measure revision, so the layout reflows on the next frame).

## Layout

```
~/Blood/folio/
  workspace.blood   workspace: the app plus the vendored ui packages
  package.blood     package manifest (dep: ui, from the workspace)
  package.lock      locked dependency versions (the vendored packages are local)
  doc.blood         data layer: mmap, line index, incremental search, windowing,
                     byte selection, editing, undo, save
  doc_tests.blood   data-layer tests (indexing, search, selection, editing, save)
  main.blood        UI layer: draw + messages, themes, fonts, shortcuts, CLI parsing
  ui_tests.blood    UI tests driven by a headless ui.Scene (draw, input, overlays)
  vendor/ui/        copy of the ui toolkit, patched with the Wayland toplevel move/resize
  vendor/…          the ui sibling packages it needs (abi, color, gpu, motion, ui.*)

  assets/folio.svg           app icon (a folio sheet: gutter, amber hit row, caret)
  assets/folio-symbolic.svg  monochrome variant in currentColor
  packaging/folio.desktop    desktop entry (Icon=folio, Exec=folio %f)
  .github/workflows/         ci.yml (check, lint, test) and release.yml (tag -> tarball)
  LICENSE                    MIT
  folio                      built binary (git-ignored)
```

Tests run without a window or GPU:

```sh
blood test                                     # all 54
blood test -k "straddles" --show-output        # one test
```

## License and credits

MIT — see [LICENSE](LICENSE).

Built with [Blood](https://github.com/anomalyco/blood) and its `pkg/ui` toolkit. The toolkit is
vendored under `vendor/` as a workspace member so the window-manager requests it exports
(`xdg_toplevel_move` / `resize` / minimize / maximize) can be added; every other package there is
the upstream one. The `ui` copy is pinned in `workspace.blood`.

Contributions and bug reports: [CONTRIBUTING.md](CONTRIBUTING.md). Reporting something that
looks like a security problem: [SECURITY.md](SECURITY.md). What changed and when:
[CHANGELOG.md](CHANGELOG.md).
