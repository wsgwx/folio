# folio

<p align="center">
  <img src="assets/folio.svg" alt="Folio" width="128" height="128">
</p>

<p align="center">
  <a href="https://awesome-blood.com/"><img src="https://awesome-blood.com/badges/written-in-blood.svg" alt="Written in Blood" width="115" height="20"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
</p>

**Folio** —— 一个能看也能改的文本 / 日志编辑器：几百 MB 的日志秒开、滚动流畅、全文件搜索
不卡窗口；可以像普通编辑器一样拖选任意字符、打字修改、撤销重做、保存回文件。界面为中文，
支持 CJK 等宽字体、缩放、六套主题、边缘拖动改变窗口大小。

(Folio is a log viewer that doubles as a plain text editor, written in
[Blood](https://github.com/anomalyco/blood) with `pkg/ui`. A multi-hundred-MB log opens
instantly, scrolls at a steady frame rate and is searched without freezing the window — and a
document up to 256 MB can be edited in place.)

The name: a *folio* is a leaf of a book or a manuscript page — something you both read and write
on, which is exactly what this is.

## Build

```sh
export PATH="$HOME/.blood/bin:$PATH"
export BLOOD_CC="$HOME/.local/blood-tools/bin/wgpu-clang"   # clang + wgpu-native for pkg/ui

blood check                       # type/ownership check
blood test                        # 62 tests, no GPU or window needed
blood lint                        # 0 findings
blood build folio.main -o ./folio

./folio /var/log/syslog
```

### Install for the desktop

```sh
install -Dm755 ./folio ~/.local/bin/folio
ICON=$HOME/.local/share/icons/hicolor
install -Dm644 assets/folio.svg          "$ICON/scalable/apps/folio.svg"
install -Dm644 assets/folio-symbolic.svg "$ICON/symbolic/apps/folio-symbolic.svg"
install -Dm644 packaging/folio.desktop   "$HOME/.local/share/applications/folio.desktop"
gtk-update-icon-cache -f -t "$ICON" 2>/dev/null || true
```

### Options

| Flag | Meaning |
| --- | --- |
| `--query TEXT` | Start with `TEXT` in the search field and scan for it immediately. |
| `--size WxH` | Window size in points (default `1100x720`). |
| `--theme N` | Start on theme `N` (0 Midnight, 1 Light, 2 Nord, 3 Gruvbox, 4 Solarized, 5 Monokai). |
| `--font N` | Start on font `N` (0 Sarasa Mono SC, 1 Noto Sans Mono CJK SC, 2 Noto Sans Mono, 3 DejaVu Sans Mono, 4 Liberation Mono, 5 Ubuntu Mono, 6 FreeMono). |
| `--zoom PT` | Starting font size in points (default `12.5`). |
| `--panel NAME` | Open with a panel showing: `menu`, `settings`, `open`, `about`. Also freezes input. |
| `--headless-render PNG --frames N` | Paint `N` frames offscreen and write a PNG (no window). |

## Features

- **打开** — `文件 → 打开…` 打开内置文件浏览器（纯 Blood：`std.os.DirFd` 列目录，不调用外部
  对话框程序）。目录在前、文件在后，各自按名称排序，隐藏 `.` 开头的条目；`上级` 返回上一级，
  也可以在上方路径框直接输入路径。
- **查看** — 虚拟列表，每帧只声明屏幕上的几十行，因此 300 万行的文件和 100 行的文件每帧开销
  一样。行号右对齐画在左侧槽里。右侧有竖直滚动条：滑块高度表示当前视口占全文的比例，点空白
  轨道跳到该处，拖滑块连续滚动（滑块不占行宽，用 `pin_x` 贴右边画在列表之上）。
- **搜索** — 对整个文件的原始字节搜索，按 8 MiB 一块、每帧推进一块，所以 400 MB 的文件在扫描
  期间窗口仍然可操作；命中 20 万行后停止并在面板标出 `(已达上限)`。`上一个` / `下一个` 跳转
  匹配行。搜索框内可以拖选文本（按住拖动选中一段，一次 Backspace 删掉整段）。
- **匹配面板** — 每个含查询的行一行（行号 + 该行文本）。点一行把日志滚到那一行并选中。面板有
  自己独立的字符级选区（与日志选区互不干扰，最后一次按下决定 `Ctrl+C` 取哪边）：拖选片段、
  双击选词、三击选整行；跨多行拖动只复制这些**命中行**，不会带上文件里夹在中间的非命中行。
  上下分隔条可拖动调整面板高度。
- **高亮** — 命中行有整行底纹、文字变亮；行内每一处匹配有琥珀色 mark，宽度按**显示列**计算，
  所以 `处理完成` 这类 UTF-8 文本也能对齐。
- **编辑** — 256 MB 以内的文档可编辑：第一次输入时把映射复制成自有缓冲区，之后 `Ctrl+Z` /
  `Ctrl+Shift+Z` 撤销重做，`Ctrl+S` 写回。保存先写临时文件再 rename，失败不会留下半个文件。
  更大的文件保持只读，这正是多 GB 日志能秒开的原因。
- **中文输入** — 日志视图获得焦点后显示光标，输入法组字文本按强调色画在光标处；CJK 等宽字体
  默认注册为显示字体，列宽按显示列计算（宽字符 2 列、组合符 0 列）。
- **外观** — 六套主题（Midnight / Light / Nord / Gruvbox / Solarized / Monokai）与七种等宽
  字体（优先 CJK 可用的 Sarasa Mono SC、Noto Sans Mono CJK SC）；字号 8–28 pt，`Ctrl+=` /
  `Ctrl+-` / `Ctrl+0` 或 Ctrl+滚轮调整，行高、行号槽、mark 与面板一并跟随。选定字体缺字时按字
  回退到 DejaVu Sans → Noto Sans CJK SC → Noto Color Emoji，所以像 DejaVu Sans Mono 这种只带
  拉丁字的字体也不会把中文显示成方块；布局测量用同一条回退链，按钮不会因宽度不足被截断。
- **窗口** — GNOME/Wayland 不提供 `xdg-decoration`（无边框、无标题栏），所以应用自己画了把手：
  四条边各有 6 pt 的透明拖拽条（拉伸）、菜单栏空白处可拖动窗口、右上角 `−` `□` `✕` 分别是最小化、
  最大化/还原、关闭。这些动作都只是向合成器发出的请求。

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
| `F11` | Toggle full screen. |
| `Ctrl+Q` / `Esc` | Quit / close the open panel. |
| Wheel / Ctrl + Wheel | Scroll (or the matches over the panel) / zoom. |
| Drag an edge / the menu bar | Resize / move the window. |
| `−` / `□` / `✕` at the top right | Minimize / maximize-restore / close. |
| Drag / Shift+click / double / triple click | Select a range / extend / word / line. |
| Drag the divider | Resize the match panel. |

## Performance

Measured on this machine (6 cores, 38 GB RAM, Ubuntu, page cache warm) on a **400 MB /
3 149 321-line** log. folio's numbers come from `FOLIO_BENCH=/path/to/log blood test -k timing
--show-output`, which calls exactly what the UI calls and prints the timings.

| Step | Time |
| --- | --- |
| Open: `mmap` + build the line index | **118 ms** |
| Search `ERROR` → 200 000 hit lines (cap reached) | **75 ms** |
| Search a string that is not in the file (full scan) | **136 ms** |
| 1 000 frames of the virtual list | **10 ms** |
| Startup + 4 painted frames (headless render) | **0.32 s** |

Same file opened in a window, same measurement for both (launch, then poll `/proc` until the
resident set stops growing):

| | folio | kate 25.12.3 |
| --- | --- | --- |
| Loaded and usable | **0.9 s** | 4.1 s |
| Peak `VmRSS` | 533 MB | 1 318 MB |
| Private heap (`RssAnon`) | **48 MB** | 1 136 MB |

kate loads the whole document into its own buffer (plus undo stack and syntax state) — its RSS is
mostly its own memory. folio maps the file read-only and builds only an index (`u64` per line:
25 MB for 3.1 M lines); what it shows is read straight out of the mapping, so the 533 MB `VmRSS`
is mostly shared page cache, reclaimable at any moment. The **48 MB** `RssAnon` is what folio
actually allocated, and it does not grow with the file.

| File | Lines | Open + index |
| --- | --- | --- |
| 3 MB | 23 216 | 1 ms |
| 98 MB | 1 320 486 | 32 ms |
| 400 MB | 3 149 321 | 118 ms |

## Development

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — 数据层与 UI 层怎么实现、窗口把手为什么存在、
  图标怎么栅格化。
- [CONTRIBUTING.md](CONTRIBUTING.md) — 改动前要跑的检查，以及项目约定。
- [SECURITY.md](SECURITY.md)、[CHANGELOG.md](CHANGELOG.md)。

## License

MIT — see [LICENSE](LICENSE). Built with [Blood](https://github.com/anomalyco/blood) and its
`pkg/ui` toolkit, vendored under `vendor/` as a workspace member so the window-manager requests
it exports can be added.
