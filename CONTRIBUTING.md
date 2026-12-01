# Contributing

Contributions are welcome from humans and from AI-assisted workflows alike. This project compares Rust map implementations, so changes should stay focused, keep comparisons fair, and never invent benchmark results.

## Ways to contribute

- Report bugs or unclear results in an issue.
- Propose new maps, workloads, or benchmark groups.
- Improve the wrappers in `src/maps/`, the shared workload code, or the tests.
- Improve the documentation, including the README and this guide.
- Review pull requests, especially changes to benchmark methodology or performance claims.

## Contributing with AI

This repository includes an agent workflow for AI-assisted changes. To trigger it, add `@agent` to an issue title or body, or to an issue comment. The agent will:

1. Classify the request and ask for more information if it is underspecified.
2. Work on an issue-specific branch and make the requested code or documentation changes.
3. Run the formatter and linter, push the branch, and open or update a pull request.
4. Reply on the issue with a link to the changes and the pull request.

You can optionally choose a configured model with `@model = "model-id"`; the default is `deepseek-flash`.

### What the agent can do

- Read and search the repository.
- Edit code, tests, benchmarks, and documentation.
- Run shell commands, including `cargo fmt`, `cargo clippy`, `cargo test`, and limited benchmark commands.
- Create commits and push to the issue branch.
- Open or update a pull request and reply on the issue.

### What the agent cannot do

- Merge pull requests or bypass human review.
- Change repository settings, including the GitHub description, topics, branch protection, or secrets.
- Access or reveal repository secrets. Do not print credentials or environment dumps.
- Replace maintainer judgement on design decisions, benchmark methodology, or performance claims.
- Complete requests that are underspecified, require private context, or require a human decision. In those cases it should ask for information or explain that a human is needed.
- Guarantee that benchmark numbers are stable. Performance results must come from actual benchmark output, never from invention.

AI-generated contributions are welcome on the same terms as human contributions: they must be focused, tested, formatted, and reviewed by a human before merging. For the internals of the GitHub workflow, see [AGENTS.md](./AGENTS.md).

### Reporting problems with the agent

If the agent misunderstands a request, makes an incorrect change, or fails to respond, add a comment mentioning `@agent` with the correction. If the workflow itself fails, the failure comment includes a link to the run logs for maintainers to inspect.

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
