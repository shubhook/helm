# T-201: Pin `gpui`, open an empty window, and add `--exit-after-first-frame`

After: Khakha's ruling that Phase 1's gate passed, and a go-ahead for Phase 2. Neither has happened yet. T-109's implementation is merged (PR #42), with Khakha's grants on its questions 1 and 2: the `CommandArgs::register` field, and option (a), keeping `vim::keymap()` and `CommandRegistry::with_vim_commands()` as the full keymap and registry.

## Goal

`helm-ui` depends on a pinned `gpui` and opens one empty macOS window. The `helm` binary gets an `--exit-after-first-frame` flag that quits as soon as the first frame is drawn, which is what NF-3's `hyperfine` run times. This task settles how GPUI enters the build: its licenses, its shader build, and how the Linux test job keeps passing.

PRD: NF-3 (the flag NF-3's measurement needs), NF-11 (macOS 14 or later on Apple silicon, headless crates still tested on Linux), NF-12 (license hygiene for GPUI's dependency tree).

## Crates and public interface

Crates: `helm-ui`, `helm`, the workspace `Cargo.toml` and `Cargo.lock`. Any change to `deny.toml` is a protected change and waits for Khakha's written grant (open question 1).

Changes below `helm-ui`: none.

`helm-ui` depends on `gpui` pinned as `=0.2.2`, as a macOS-only dependency (`[target.'cfg(target_os = "macos")'.dependencies]`). Every module that names a GPUI type is behind `#[cfg(target_os = "macos")]`. On Linux, `helm-ui` builds without GPUI and its window entry point returns an error that says Helm has no window on this platform yet. Code that has no GPUI type in it, such as the layout math of T-204, builds on both.

### The version check

