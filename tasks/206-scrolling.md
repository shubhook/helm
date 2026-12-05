# T-206: Scrolling, keeping the cursor in view, Page Up and Page Down

After: T-205.

## Goal

The editor view scrolls with the trackpad and mouse wheel, smoothly by pixels, clamped at both ends of the file. When a command moves the primary cursor out of view, the view scrolls just enough to show it. Page Up and Page Down move the cursor by one viewport of lines and scroll with it.

PRD: NF-2 (the scrolling T-213 measures frame time over).

## Crates and public interface

Crates: `helm-ui`.

Changes below `helm-ui`: none. Page Up and Page Down are `helm-ui` commands (`ui.page_up`, `ui.page_down` and their `select_` forms), registered and bound as T-205 set up. Each repeats T-107's `Motion::Down` or `Motion::Up` through `Editor`'s cursor methods, once per line of the viewport's height, so goal columns carry through as they do for the arrow keys. T-107's cursor commands take no count, and Vim's counted `vim.down` settles cursors onto normal-mode positions, which is wrong in VS Code mode, so repeating is the only route with no `helm-editor` change. At 60 lines and one cursor that is 60 line lookups per key. VS Code's own keymap has no Page Up binding today, so `helm-ui` binds `pageup` and `pagedown` on its copy with `Keymap::bind`.

What `helm-ui` adds:

- **Scroll state**, with no GPUI type: a top line and a pixel offset into it. Applying a pixel delta moves both, keeps sub-pixel remainders so small trackpad deltas add up (the spike rounded each delta and dropped the rest), and clamps so the first line can't go below the top and the last line can't go above the bottom of the viewport.
- **Keep in view**: after each dispatch, if the primary selection's head moved outside the viewport, scroll the least amount that puts it one line inside the edge. A head that was already visible never scrolls the view.
- **The GPUI side**: `on_scroll_wheel` with `ScrollDelta::pixel_delta`, the API the spike used, converting line-based wheel deltas with the line height.

Only visible lines are shaped and read, as in T-204, so scrolling cost doesn't grow with the file.

## Acceptance tests

| File | What it proves |
| --- | --- |
| `crates/helm-ui/tests/scroll.rs` (new, every platform) | Pixel deltas up and down, deltas smaller than a pixel adding up, clamping at the top and the bottom, a file shorter than the viewport never scrolling, and a resize keeping the top line. Keep in view for a head above, below and inside the viewport, and for the empty last line. |
| `crates/helm-ui/tests/scroll_view.rs` (new, macOS only, GPUI test support) | On the T-203 fixture: `cmd-down` scrolls so the last line shows. `cmd-up` returns to the top. Page Down from the top moves the cursor one viewport down and scrolls by one viewport, and Page Up undoes it. Shift-Page Down selects. Simulated scroll-wheel events move the view and not the cursor. |

Each test carries `#[ignore = "T-206: not implemented yet"]` in the spec PR.

## Performance budget

Add one benchmark to a new file `crates/helm-bench/benches/ui_scroll.rs`, group `ui_scroll`: `ui_scroll/scroll_10k_by_pixels`, which applies 1,000 small pixel deltas to the scroll state and runs T-204's layout for each, on the fixture. No target; gated by the default 5%.

NF-2's frame time is measured in T-213. The spike gives no frame-time number to rely on.

## Out of scope

- Vim's viewport keys (`ctrl-d`, `ctrl-u`, `ctrl-f`, `ctrl-b`, `H`, `M`, `L`, `zz`). They need the viewport in `helm-editor`'s `CommandContext`, which is a `helm-editor` change for a later task.
- Scroll bars, a minimap, momentum tuning beyond what the platform sends, and horizontal scrolling (long lines run off the right edge until a later task).
