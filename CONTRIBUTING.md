# Contributing

Thanks for taking a look. This is a small, single-purpose tool, so the most useful contributions
are bug reports and small fixes.

## Before you change anything

Folio needs Blood `0.0.25` and a Clang that can build `pkg/ui`'s native host:

```sh
export PATH="$HOME/.blood/bin:$PATH"
export BLOOD_CC="$HOME/.local/blood-tools/bin/wgpu-clang"   # clang + wgpu-native for pkg/ui
```

Read [AGENTS.md](AGENTS.md) first — it is what a coding agent gets, and it names the commands and
the two files the language cares most about (`doc.blood`, `main.blood`). Then
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the two layers fit together and why the
window handles exist.

## The loop

```sh
blood check                       # types, ownership, services
blood lint                        # the project's own files must stay at 0 findings
blood test                        # 58 tests, no GPU and no window needed
blood build folio.main -o ./folio
```

`./folio --headless-render out.png --frames 4 --lock <file>` paints a frame offscreen, which is
how the UI is checked without a display. Headless input is scripted, so pass `--lock` when the
picture is the point.

## House rules

- **Blood only.** Everything the app runs is Blood; the only C is the vendored `pkg/ui` toolkit
  the language ships. Do not reach for an external program (a file dialog, a pager, a shell)
  where a Blood routine can do the job — the open dialog lists directories through
  `std.os.DirFd` for exactly that reason.
- **Tests come with the change.** `blood test` is the contract: a data-layer change belongs in
  `doc_tests.blood`, a UI change in `ui_tests.blood`. Tests never need a GPU or a window.
- **Keep `vendor/` a pinned copy.** The toolkit is vendored so the window-manager requests
  (`xdg_toplevel_move` / `resize` / minimize / maximize) can be added. A change there should be
  small, commented, and noted in `workspace.blood`.
- **Match the surrounding style.** Blood's own conventions: no `let mut`, `namespace` per file,
  `Option.Some` rather than bare `Some`, one sentence of *why* in the comments where the answer
  is not obvious from the code.
- **Do not commit build output.** `/folio` and `.blood/` stay out of Git (see `.gitignore`).

## Reporting a bug

Say what you opened (or attach a small file), what you did, and what you expected to see. If it
involves a redraw or a control, the size of the window (`--size WxH`), the theme and the font
size narrow it down fast.
