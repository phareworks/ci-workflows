# ci-workflows

Reusable GitHub Actions workflows (`workflow_call`) shared across ralksta repos,
so CI is defined once and consumed as a thin caller in each repo.

## Node / TypeScript

```yaml
# .github/workflows/ci.yml in the consuming repo
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  ci:
    uses: ralksta/ci-workflows/.github/workflows/node-ci.yml@main
    with:
      lint: npm run lint
      typecheck: npx tsc --noEmit
      test: npm run test
      build: npm run build
```

Each step runs only when its input is non-empty. A repo with a bundled command
(e.g. `preflight`) can pass just `test: npm run preflight` and `build: npm run build`.
Build-time env vars are inlined into the command, e.g.
`build: DB_PATH=data/ci.db GCP_PROJECT_ID= npm run build`.

## Python

```yaml
jobs:
  ci:
    uses: ralksta/ci-workflows/.github/workflows/python-ci.yml@main
    with:
      install: pip install -r requirements.txt && pip install -e ".[dev]"
      lint: ruff check .
      typecheck: mypy my_package
      test: pytest
```

`lint` and `typecheck` are advisory by default (`continue-on-error`) — flip
`lint-blocking` / `typecheck-blocking` to `true` once a repo is clean. `test` is
always the blocking gate.

## Versioning

Callers pin `@main` today. For reproducibility you can pin a tag or commit SHA
(e.g. `@v1`) and bump deliberately.

## Consumers

- `finance-dash` (node)
- `immich-refiner` (node)
- `arcade-video-scanner` (python)
