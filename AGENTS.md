# AGENTS.md

This file gives AI coding agents the repository context and the operational details of the `@agent` GitHub workflow. Contributor-facing guidance, including the quality bar, development commands, and what the agent can and cannot do, lives in [CONTRIBUTING.md](./CONTRIBUTING.md).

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

## Agent constraints

The agent must follow the contribution quality bar in [CONTRIBUTING.md](./CONTRIBUTING.md). In particular it must not merge pull requests, change repository settings, reveal secrets, replace maintainer judgement on design decisions or benchmark methodology, or invent benchmark numbers. When a request is underspecified or needs a human decision, it should ask for information rather than guessing.

## Repository discoverability

The intended GitHub repository description is:

> Criterion benchmarks for 19 Rust map implementations, with an AI-generated performance report and an @agent-powered contribution workflow.

Suggested GitHub topics:

`rust`, `benchmarks`, `hashmap`, `performance`, `criterion`, `concurrent-map`, `ai-agent`, `agentic`, `github-actions`

These are GitHub repository settings rather than files in the repository, so a maintainer must apply them in the repository settings.
