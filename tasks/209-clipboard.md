# T-209: Cut, copy and paste with the macOS clipboard

After: T-208.

## Goal

`cmd-x`, `cmd-c` and `cmd-v` work with the system clipboard and keep every byte, and `helm-ui` carries out T-109's `Request::SetClipboard` and keeps the `Session`'s clipboard registers current, so Vim's `"+y` and `"+p` share the same clipboard once T-211 turns Vim on.

PRD: ED-1 (a 1 MB round trip keeps every byte).

## Crates and public interface

Crates: `helm-ui`.

Changes below `helm-ui`: none for this task's scope. Pasting one piece per cursor (copy from three cursors, paste at three cursors) needs `Editor` to insert a different text at each selection, which it can't today: `Editor::insert` types one text at every cursor. That is a later `helm-editor` task, listed in out of scope.

What `helm-ui` adds:

- **Three commands**, `ui.cut`, `ui.copy` and `ui.paste`, registered and bound to `cmd-x`, `cmd-c` and `cmd-v` on `helm-ui`'s copy of the VS Code keymap, as T-205 set up.
  - Copy joins the text of every non-empty selection, in order, with the editor's `FileFormat::newline`, and pushes `Request::SetClipboard` with it. With only empty selections, it copies each cursor's whole line, line break included, as VS Code does.
  - Cut is copy, then `Editor::delete_backward`, which deletes non-empty selections as one transaction. With only cursors, cut first sets each cursor's whole line as its selection with `Editor::set_selections`, so undo puts back those line selections rather than the cursors. Getting the cursors back needs `Editor` to delete given ranges, a `helm-editor` change left out here.
  - Paste reads the clipboard and types it at every cursor through `Editor::insert`, replacing selections, as one undo step. It calls `Editor::end_undo_group` before and after the insert, which is how T-112 makes a paste its own step between two runs of typing. The text goes in exactly as it came: line breaks are not converted to the file's style, since ED-1's round trip and T-109's "pastes keep their bytes" rule both need the bytes unchanged (open question 1).
- **Carrying out `Request::SetClipboard`** writes the text to the general pasteboard through GPUI's clipboard API, as plain UTF-8 text, then calls `Session::set_clipboard` with the same text so T-109 knows Helm wrote it.
- **Keeping the clipboard registers current.** `helm-ui` reads the pasteboard and calls `Session::set_clipboard` when the window becomes key, and before running `ui.paste` **(guess: GPUI 0.2.2 exposes no pasteboard change count, so Helm can't notice another app's write while Helm stays focused; a clipboard manager writing in the background would go unseen until the next focus change. If GPUI does expose a change count, the PR uses it instead)**. Reading the pasteboard on every key is ruled out by NF-1.

Clipboard reads and writes run on the UI thread. They are in-memory calls to the pasteboard server, not file IO, so NF-9 allows them **(guess)**; a 1 MB copy is timed below.

## Acceptance tests

| File | What it proves |
| --- | --- |
| `crates/helm-ui/tests/clipboard.rs` (new, macOS only, GPUI test support with its test clipboard) | A 1 MB text with LF, CRLF, lone CR, every char width and a BOM char round-trips through copy and paste byte for byte (ED-1). Copy of several selections joins them with the file's newline, LF and CRLF. Copy and cut with only cursors take whole lines. Cut undoes in one step and restores the selections. Paste replaces selections and types at every cursor, and undoes in one step. `Request::SetClipboard` sent directly writes the clipboard and calls `set_clipboard`. A clipboard changed outside Helm is seen after the window becomes key and before a paste. |
| `crates/helm-ui/tests/clipboard_manual.md` (new) | Copy from Helm into TextEdit and back, from Safari into Helm, and a 1 MB paste from another app, checked by Khakha, on Khakha's Mac. |

Each test in `clipboard.rs` carries `#[ignore = "T-209: not implemented yet"]` in the spec PR.

## Performance budget

None gated. The PR reports, labelled local, the time of a 1 MB copy and a 1 MB paste from key to buffer change, so Khakha can see whether a large paste blocks a frame. No spike number applies: the spike didn't use the clipboard.

## Out of scope

- **One piece per cursor.** VS Code pastes line `i` of the clipboard at cursor `i` when the counts match. T-109's registers already hold one piece per cursor for Vim. For VS Code this needs an `Editor` method that inserts a text per selection: a `helm-editor` task after T-109, which waits for the `helm-editor` chain.
- Rich text, images and file URLs on the clipboard. Helm reads and writes plain text only.
- `clipboard=unnamed` (Vim's unnamed register following the clipboard): a later setting, as T-109 says.

## Open questions for Khakha

1. **Line breaks on paste (default: kept as they are).** VS Code converts pasted line breaks to the file's style. T-104 left that conversion to `helm-editor`; T-109 then chose to keep pasted bytes for ED-1 and Vim. Should VS Code mode convert, and if so in `helm-editor` (a later task) or here?
2. **Seeing outside clipboard writes while focused.** Is "on focus and before paste" enough for Vim's `"+p`, which reads the `Session` without going through `ui.paste`? If not, `helm-ui` could also refresh before any key in a mode where `"` is pending, which T-109's `KeyState::register` exposes.
