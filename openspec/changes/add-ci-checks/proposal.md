# Proposal

## Why

The repo has no CI. A broken type-check, lint error, failing unit or e2e test, broken build, committed secret or vulnerable new dependency is only caught when someone notices it by hand (#105). This change adds the same checks the Visual Pathway Editor runs (geneontology/noctua-visual-pathway-editor#317), plus Knip and the e2e suite.

## What Changes

- Add a GitHub Actions workflow that runs on pull requests into `main` and `dev`, and on pushes to `main` and `dev`.
- **Checks job:** `npm ci`, then `openspec validate --all`, type-check, lint, Knip, the unit tests and a production build check.
- **Knip:** add Knip with a config for this repo, and remove what it reports today: one unused devDependency (`eslint-plugin-prettier`), exports used only in their own file, unused default reducer exports, and code nothing calls (the `forceHide` and `logout` reducers, `selectLoadingOverlayVisible`, `escapeGOlrValue`). From then on, CI fails on new unused files, dependencies or exports.
- **E2E job:** the Playwright suite against the in-memory Minerva and GOlr (`e2e/mocks/`), on Chromium. When it fails, the job uploads the Playwright report and test results.
- **Secret scan job:** gitleaks scans the commits in the pull request, or the commits pushed, and fails on a detected secret. A `.gitleaks.toml` keeps gitleaks' default rules and allowlists only confirmed false positives.
- **Dependency review job (pull requests only):** fails when the pull request adds or updates a dependency with a known vulnerability of moderate severity or higher, in runtime or dev dependencies.
- **OpenSpec gate (pull requests only):** fails when a pull request changes app code under `src/` without touching `openspec/changes/`, unless it has the `no-spec` label (for small fixes). Adding or removing the label re-runs CI. A new `no-spec` label is created in the repo.
- **`ci-passed` job:** sums up the other jobs, so branch protection only needs to require one check.
- Actions are pinned to commit SHAs, and a `dependabot.yml` keeps those pins current (GitHub Actions only, not npm).
- Pin Node 24 in `.nvmrc` and use it in CI. Add OpenSpec as a devDependency so CI runs the same version.
- The build check writes to `dist/` in CI and is not committed. The `workbenches/` output stays built and committed by hand, because the Noctua server serves it from a `git pull` and doesn't build.

## Capabilities

### New Capabilities

_None._

### Modified Capabilities

_None._ CI is tooling only, and the code Knip removes is never called, so app behavior doesn't change and the change skips specs.

## Out of scope

- The Prettier formatting pass and format check: a later step of #105.
- Licence checks on dependencies.
- Failing on vulnerabilities already in the lock file (dependency review only checks what a pull request changes).
- Building or committing `workbenches/` output from CI.
- Running the `e2e/live` and `e2e/local` specs in CI (they need barista-dev or a local Barista).
- Branch protection rules (repo settings, not files).

## Impact

- New `.github/workflows/ci.yml`, `.github/dependabot.yml`, `.gitleaks.toml`, `.nvmrc` and `knip.json`; CLAUDE.md lists the Knip command and the CI jobs.
- `package.json`: adds `knip` and `@fission-ai/openspec`, removes `eslint-plugin-prettier`, adds `knip` and `openspec` scripts.
- Small deletions of unused code in `src/` and `e2e/mocks/`; no behavior change.
