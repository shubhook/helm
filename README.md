# Helm

[![CI](https://github.com/shubhook/helm/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/shubhook/helm/actions/workflows/ci.yml)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](#license)

Helm is a native Rust code editor for macOS. The v1 targets are a cold start under 200 ms, full language-server support for TypeScript, JavaScript, Go and Rust, and coding agents hosted over the [Agent Client Protocol](https://agentclientprotocol.com). It has no Electron and no Node runtime.

Coding agents write Helm's code. The maintainer, Khakha, approves each task's spec and tests, then reviews every PR. Every check a machine can run lives in the repo and CI, so an agent can't pass by weakening its grader. [How Helm gets built](#how-helm-gets-built) explains the loop.

## Status

Phase 1 of 8, the headless text core, is code-complete. Phase 2 adds the window, so today there is no app to run. What exists is the editing engine that the window will drive, tested without a GPU:

- `helm-text`: a rope buffer behind Helm's own trait, with byte, char, line and UTF-16 offsets, transactions across several buffers, undo and redo, snapshots for worker threads, and line-ending and BOM preservation.
- `helm-editor`: selections and multiple cursors, a command registry, a keymap engine with modes, VS Code bindings with VS Code's undo grouping, and Vim's normal, insert and visual modes with motions, operators, counts, text objects, registers, `.` repeat and `:w` `:q` `:e`.

The two crates have 12,600 lines of source and 19,500 lines of tests. The tests include property tests, such as N cursors typing giving the same text as N single edits, and an oracle that checks random Vim motions against a plain-string model of Vim's rules. Agents measured those rules by running Vim 9.1, and the `vim` module docs list each place Helm still differs. CI runs the tests on macOS and Linux.

| Phase | Scope | State |
| --- | --- | --- |
| 0. Foundations | Workspace, CI, license checks, agent instructions, benchmark harness | Done |
| 1. Headless core | Rope, transactions, undo, multi-cursor, commands, VS Code and Vim keymaps | Code-complete, gate not yet ruled on |
| 2. Window and rendering | GPUI window, text shaping, scrolling, input and IME, open, edit and save one file | Next |
| 3. Syntax | tree-sitter highlight, indent, fold and outline | |
| 4. Project | File tree, fuzzy finder, project search, tabs, splits, large files | |
| 5. Language servers | TS, gopls, rust-analyzer | |
| 6. Terminal and git | Integrated terminal, git gutter, status and diff | |
| 7. Agents | ACP client, agent panel, multi-file diff review, one-undo apply | v1 |

v1 is done when Khakha works in Helm for a week instead of VS Code. The requirements are in [docs/prd.md](docs/prd.md), the plan in [docs/plan.md](docs/plan.md), and the research behind both in [docs/research.md](docs/research.md).

## Speed

A fast editor is the point of Helm, so CI gates speed on every PR. The bench job runs each benchmark on the PR's base commit and on its head, alternating for three rounds on one runner. It fails the PR if the head's fastest median is more than 5% slower than the base's ([budgets.toml](crates/helm-bench/budgets.toml)). Shared runners are too noisy for fixed millisecond limits, so no PR is compared with an older run.

Some of main's numbers, as criterion medians per iteration from CI's `bench-record` job at commit [`bc495ec`](https://github.com/shubhook/helm/actions/runs/46264206860) on `ubuntu-latest`. All of them run on a 10 MiB text of mixed ASCII, accented, CJK and emoji lines:

| Benchmark | What one iteration does | Median |
| --- | --- | --- |
| `text/insert_middle_10mb` | Insert 6 chars in the middle of the rope | 3.6 µs |
| `text/byte_to_line_10mb` | 1,024 byte-to-line lookups | 128 µs |
| `snapshots/snapshot_1024x_10mb` | 1,024 snapshots for worker threads | 16.7 µs |
| `typing/type_100_chars_undo_10mb` | Type 100 chars with VS Code keys, then undo | 115 µs |
| `typing/type_10_chars_undo_1000_cursors_10mb` | Type 10 chars at 1,000 cursors, then undo | 11.2 ms |
| `vim/dd_undo_1000_cursors_10mb` | Vim `dd` at 1,000 cursors, then undo | 2.8 ms |

All 32 benchmarks are in [baselines/main.toml](crates/helm-bench/baselines/main.toml). The end-to-end budgets, such as keypress to pixel under 5 ms and memory under 100 MB, need a window. They get their first measurements in Phase 2.

## How Helm gets built

Each task is a file in [tasks/](tasks/), and the file is the agent's whole brief. One task goes through these steps:

1. An agent drafts the spec: the task file, the public interface with `todo!()` bodies, and acceptance tests marked `#[ignore]`. Khakha answers its open questions and approves it.
2. A second agent implements it in a clean checkout. Without Khakha's written grant, the only change it may make to the spec's tests is deleting the `#[ignore]` lines.
3. CI runs fmt, clippy with warnings as errors, the tests on macOS and Linux, `cargo-deny` for licenses and advisories, and the speed gate.
4. A protected-paths check fails any PR that touches a task spec, an existing test, a benchmark or a budget, unless Khakha labels it. The paths are listed in [.github/protected-paths.txt](.github/protected-paths.txt).
5. A council of three agents in different CLIs reviews the PR. Each gives a score and a verdict, and the PR goes round until all three are satisfied. Then Khakha reviews and merges.

Every agent reads the same [AGENTS.md](AGENTS.md). [docs/plan.md](docs/plan.md#how-agents-do-the-work) has the full process.

## Architecture

One Cargo workspace of ten crates. Only `helm-ui` knows a window exists, so everything below it is tested headless. Each layer depends only on the layers below it.

```
helm            the binary: startup, settings file, wiring the crates together
  │
helm-ui         GPUI views: editor, tabs and splits, file tree, finder,
  │             terminal and agent panels
  │
- - - - - - - - no window below this line: everything below is tested headless - - - -
  │
helm-editor     cursors, multi-cursor, selections, commands, keymap (VS Code and Vim modes)
  │
services, run on worker threads against buffer snapshots:
  helm-syntax    tree-sitter: highlight, fold, indent, outline
  helm-lsp       LSP client: lazy start, one server per root, idle shutdown
  helm-project   files, watching, search, git, large files
  helm-terminal  PTY and emulator, capped scrollback
  helm-agent     ACP client, edit transactions
  │
helm-text       rope behind a Helm trait (ropey), transactions, undo, snapshots,
                UTF-16 offsets
```

`helm-text` and `helm-editor` have code. `helm-bench` holds the benchmarks and the `bench-compare` gate, and isn't shipped. The `helm` binary only prints its version, and the other six crates are empty until their phase.

## Building and testing

You need macOS or Linux and [rustup](https://rustup.rs). Rustup reads [rust-toolchain.toml](rust-toolchain.toml) and installs the pinned toolchain with `rustfmt` and `clippy`.

```sh
cargo build --workspace
cargo test --workspace --locked
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo deny --all-features --locked check
cargo bench -p helm-bench --locked
```

A local `cargo bench` run shows that the benchmarks build and run. Only CI's same-runner comparison gates speed.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). To report a security problem, see [SECURITY.md](SECURITY.md).

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option. `cargo-deny` blocks copyleft dependencies, and agents copy no code from Zed's editor crates (GPL) or Helix (MPL-2.0).
