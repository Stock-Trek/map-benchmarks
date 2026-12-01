# Contributing

Contributions are welcome from humans and from AI-assisted workflows alike. This project compares Rust map implementations, so changes should stay focused, keep comparisons fair, and never invent benchmark results.

## Ways to contribute

- Report bugs or unclear results in an issue.
- Propose new maps, workloads, or benchmark groups.
- Improve the wrappers in `src/maps/`, the shared workload code, or the tests.
- Improve the documentation, including the README and this guide.
- Review pull requests, especially changes to benchmark methodology or performance claims.

## AI-assisted contributions

AI-assisted contributions are welcome. Add `@agent` to an issue title or body, or to an issue comment, to ask the repository agent to work on it. The agent opens or updates a pull request for human review. For how the workflow works, its limits, and model selection, see [AGENTS.md](./AGENTS.md).

## Quality bar for all contributions

All contributions, whether written by a human or an agent, should meet the same bar:

- Keep the change focused on the issue.
- Run `cargo fmt` and `cargo clippy --all-targets`; fix warnings rather than suppressing them without justification.
- Run `cargo test` for code changes. For benchmark-only changes, at least ensure the benchmark target compiles with `cargo bench --no-run`.
- Add or update tests when behaviour changes.
- Do not hand-edit generated report files. `BENCHMARK_REPORT.md` and `EXECUTIVE_SUMMARY.md` are produced by `.github/workflows/static.yml` using `docs/context.md`, `docs/rules.md`, and `docs/required-outcomes.md`.
- Never invent or approximate benchmark numbers. If results are needed, run the benchmark or leave the generated report to the scheduled workflow.
- Explain trade-offs and limitations in the PR summary.
- Make sure a human reviews the final diff before merging.

## Working on benchmarks

- The benchmark suite uses `black_box` to reduce overly aggressive compiler optimisations. Preserve that behaviour.
- Keep comparisons fair: respect the `out-of-the-box`, `same-hasher`, and `both` groups described in the README.
- If a map wrapper changes, check the corresponding entry in `src/maps/` and the shared wrapper assumptions in `src/`.
- Benchmark runs can take a long time. Prefer `cargo bench --no-run` while iterating, and leave full runs to a dedicated environment or the scheduled workflow.

## Development

```sh
cargo fmt
cargo clippy --all-targets
cargo test
cargo bench
```

Use `cargo bench --no-run` while iterating; full benchmark runs take a long time.

## Pull requests

- Keep each pull request scoped to a single issue or change.
- Describe the trade-offs and limitations of the change.
- Include benchmark results only when they come from an actual run.
- Leave the final diff for a human maintainer to review before merging.
