# How folio works

Notes on the internals: the data layer, the UI layer, and the two Blood-specific tricks the
window needs. Nothing here is required to use folio; it is what you read before changing it.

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
  bench_tests.blood timings for open/index/search/per-frame work (skipped unless
                     FOLIO_BENCH=/path/to/log names a file)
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
blood test                                     # all 62
blood test -k "straddles" --show-output        # one test
```

## Data layer and UI layer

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

## The icon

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

## Window handles and GNOME/Wayland

This session exposes no `xdg-decoration`, so the compositor draws no frame and no title bar:
there is no border to grab, and a client that wants its window moved or stretched has to ask for
it. Both requests are missing from the published `ui` package, so `vendor/ui` is a copy of it
patched with `blood_ui_toplevel_drag` (Wayland `xdg_toplevel_move` / `xdg_toplevel_resize`,
using the serial of the pointer press that is still held).

On that, the app draws its own handles:

- a 6pt invisible strip along each of the **four** window edges. Hovering one sets the resize
  cursor; pressing one asks the compositor to run the interactive resize of that edge, so the
  window follows the pointer the way any decorated window would (and the compositor enforces the
  420x240 pt minimum asked for at window open).
- three dots in the bottom-right corner as the "drag me" tell.
- the empty middle of the **menu bar** is the move handle: dragging it asks the compositor for an
  interactive move.

Leaving full screen asks for the pre-full-screen window size back: a Wayland compositor answers
`unset_fullscreen` with `configure(0, 0)`, i.e. "pick your own size", which the toolkit shell
leaves alone, so without the explicit `set_logical_size` the window would keep the full-screen
viewport and look gone.

## CJK text

- The default face is a CJK monospace family (Sarasa Mono SC, then Noto Sans Mono CJK SC); it is
  registered into `ui.FACE_USER` before the first frame, because the Linux text backend refuses
  to overwrite a system slot such as `FACE_MONO`, and its built-in fallback has no CJK glyphs.
- Column arithmetic counts **display columns**, not bytes: `doc.scalar_cols` maps East-Asian
  Wide/Fullwidth, Hangul, Kana, fullwidth forms and emoji to 2 columns, combining marks and
  zero-width joiners to 0. `doc.col_of` and the UI's `adv_cols` both use it, so a match mark
  under `处理完成` covers exactly the four glyphs it matched and nothing gets clipped.

## Patches to the vendored toolkit

`vendor/ui` is upstream `pkg/ui` plus what folio needs that the published package does not do.
Each is small, labelled in the source, and listed here so an upstream rebase is mechanical:

1. **Toplevel move/resize** (`linux/shell_linux.c`) — `blood_ui_toplevel_drag` asks the compositor
   for an interactive move or edge resize. The whole window-handle scheme rests on it.
2. **A fallback chain instead of one fallback face** (`linux/text_linux.c`, `linux/wgpu_linux.c`) —
   upstream resolved a single fallback (`DejaVu Sans`, else `Noto Sans`, neither of which has CJK)
   and tried it only for missing glyphs. `UiText.fallback` is now an ordered list (`FALLBACK_MAX`
   entries: DejaVu Sans, Noto Sans CJK SC, Noto Color Emoji) and `Shaped.fb_ix` records which face
   drew a glyph, so a Latin-only app face (DejaVu Sans Mono, Liberation Mono, …) still renders
   Chinese labels. `ui_text_measure` (the width the layout measures, in `wgpu_linux.c`) walks the
   same chain — without that a button sized for its own label got clipped, because the width came
   from the fallback-less face while the glyphs came from the CJK one. The shape cache key covers
   the whole chain, so a run shaped with one chain is never answered from another.
3. **Drag-selection inside a single-line field** (`step.blood`, `slab/field.blood`) —
   `ui.Input.Move` routed only to `eph.drag` (a `DragGrip`) and never extended a field's
   selection, so the search box could not be dragged over and a range had to be deleted one
   character at a time. `field_ptr_offset` factors the hit-test out of `place_field_hit`, and
   `extend_field_hit` keeps the press's anchor while the caret follows the pointer. `step.blood`
   calls it in `Input.Move` whenever a press is still held on a single-line field.
