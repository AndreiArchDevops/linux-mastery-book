# 10. Automation and CI

Automation turns manual procedures into repeatable, reviewable workflows. Good automation is boring: clear inputs, predictable output, useful logs, and safe failure behavior.

```mermaid
flowchart LR
  Commit[Commit] --> CI[GitHub Actions]
  CI --> Lint[Lint]
  CI --> Test[Test]
  CI --> Build[Build docs or artifacts]
  Build --> Review[Review result]
```

## GitHub Actions for MkDocs

```yaml
name: docs
on:
  pull_request:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: mkdocs build --strict
```

## Shell automation checklist

- Validate arguments.
- Use `set -euo pipefail` when appropriate.
- Quote variables.
- Log what changed.
- Make destructive operations explicit.
- Keep secrets out of logs.

!!! tip "Best practice"
    Treat CI as a reviewer that never gets tired. It should catch formatting, broken links, failed tests, and unsafe packaging steps before humans spend review time.

!!! warning "Security note"
    Pull requests from forks can run with reduced trust. Do not expose deployment credentials to workflows that execute untrusted code.

## Exercise

Add a CI job that runs `shellcheck` on scripts in a `scripts/` directory. Decide whether the job should fail the build on warnings.

## Lab: Local CI simulation

```bash
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
mkdocs build --strict
```

Record every command needed so another contributor can reproduce the build from a clean clone.
