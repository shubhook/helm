# Changelog

Helm has no release yet. This file lists what merged to main, by phase and task. Task files are in [tasks/](tasks/), and the phases are in [docs/plan.md](docs/plan.md#roadmap).

## Unreleased

### Phase 1: headless core

- T-112: VS Code typing groups into undo steps. A pause of one second, a cursor move, a switch between typing and deleting, a newline or a paste starts a new step. ([#46](https://github.com/shubhook/helm/pull/46) spec, [#49](https://github.com/shubhook/helm/pull/49))
- T-114: Bracket text objects scan at most 1 MiB each way, repeated visual bracket objects grow to the next pair out, and escaped quotes follow Vim's backslash rule. ([#45](https://github.com/shubhook/helm/pull/45))
- T-111: Fixes for the open council findings on T-108. ([#41](https://github.com/shubhook/helm/pull/41))
- T-109: Vim text objects, registers, `.` repeat, counted inserts and `:w` `:q` `:e`. ([#40](https://github.com/shubhook/helm/pull/40) spec, [#42](https://github.com/shubhook/helm/pull/42))
- T-108: Vim normal, insert and visual modes, with motions, operators and counts. ([#37](https://github.com/shubhook/helm/pull/37) spec, [#38](https://github.com/shubhook/helm/pull/38))
- T-107: VS Code keymap and cursor motions. ([#32](https://github.com/shubhook/helm/pull/32) spec, [#34](https://github.com/shubhook/helm/pull/34))
- T-110: `BufferSet::amend`, so a run of keystrokes undoes in one step. ([#28](https://github.com/shubhook/helm/pull/28) spec, [#31](https://github.com/shubhook/helm/pull/31))
- T-106: Command registry and a keymap engine with modes. ([#29](https://github.com/shubhook/helm/pull/29) spec, [#30](https://github.com/shubhook/helm/pull/30))
- T-105: Selections and multiple cursors. ([#23](https://github.com/shubhook/helm/pull/23) spec, [#26](https://github.com/shubhook/helm/pull/26))
- T-103: Buffer versions and O(1) snapshots. ([#24](https://github.com/shubhook/helm/pull/24) spec, [#25](https://github.com/shubhook/helm/pull/25))
- T-104: Line endings and the UTF-8 BOM are detected and kept on save. ([#20](https://github.com/shubhook/helm/pull/20) spec, [#22](https://github.com/shubhook/helm/pull/22))
- T-102: Transactions across several buffers, with undo and redo. ([#19](https://github.com/shubhook/helm/pull/19) spec, [#21](https://github.com/shubhook/helm/pull/21))
- T-101: `Buffer` over ropey, with byte, char, line and UTF-16 offset conversions. ([#16](https://github.com/shubhook/helm/pull/16) spec, [#18](https://github.com/shubhook/helm/pull/18))

### Phase 0: foundations

- T-006: Main's benchmark numbers kept in `crates/helm-bench/baselines/main.toml`, with a script to refresh them. ([#39](https://github.com/shubhook/helm/pull/39))
- The PR bench job runs in parallel shards. ([#35](https://github.com/shubhook/helm/pull/35))
- T-005: Criterion benchmark harness and the base-versus-head speed gate. ([#11](https://github.com/shubhook/helm/pull/11))
- T-003: Protected-paths check. ([#10](https://github.com/shubhook/helm/pull/10), [#15](https://github.com/shubhook/helm/pull/15))
- T-002: CI on macOS and Linux. ([#3](https://github.com/shubhook/helm/pull/3))
- T-004: `AGENTS.md`, the task template and the PR template. ([#2](https://github.com/shubhook/helm/pull/2))
- T-001: Cargo workspace with ten crates. ([#1](https://github.com/shubhook/helm/pull/1))
