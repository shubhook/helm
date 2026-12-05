# Contributing to Helm

Helm is built by coding agents working from task files, with one maintainer, Khakha, who approves specs and reviews every PR. The same rules apply to people and to agents.

## Before you start

- Read [AGENTS.md](AGENTS.md). It has the crate map, the rules and the commands CI runs.
- Read the [PRD](docs/prd.md) for what v1 must do and the [plan](docs/plan.md) for how it gets built. Neither changes without Khakha.
- Work starts from a task file in [tasks/](tasks/). For something that has no task yet, open an issue that says what you want to change and which PRD requirement it serves. A task file gets written once Khakha agrees.

## Making a change

1. Branch from `main`. Touch only the crates the task file names.
2. Don't edit the task's acceptance tests or any perf budget. If one looks wrong, say so in the PR description.
3. Run the commands from AGENTS.md: build, test, fmt, clippy with warnings as errors, `cargo deny` and `cargo bench -p helm-bench`.
4. Open a draft PR with the [PR template](.github/pull_request_template.md) filled in. Mark it ready once CI is green.

## What CI checks

- fmt, clippy and the tests on macOS and Linux.
- `cargo-deny` for licenses, advisories, bans and sources.
- The protected-paths check. A PR that changes a path in [.github/protected-paths.txt](.github/protected-paths.txt) fails until Khakha adds the `approved-protected` label. The paths include task files, docs, CI, existing acceptance tests, benchmarks and budgets.
- The speed gate. Each benchmark runs on the PR's base and head on one runner, and the PR fails if one gets more than its budget slower (5% by default).

## Rules that catch people out

- Copy no code from Zed's editor crates (GPL) or Helix (MPL-2.0). Depending on the `gpui` crate is fine, since it's Apache-2.0.
- Name every outside source you followed in the PR description.
- Explain every new dependency in the PR description.
- Give every `unsafe` block a `// SAFETY:` comment that says why it's sound.
- Report benchmark numbers with where they came from. A number from your machine is labelled local and never stands in for a CI number.

## Commit messages

One short subject line in the style of the history (`editor: group VS Code typing into undo steps`), an optional body, and a last line naming the task and PRD IDs:

```
editor: group VS Code typing into undo steps

Refs: T-112, ED-2, ED-4
```

## License

By contributing, you agree that your contribution is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), as the rest of Helm is.
