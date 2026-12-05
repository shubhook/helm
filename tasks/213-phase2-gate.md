# T-213: Keypress and frame-time measurement, and the Phase 2 gate run

After: T-203 and T-212.

## Goal

Helm measures NF-1 (keypress to pixel, editor's share) and NF-2 (frame time scrolling a 10k-line file) in a scripted run inside the app, and T-203's macOS CI job runs it on base and head, so every PR after this one is compared on all four of Phase 2's numbers. The run on this task's PR is the gate run: Khakha reads NF-1 to NF-4 from its artifact and decides whether Phase 2's gate passes.

PRD: NF-1, NF-2, and NF-3 and NF-4 reported together with them.

## Crates and public interface

Crates: `helm-ui`, `helm`, `crates/helm-bench/src/` (reading the new numbers), `.github/workflows/` (adding the run to T-203's job), and `crates/helm-bench/budgets.toml` only if Khakha sets thresholds. The `helm-bench` and `.github/` changes are protected and need the `approved-protected` label.

Changes below `helm-ui`: none.

**A `perf-probe` cargo feature** on `helm` and `helm-ui`, off by default, so a shipped build carries no script runner. With it, `helm --perf-script <name> <file>` opens the file, runs a named script, writes a JSON report to stdout and quits. Two scripts:

- **`type`**: 1,000 key events, cycling through letters, a space, Enter and Backspace, in VS Code mode at one cursor near the middle of the T-203 fixture, injected into `helm-ui`'s key handler one per frame. For each, the time from the injected event entering `helm-ui` to the end of the frame that shows its result. That leaves out the OS's input delay and the display's scan-out, which is how "editor's share" in NF-1 is read here. The report has the mean (NF-1's target is an average) and the p50, p99 and max.
- **`scroll`**: smooth scrolling from the top of the fixture to the bottom and back by pixel deltas of one line height per frame, then by 20 lines per frame. The report has every frame's time, from the start of GPUI's frame to the end of its paint, as p50, p99 and max (NF-2's target is the p99).

Which GPUI 0.2.2 callbacks mark "end of frame" is for this task to find and document. The spike found `Window::on_next_frame` fires on a later frame request after the paint, not at display presentation **(guess: GPUI exposes no presentation timestamp; if it does, the task uses it)**. The PRD names "the in-app profiler" for NF-2; this probe is that profiler for Phase 2.

**CI.** T-203's job builds both base and head with `perf-probe`, runs each script five times per build, interleaved, and adds `keypress/type_10k` (mean) and `frame/scroll_10k` (p99) to its artifact and table next to NF-3 and NF-4. A base commit with no `perf-probe` feature reports head-only. Both scripts need a Metal frame on the standard `macos-latest` runner. T-201 proves that frame presents, or T-201 stops and asks Khakha, and this job waits for that.

## Acceptance tests

| File | What it proves |
| --- | --- |
| `crates/helm-ui/tests/perf_probe.rs` (new, macOS only, behind `perf-probe`) | Each script runs to the end on the fixture and its report has the documented fields, with as many key timings as keys and at least one frame time per scroll step. The `type` script leaves the buffer edited as the keys say. |
| CI | The job's artifact on this PR has NF-1 to NF-4 for head. A throwaway branch that sleeps 3 ms in the key path fails the NF-1 comparison, and one that sleeps 3 ms per frame fails NF-2. The PR links both runs. |
| Review | `cargo tree -p helm -e features` without `--features perf-probe` shows the probe isn't built into a default release. |

Each test carries `#[ignore = "T-213: not implemented yet"]` in the spec PR.

## Performance budget

The comparisons gate on head against base, by the default 5% unless Khakha sets overrides in `budgets.toml`. The absolute targets aren't gated, since the Decisions table rules out fixed limits on shared runners.

**The Phase 2 gate** is Khakha reading, from this PR's CI artifact, each of these under target on the 10k-line fixture:

| PRD | Target | What the spike suggests, all local (M2 MacBook Air, 8 GB, other apps running) |
| --- | --- | --- |
| NF-1 | mean under 5 ms | Nothing measured end to end. The command's share is small: T-110's 100-char amend benchmark is 87 µs on CI. Shaping and painting one changed line is unmeasured. |
| NF-2 | p99 under 8.33 ms | Nothing measured. The spike shaped visible rows only and scrolled with no visible stalls. |
| NF-3 | under 200 ms | Median 179.15 ms, five warm launches, `runtime_shaders`, with the 10k-line file loading. |
| NF-4 | under 100 MB | Median 92.13 MiB RSS from `ps`, not `footprint`. |

NF-5 (100 MB file) and NF-6 (typing during a re-parse) belong to Phases 4 and 3. NF-7 keeps holding through the criterion gate on every PR.

If a number is over target, the PR says which, by how much, and what the profile shows; it doesn't change a target, which only Khakha does in the PRD. Numbers from a laptop are labelled local and don't count for the gate.

## Out of scope

- Typing in Vim mode or at many cursors in the gated run. T-211 reports Vim insert mode, labelled local.
- Measuring with real OS input events (needs accessibility permission on the runner) or display presentation.
- Linux numbers.

## Open questions for Khakha

1. **What "editor's share" starts and ends at.** This spec times from the event entering `helm-ui` to the end of the frame's paint. Is that the reading you want, given GPUI may not expose presentation?
2. **Gate on a CI artifact, not fixed limits.** The gate is your reading of the artifact against the PRD targets, and the CI check is a regression against base. Is that how you want Phase 2's gate to work, given the Decisions table?
3. **A target over budget.** If NF-3 or NF-4 lands over target on the runner but under on your Mac, which number decides the gate?
