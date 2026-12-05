# T-204: Editor view: shaped visible lines, cursors and selections

After: T-201.

## Goal

`helm-ui` draws one buffer: the lines that fit in the window, shaped with GPUI's text system, with every cursor and every selection of an `Editor`, tabs expanded and wide characters measured. Only visible lines are read from the rope and shaped, so a 10 MB file draws as fast as a 10-line one. The view reads; it doesn't take input yet.

PRD: NF-2 (shaping only what is visible is what keeps scrolling frames short).

## Crates and public interface

Crates: `helm-ui` (the implementation) and `helm-bench` (a new benchmark file and its `[[bench]]` entry only).

Changes below `helm-ui`: none. The view reads `helm_text::TextBuffer` (`line`, `line_to_byte`, `byte_to_line` and the chunk reader) and `helm_editor::Editor::selections`.

`helm-ui` gets two layers:

- **Layout**, with no GPUI type in it, built on every platform: given a line height, a viewport height, a scroll position in lines and pixels, and the buffer's line count, it says which lines are visible. Given a line's text and a tab width, it turns a byte column into a display column and back, with tabs to the next stop and East Asian wide characters and emoji as two columns. Given the selections and the visible range, it gives each selection's pieces per visible line as byte ranges, with the empty last line and CRLF handled (a selection never draws half a CRLF). This layer is public inside `helm-ui` for its own tests and benchmarks and is the part Linux builds and tests.
- **The view**, macOS only: a GPUI element that runs the layout, shapes each visible line with `Window::text_system().shape_line` and `TextRun`, paints it with `ShapedLine::paint`, and places cursors and selection rectangles from `ShapedLine::x_for_index`. These are the APIs the spike drew Menlo text, Japanese and emoji with. The view keeps shaped lines between frames keyed by line index and the buffer's `Version`, and reshapes a line only when the version changes or it scrolls into view.

The font, size, colours and tab width are constants in `helm-ui` until ST-1 and ST-2 bring settings and themes. The cursor is a 2 px bar. T-211 adds Vim's shapes.

When `helm` is given a path, the view shows the buffer T-203's path argument loads, once it arrives. That needs no change to `helm`.

## Acceptance tests

| File | What it proves |
| --- | --- |
| `crates/helm-ui/tests/layout.rs` (new, every platform) | Visible lines for offsets at the top, middle and end of a 10,000-line text, a viewport taller than the text, and a partly visible last row. Display columns for ASCII, tabs at each stop position, é, 中 and 😀, and back from a display column inside a wide char or tab to the byte before it. Selection pieces across LF and CRLF lines, a selection ending on the empty last line, a backwards selection, several selections on one line and over several lines, and a selection wholly outside the viewport giving nothing. |
| `crates/helm-ui/tests/view.rs` (new, macOS only, GPUI test support) | Drawing a 10,000-line buffer reads and shapes only the visible lines plus at most one line above and below. Drawing twice with no change shapes nothing the second time. An edit on one visible line reshapes that line only. `to_string` and `slice` over the whole buffer are never called (checked with a counting wrapper over `TextBuffer`). |
| Review | Every GPUI type stays inside `helm-ui`'s macOS modules. |

Each test carries `#[ignore = "T-204: not implemented yet"]` in the spec PR.

## Performance budget

New benchmark file `crates/helm-bench/benches/ui_layout.rs`, group `ui_layout`, which runs on Linux because the layout layer has no GPUI type:

| Benchmark id | What one iteration does | Target |
| --- | --- | --- |
| `ui_layout/visible_lines_10k` | Layout for one 60-line viewport at the middle of the T-203 fixture, with display columns for every visible line | none |
| `ui_layout/selections_1000_cursors_10k` | Selection pieces for 1,000 cursors spread through the fixture, for the same viewport | none |

Gated by the default 5%. `helm-bench` depends on `helm-ui` for this, which on Linux builds without GPUI (T-201).

Shaping time isn't benchmarked here because it needs the window. T-213 measures it as part of NF-2's frame time. The spike gives no frame time to lean on: it shaped visible rows only and drew without visible stalls, but measured nothing per frame.

## Out of scope

- Keyboard input: T-205. Scrolling beyond a fixed position: T-206. Mouse: T-210.
- Syntax colours (Phase 3), the gutter and line numbers, soft wrap (not in the PRD), ligatures, and font fallback settings.
- Goal columns in display columns. `helm-editor`'s goal column counts chars (T-107), so moving up and down past a wide character or a tab lands a column off from what the eye expects. Fixing that needs a measure passed into `helm-editor`, a later `helm-editor` task.