The Decisions table names `gpui` 0.2.2 as the crates.io version on 13 October 2026, a dated observation. Checked on 5 December 2026, crates.io still lists 0.2.2 as the newest version, published 22 October 2025, with license Apache-2.0 ([crates.io](https://crates.io/api/v1/crates/gpui)). Pin it as `=0.2.2`. PR #48's proposal 9 asks this task to record the version it pins and check that it builds with the pinned toolchain. So the PR:

- records the newest `gpui` on crates.io on the day it starts, and the version it pins;
- pins `=0.2.2` unless a newer version is out that day, in which case it says what changed between them and pins the one Khakha picks (open question 4);
- shows `cargo build -p helm-ui` and `cargo test -p helm-ui` passing on macOS with `rust-toolchain.toml`'s 1.99.0, with no toolchain change. The spike built 0.2.2 with 1.99.0 and `runtime_shaders`.

If the pinned version isn't 0.2.2, the PR proposes the Decisions table's new wording for Khakha. It doesn't edit `docs/plan.md`.

### The entry point

`helm-ui` exposes one entry point to `helm`: a function that runs the app with a plain options struct and returns when the app quits. The options hold only std and Helm types. In this task they hold one flag, exit after the first frame. No GPUI type appears in the signature or anywhere else in `helm-ui`'s public interface, so `helm` never depends on `gpui`.

`helm` parses its arguments with std only (no argument-parsing dependency in Phase 2), builds the options and calls that entry point. An unknown flag prints a usage line to stderr and exits with code 2. `helm --version` keeps printing what `main` prints today.

With the flag set, `helm-ui` asks GPUI for a callback after the first frame is painted and quits the app from it with exit code 0. The spike found GPUI 0.2.2's `Window::on_next_frame` runs on a later frame request after the first paint, not at the moment the frame reaches the display. The task documents which callback it uses and what moment that is, since NF-3 says "first frame" and GPUI may not expose presentation.

The window has a title, a default size and the system background. It draws nothing else.

### Shaders

The spike built only with the `runtime_shaders` feature, because the spike machine had no `xcrun metal`. That feature compiles Metal shaders when the app starts, which is inside NF-3's 200 ms. GitHub's standard `macos-26` / `macos-latest` runner is an arm64 M1 with 3 vCPU and 7 GB ([hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)). Only the paid `macos-26-xlarge` (M2) lists GPU hardware acceleration ([larger runners](https://docs.github.com/en/actions/reference/runners/larger-runners)). Whether a Metal frame presents on the standard runner is unproven, and runner-images issues [13014](https://github.com/actions/runner-images/issues/13014), [14013](https://github.com/actions/runner-images/issues/14013) and [14717](https://github.com/actions/runner-images/issues/14717) report Metal toolchain problems on macOS 26 images. This task proves a Metal frame presents on that runner, or it stops and asks Khakha. It builds without `runtime_shaders` on CI only when that proof shows the Metal compiler is there, and it reports both startup times locally so Khakha can see what runtime compilation costs. If the default build needs the Metal toolchain on every developer's machine, the PR says so.

## Acceptance tests

| File | What it proves |
| --- | --- |
| `crates/helm/tests/cli.rs` (new) | `helm --version` prints the version and exits 0 on both platforms. An unknown flag exits 2 with a usage line. On macOS only, `helm --exit-after-first-frame` exits 0 within 10 s. On Linux, the same command exits non-zero with the "no window on this platform" message and never panics. |
| `crates/helm-ui/tests/window.rs` (new, macOS only) | Under GPUI's test support, opening the app's window creates one window and draws one frame. If `gpui` 0.2.2's `test-support` feature can't do this headless on a CI runner, the PR says so and the CLI test above is the only window test. |
| CI | `cargo build --workspace` and `cargo test --workspace` pass on both `ubuntu-latest` and `macos-latest`. `cargo-deny` passes, or the PR lists every license or advisory that blocks it (open question 1). |
| Review | No GPUI type in the public interface of `helm-ui` or any other crate. `cargo tree -p helm --target x86_64-unknown-linux-gnu` shows no `gpui`. |

Each test that needs the implementation carries `#[ignore = "T-201: not implemented yet"]` in the spec PR.

The macOS `helm --exit-after-first-frame` test in `cli.rs` needs a Metal frame on the standard `macos-latest` runner. This task proves that frame presents, or it stops and asks Khakha. See Shaders.

## Performance budget

None gated in this task. T-203 measures NF-3 and NF-4 in CI.

The PR reports, labelled local, the median of five launches of `helm --exit-after-first-frame` with and without `runtime_shaders`, and the release binary's size. For scale, the GPUI spike (local, M2 MacBook Air, 8 GB, warm caches, other apps running) measured a median of 179.15 ms (range 169.75 to 187.96 ms) from launch to the post-paint frame callback with a 10,000-line file loading, built with `runtime_shaders`, and a 5,886,784-byte unstripped release binary. A clean release build took 103.58 s locally, which is what CI's macOS jobs now pay for `gpui`.

## Out of scope

- Drawing text, input and scrolling: T-204 to T-206.
- Measuring startup and memory in CI: T-203.
- Window state restore (FP-8), menus, the app icon, signing and notarization.
- A Linux window. Linux is the first port after v1.

## Open questions for Khakha

1. **Licenses.** The spike's `cargo deny check` for `aarch64-apple-darwin` rejects `cbindgen` (MPL-2.0, a build dependency), `option-ext` (MPL-2.0) and `hexf-parse` (CC0-1.0), and advisory checks fail too. Each needs a crate-scoped exception in `deny.toml` (protected, your grant), or a `gpui` feature set that drops it. `deny.toml` today allows no MPL; an exception scoped to these crates doesn't copy MPL code into Helm, but it is your call under NF-12. With its default features, `gpui` 0.2.2 also pulls Linux crates through its `wayland` and `x11` features, including cosmic-text 0.14.0 ([Cargo.toml](https://docs.rs/crate/gpui/0.2.2/source/Cargo.toml)). `deny.toml` sets `all-features = true`, so those crates are part of the license check even when `helm-ui` depends on `gpui` only on macOS. resvg and usvg 0.45.0, cosmic-text, core-text 21.0.0 and zed-font-kit 0.14.1-zed are MIT OR Apache-2.0, and blade-graphics 0.7.0 is MIT. The full tree is unresolved until this task runs `cargo deny`.
2. **GPUI off Linux.** This spec makes `gpui` macOS-only, so the Linux `test` job needs no window or font libraries and no `.github/` change. The other way is installing apt packages in the Linux job, a protected change. Keep the default?
3. **`runtime_shaders`.** The standard runner's Metal toolchain is unproven (see Shaders). If it lacks the Metal compiler, is `runtime_shaders` acceptable for the gate, given it adds shader compilation to startup?
4. **A newer `gpui` (default: `=0.2.2`).** As of 5 December 2026, crates.io has no newer version (see the version check). If one is out when this task starts, pin it or stay on the version the Decisions table names? Changing the table's wording is your edit.
