# Design

## Context

Checks available today, all passing locally: `npm run type-check`, `npm run lint`, `npm run test` (Vitest, 311 tests in about 40s), `npm run test:e2e` (Playwright on Chromium against `vite --mode e2e`, with the fake Minerva and GOlr in `e2e/mocks/`) and `openspec validate --all`. `package-lock.json` is committed, so `npm ci` works.

Unlike the Visual Pathway Editor, this repo commits `.env.production`, and it sets `VITE_OUTPUT_PATH=workbenches/noctua-standard-annotations/public`. `vite.config.ts` reads the output path with `loadEnv`, where a variable already in the process environment wins over the env file.

`npx knip` with no config reports the committed `workbenches/` bundles as unused files, 1 unused devDependency, 24 unused exports, 3 unused exported types and 20 unused enum members (in `Relations` and `RootTypes`).

## Goals / Non-Goals

**Goals:**
- One workflow that is green on its first run and fails a PR when a check fails, a secret is committed, a vulnerable dependency is added, or new unused code or dependencies appear.
- The same job layout and names as the Visual Pathway Editor's CI, so both repos read alike.

**Non-Goals:**
- Prettier (a later step of #105); licence checks; committing build output; branch protection.

## Decisions

**1. Jobs: `changes`, `openspec-change`, `checks`, `e2e`, `secret-scan`, `dependency-review`, `ci-passed`.**
- `checks` runs `npm ci`, then OpenSpec validate, type-check, lint, Knip, unit tests and the build as sequential steps on `ubuntu-latest`.
- `e2e` is its own job, so it runs in parallel with `checks` and its failure is easy to spot.
- `ci-passed` has `needs:` on every other job and `if: always()`, and fails if any of them failed or was cancelled. Skipped jobs (the PR-only ones on pushes) count as fine.

**2. Build check: `npx vite build --mode production` with `VITE_OUTPUT_PATH=dist`.**
Type-check already covers `tsc`. The env override sends the output to `dist/`, so the committed `workbenches/` output in the runner's checkout isn't touched, and `dist/` is thrown away with the runner.

**3. Knip.**
- Add `knip` as a devDependency and an `npm run knip` script, run in `checks` after lint.
- `knip.json` ignores `workbenches/**` (committed build output). Knip's Vite, Vitest, Playwright and ESLint plugins find the entry points: `index.html`, `tests/**`, `e2e/**` and the config files.
- Enum member checks are off: `Relations` and `RootTypes` are vocabularies of GO and RO ids, kept whole even when the app uses only some of them.
- Everything else Knip reports today is cleaned up in this change: an export used only in its own file loses `export`; an unused `export default <slice>.reducer` is deleted (the store uses `slice.reducer`); `apiService` keeps only its default export; code nothing calls is deleted; `eslint-plugin-prettier` is removed (`eslint.config.js` uses only `eslint-config-prettier`).

**4. E2E.**
On `ubuntu-24.04`, not `ubuntu-latest`: that is Ubuntu 26.04, where Playwright 1.60 can't install Chromium's dependencies. `npx playwright install --with-deps chromium`, then `npm run test:e2e`. With `CI` set by Actions, `playwright.config.ts` already forbids `.only`, retries twice, runs one worker, starts its own server and uses the `github` and `html` reporters. On failure, `actions/upload-artifact` uploads `playwright-report/` and `test-results/` for 14 days. The `e2e/live` and `e2e/local` specs skip themselves without `LIVE` / `LOCAL`.

**5. Secret scan: gitleaks binary, pinned and checksum-verified, scanning only the new commits.**
Same as the Visual Pathway Editor: gitleaks `8.30.1`, sha256 checked before extracting, `fetch-depth: 0`, range `base.sha..head.sha` on a PR, `before..sha` on a push, or just `sha` when `before` is empty or all zeros. `.gitleaks.toml` extends the default rules.
*Alternative:* `gitleaks/gitleaks-action`. Rejected: it needs a licence key for organisation repos.

**6. Dependency review on pull requests only.**
`actions/dependency-review-action` with `fail-on-severity: moderate` and `fail-on-scopes: runtime, development`.

**7. Pinned actions and Dependabot.**
- `actions/checkout` v7.0.1 `3d3c42e5aac5ba805825da76410c181273ba90b1`
- `actions/setup-node` v7.2.0 `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce`
- `actions/dependency-review-action` v5.0.1 `bbc44d14a204704ccc493733616cd1e93a0321ec`
- `actions/upload-artifact` v7.0.2 `cf430e030ddbb5b0abf93d22962f4752f3646cd9`
- `dorny/paths-filter` v4.0.3 `ceb8a2b8f2d89434be7ff52d3de7ec3738c5cc9d`

`.github/dependabot.yml` updates only the `github-actions` ecosystem, weekly.

**8. Triggers and runtime.**
`pull_request` (types `opened, synchronize, reopened, labeled, unlabeled`, so the `no-spec` label re-runs CI) and `push` on `main` and `dev`. Node from `.nvmrc` (`24`) with npm caching. Workflow-level `permissions: contents: read`. A `concurrency` group per ref cancels superseded runs.

**9. OpenSpec gate and validation.**
- A `changes` job (PRs only) runs `dorny/paths-filter` with `code: src/**` and `openspec-change: openspec/changes/**`.
- An `openspec-change` job fails when `code` is true, `openspec-change` is false and the PR has no `no-spec` label. Only `src/` counts as code, so test-only, CI-only and docs PRs never need the label.
- `checks` runs `npx openspec validate --all --no-interactive`. `@fission-ai/openspec` is pinned as a devDependency at the version used locally (`1.15.0`), so CI and local runs agree.

## Risks / Trade-offs

- [E2E is slower and flakier on a shared runner] → Playwright's CI settings retry twice; the report is uploaded on failure to tell a flake from a real failure.
- [Knip false positives on a later PR] → Fix the config (an entry or an ignore) rather than adding an export for its own sake; ignore a dependency only with a comment saying why.
- [gitleaks false positives in minified bundles] → Checked locally over recent history, including a build commit, before the PR, and allowlisted narrowly.
- [Dependency review needs the repo's dependency graph] → On by default for public repos. If the job errors on that, enable it in repo settings.
