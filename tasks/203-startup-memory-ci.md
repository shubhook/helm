# T-203: Measure startup and memory in CI on macOS

After: T-201.

## Goal

A new CI job on a macOS runner measures NF-3 (cold start to first frame) with `hyperfine` and NF-4 (memory with one file open) with `footprint`, on the PR's base and head commits on the same runner, uploads both sets of numbers as an artifact, and fails the PR when head is slower or bigger than base by more than its budget. This is the first time Helm's NF numbers come from CI rather than a laptop.

PRD: NF-3, NF-4.

## Crates and public interface

Crates: `.github/workflows/` (a new job), `crates/helm-bench/src/` (reading and comparing the new numbers), `crates/helm-bench/budgets.toml` (only if Khakha sets thresholds for the new measurements), and `helm` (one new flag). Every path except `helm` is protected, so this task's PR needs the `approved-protected` label from Khakha.

Changes below `helm-ui`: none.

`helm` gets an `--open <path>` flag, or takes a path as its one positional argument as T-207 will (the PR picks one and T-207 keeps it). For this task it only has to load the file into a `helm_text::Buffer` on a worker thread, with T-202's load, and show nothing yet, so `footprint` sees the text in memory. With `--exit-after-first-frame` it still exits after the first frame. For NF-4, the job needs Helm to stay open, so the job starts `helm <file>`, waits for a "first frame" line on stderr that `helm` prints only when a `HELM_PERF_LOG` environment variable is set, waits two more seconds, runs `footprint`, and kills the process.

### The fixture

A generator in `helm-bench` writes the 10k-line file the Phase 2 gate names: 10,000 lines ending in LF, about 51 bytes each (about 510 KB, the size of the spike's fixture), of Rust-like ASCII with a line of `中文` and a line with 😀 every 100 lines. The same generator feeds T-204's and T-213's benchmarks so every Phase 2 number reads the same text.

### The job

- Runs on `macos-latest` for every PR, alongside the existing `bench` job. That label is GitHub's standard `macos-26` runner: an arm64 M1 with 3 vCPU and 7 GB ([hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)), which is NF-11's platform. Only the paid `macos-26-xlarge` (M2) lists GPU hardware acceleration ([larger runners](https://docs.github.com/en/actions/reference/runners/larger-runners)). Whether a Metal frame presents on the standard runner is unproven, and runner-images issues [13014](https://github.com/actions/runner-images/issues/13014), [14013](https://github.com/actions/runner-images/issues/14013) and [14717](https://github.com/actions/runner-images/issues/14717) report Metal toolchain problems on macOS 26 images. NF-3 needs that frame. T-201 proves it presents, or T-201 stops and asks Khakha, and this job waits for that.
- Builds `helm` in release on the base commit and on the head, as `bench-shard` does for criterion.
- NF-3: `hyperfine --warmup 3 --runs 20` on `helm --exit-after-first-frame` for each build, interleaved so a runner slowdown hits both. Hosted runners are never cold, so the job reports warm starts and says so.
- NF-4: five launches per build, reading the `phys_footprint` line of `footprint <pid>`, median kept.
- Uploads one JSON artifact with every run's numbers for base and head, and prints a table: base median, head median, the change, and the PRD target for scale.
- Fails if head's median is worse than base's by more than the budget (below). Doesn't fail on the absolute target, which the Decisions table rules out on shared runners.

## Acceptance tests

As with T-002, T-003 and T-005, the grader is the job itself:

- The job runs on this task's PR and uploads the artifact.
- A throwaway branch that adds a 50 ms sleep before the first frame fails the NF-3 check, and one that holds a 30 MB allocation fails the NF-4 check. The PR links both runs.
- A throwaway branch that changes only a comment passes both. The PR links that run too.
- `crates/helm-bench/tests/` gets a new file testing the comparison code on recorded `hyperfine` JSON and `footprint` output, including a missing base result (head-only, reported, not gated).

## Performance budget

This task sets up the measurement, not a threshold. Proposed for Khakha to set in `budgets.toml`, since only Khakha changes it:

- `startup/first_frame`: the default 5%, or more if three no-change runs show the medians moving more than that.
- `memory/one_file_10k_lines`: the default 5%.

What the spike says about where Helm starts, all local on an M2 MacBook Air with other apps running: launch to post-paint callback, median 179.15 ms of five warm launches, with `runtime_shaders` and the 10k-line file loading, against NF-3's 200 ms; resident memory, median 92.13 MiB (range 86.66 to 93.47) two seconds after the first frame with that file open, against NF-4's 100 MB. The spike read RSS from `ps`, not `footprint`, and `phys_footprint` can count GPU and driver memory that RSS leaves out **(guess)**, so the first CI number may sit above the spike's. The PR reports both measures from one run so the gap is known.

## Out of scope

- NF-1 and NF-2: T-213.
- Linux numbers from `/proc`, which NF-4 mentions for Linux CI. Helm has no Linux window, so there is nothing to measure there yet.
- True cold starts (first launch after boot). A hosted runner can't give them.

## Open questions for Khakha

1. **One job or two.** Should T-213's NF-1 and NF-2 runs join this job, sharing one pair of release builds? This spec leaves room for it.
2. **Gating on a shared macOS runner.** If three runs with no code change move by more than 5%, do you want a wider override, or report-only until the noise is known?
3. **CI time.** Two release builds of `gpui` add roughly 2 × 100 s per PR (local clean build: 103.58 s), before caching.
