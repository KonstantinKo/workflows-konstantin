# Konstantin Workflows

Personal workflow repo for `devEnv` Machines.

## Use In Admin

1. Edit anything you want in this repo.
2. Push it to GitHub.
3. In the admin app, set your workflow repo URL:

```text
https://github.com/KonstantinKo/workflows-konstantin
```

The router accepts GitHub HTTPS owner/repo URLs and normalizes them to `.git` clone URLs.

Personal workflow catalogs require the current user's secret `WORKFLOW_REPO_GITHUB_TOKEN`, even for public repos in the current implementation. Use a fine-grained read-only GitHub token with clone access only.

## Layout

Each workflow lives in a top-level directory with a `workflow.yaml` file:

```text
review/workflow.yaml
review/prompts/generate-report.md
investigate/workflow.yaml
investigate/prompts/investigate.md
```

Directories without `workflow.yaml` are ignored. Personal manifests must use `scope: personal`.

The router exposes personal workflow ids as `personal/<id>` and binds launches to the exact catalog `sourceCommit`.

## Starter Workflows

- `review`: runs `git status --short`, then asks an agent to write a primary HTML report.
- `investigate`: sample investigation workflow that writes a fabricated primary HTML report with `TEST SAMPLE` text.

Do not commit secrets or tokens.
