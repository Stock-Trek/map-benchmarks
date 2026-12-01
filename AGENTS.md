# AGENTS.md

This file explains how the repository's GitHub agent works, what it can and cannot do, and the quality bar for AI-assisted contributions.

## Project at a glance

`map-benchmarks` compares 19 Rust map implementations with Criterion.rs. It contains benchmark wrappers, benchmark definitions, an interactive Criterion report, and AI-generated `BENCHMARK_REPORT.md` / `EXECUTIVE_SUMMARY.md` files.

- `benches/` — Criterion benchmark entry points.
- `src/maps/` — one wrapper per map implementation.
- `src/workload/`, `src/map_data.rs`, `src/map_gen.rs` — shared workload and data generation.
- `tests/maps.rs` — behavioural tests for the map wrappers.
- `docs/` — rules and required outcomes for the AI benchmark report.
- `.github/workflows/agent.yml` — the `@agent` workflow.
- `.github/prompts/` — prompts used for request classification and issue implementation.

## How the agent is triggered

The [Agent workflow](./.github/workflows/agent.yml) runs when:

- an issue is opened, edited, or reopened, and its title or body contains `@agent`; or
- an issue comment is created or edited, and the comment contains `@agent`.

The workflow strips `@agent` and `@model = "..."` tags before passing the issue context to the model. A trigger receives an `eyes` acknowledgement reaction while the workflow runs.

### What happens next

1. **Triage** — the agent classifies the request as `BUG_FIX`, `CHANGE_REQUEST`, `FEATURE_REQUEST`, `INVESTIGATION`, `QUESTION`, `SPAM`, `CAN_IGNORE`, or `OTHER`.
2. **Response classification** — it decides whether the request is already addressed, requires a human, requires more information, or can be addressed fully.
3. **Implementation** — for requests it can address fully, it creates or checks out an issue branch based on the default branch, invokes pi with `read`, `write`, `edit`, `bash`, `grep`, `find`, and `ls`, then makes the changes.
4. **Validation** — the agent is expected to run formatting, linting, and relevant tests as part of the task.
5. **Publish** — the workflow commits the changes, force-pushes the issue branch, opens or updates a pull request, and replies on the issue with comparison and PR links.
6. **Failure reporting** — if a job fails or is cancelled, the workflow comments with the failed job/step and a link to the run logs.

### Model selection

The default model is `deepseek-flash`. To request a different configured model, include a tag like this in the issue or comment:

```text
@model = "model-id"
```

The workflow resolves the model by full ID, short key, or a unique suffix of its ID. Unrecognised names fall back to the default.

### Branch and PR behaviour

- The issue branch is derived from the issue number and is reused on later runs.
- Commits made by the agent are force-pushed to that issue branch using `--force-with-lease`.
- An existing open PR for the branch is reused; otherwise a new PR is created.
- The PR closes the issue (or references it when the trigger came from a pull request).

## What the agent can do

- Read and search the repository.
- Edit code, tests, benchmarks, and documentation.
- Run shell commands, including `cargo fmt`, `cargo clippy`, `cargo test`, and limited benchmark commands.
- Create commits and push to the issue branch.
- Open or update a pull request and reply on the issue.

## What the agent cannot do

- Merge pull requests or bypass human review.
- Change repository settings, including the GitHub description, topics, branch protection, or secrets.
- Access or reveal repository secrets. Do not print credentials or environment dumps.
- Replace maintainer judgement on design decisions, benchmark methodology, or performance claims.
- Complete requests that are underspecified, require private context, or require a human decision. In those cases it should ask for information or explain that a human is needed.
- Guarantee that benchmark numbers are stable. Performance results must come from actual benchmark output, never from invention.

## Quality bar for AI-assisted changes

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

## Repository discoverability

The intended GitHub repository description is:

> Criterion benchmarks for 19 Rust map implementations, with an AI-generated performance report and an @agent-powered contribution workflow.

Suggested GitHub topics:

`rust`, `benchmarks`, `hashmap`, `performance`, `criterion`, `concurrent-map`, `ai-agent`, `agentic`, `github-actions`

These are GitHub repository settings rather than files in the repository, so a maintainer must apply them in the repository settings.

## Reporting problems with the agent

If the agent misunderstands a request, makes an incorrect change, or fails to respond, add a comment mentioning `@agent` with the correction. If the workflow itself fails, the failure comment includes a link to the run logs for maintainers to inspect.
