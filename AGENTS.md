# AGENTS.md

This file is the reference for the `@agent` GitHub workflow and for AI coding agents working in this repository. It covers how the workflow is triggered, what the agent may and may not do, model selection, and branch and pull-request behaviour. Human-facing contribution guidance and the shared quality bar live in [CONTRIBUTING.md](./CONTRIBUTING.md).

## How the agent is triggered

The [Agent workflow](./.github/workflows/agent.yml) runs when:

- an issue is opened, edited, or reopened, and its title or body contains `@agent`; or
- an issue comment is created or edited, and the comment contains `@agent`.

The workflow strips `@agent` and `@model = "..."` tags before passing the issue context to the model. A trigger receives an `eyes` acknowledgement reaction while the workflow runs.

## What happens next

1. **Triage** — the agent classifies the request as `BUG_FIX`, `CHANGE_REQUEST`, `FEATURE_REQUEST`, `INVESTIGATION`, `QUESTION`, `SPAM`, `CAN_IGNORE`, or `OTHER`.
2. **Response classification** — it decides whether the request is already addressed, requires a human, requires more information, or can be addressed fully.
3. **Implementation** — for requests it can address fully, it creates or checks out an issue branch based on the default branch, invokes pi with `read`, `write`, `edit`, `bash`, `grep`, `find`, and `ls`, then makes the changes.
4. **Validation** — the agent is expected to run formatting, linting, and relevant tests as part of the task.
5. **Publish** — the workflow commits the changes, force-pushes the issue branch, opens or updates a pull request, and replies on the issue with comparison and PR links.
6. **Failure reporting** — if a job fails or is cancelled, the workflow comments with the failed job/step and a link to the run logs.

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

The agent must follow the contribution quality bar in [CONTRIBUTING.md](./CONTRIBUTING.md).

## Model selection

The default model is `deepseek-flash`. To request a different configured model, include a tag like this in the issue or comment:

```text
@model = "model-id"
```

The workflow resolves the model by full ID, short key, or a unique suffix of its ID. Unrecognised names fall back to the default.

## Branch and pull request behaviour

- The issue branch is derived from the issue number and is reused on later runs.
- Commits made by the agent are force-pushed to that issue branch using `--force-with-lease`.
- An existing open PR for the branch is reused; otherwise a new PR is created.
- The PR closes the issue (or references it when the trigger came from a pull request).

## Reporting problems with the agent

If the agent misunderstands a request, makes an incorrect change, or fails to respond, add a comment mentioning `@agent` with the correction. If the workflow itself fails, the failure comment includes a link to the run logs for maintainers to inspect.
