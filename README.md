# ci-workflows

Reusable GitHub Actions workflows (`workflow_call`) shared across phareworks repos,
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
    uses: phareworks/ci-workflows/.github/workflows/node-ci.yml@main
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
    uses: phareworks/ci-workflows/.github/workflows/python-ci.yml@main
    with:
      install: pip install -r requirements.txt && pip install -e ".[dev]"
      lint: ruff check .
      typecheck: mypy my_package
      test: pytest
```

`lint` and `typecheck` are advisory by default (`continue-on-error`) — flip
`lint-blocking` / `typecheck-blocking` to `true` once a repo is clean. `test` is
always the blocking gate.

## macOS / Xcode

```yaml
jobs:
  ci:
    uses: phareworks/ci-workflows/.github/workflows/macos-xcode-ci.yml@main
    with:
      install: brew install xcodegen
      generate: xcodegen generate
      build: xcodebuild -scheme App -destination 'platform=macOS' build
      test: xcodebuild -scheme App -destination 'platform=macOS' test
```

Runs on `macos-26` (arm64) by default; set `runs-on` for another image and
`xcode-version` (e.g. `26.6`) to pin a toolchain instead of the runner default.
`install` and `generate` cover the pre-build steps an Xcode repo usually needs
(Homebrew tools, XcodeGen/Tuist project generation). `lint` is advisory unless
`lint-blocking: true`; `test` is the blocking gate. Default job timeout is 45
minutes because Xcode builds are far slower than the Linux ones.

**Cost:** macOS runners bill at a **10x** minute multiplier on private repos —
2 000 included minutes are ~200 macOS minutes. Trigger the caller on
`pull_request` only unless a repo really needs post-merge runs.

## Versioning

Callers pin `@main` today. For reproducibility you can pin a tag or commit SHA
(e.g. `@v1`) and bump deliberately.

## Consumers

- `finance-dash` (node)
- `immich-refiner` (node)
- `arcade-video-scanner` (python)
- `immich-mac` (macos/xcode)
