# Tasks

## 1. Core checks

- [x] 1.1 Add `.nvmrc` containing `24`. Verify that `node --version` locally matches major 24.
- [x] 1.2 Add `.github/workflows/ci.yml` with the triggers, permissions and concurrency from design decision 8, and the `checks` job (design decisions 1 and 2). Verify that the YAML parses.
- [x] 1.3 Verify locally: `npm run type-check`, `npm run lint`, `npm run test`, and `VITE_OUTPUT_PATH=<scratch dir> npx vite build --mode production` leaves `workbenches/` unchanged.

## 2. Knip

- [x] 2.1 Add `knip` as a devDependency, a `knip` script and `knip.json` (design decision 3). Remove `eslint-plugin-prettier`.
- [x] 2.2 Clean up what Knip reports (design decision 3). Verify that `npm run knip`, type-check, lint and unit tests pass.

## 3. E2E

- [x] 3.1 Add the `e2e` job (design decision 4). Verify that the YAML parses and that `CI=1 npm run test:e2e` passes locally.

## 4. Security checks

- [x] 4.1 Add the `secret-scan` job and `.gitleaks.toml` (design decision 5). Run gitleaks locally over recent history, including at least one build commit; allowlist only confirmed false positives, and report any real finding before going further.
- [x] 4.2 Add the `dependency-review` job (design decision 6) and `.github/dependabot.yml` (design decision 7). Verify that the YAML parses.

## 5. OpenSpec checks

- [x] 5.1 Add `@fission-ai/openspec` (`1.15.0`) as a devDependency and an `openspec` script, the `changes` and `openspec-change` jobs, and the validate step (design decision 9). Verify that `npx openspec validate --all --no-interactive` passes.
- [x] 5.2 Create the `no-spec` label in the repo. Verify with `gh label list`.

## 6. Summary and verification

- [x] 6.1 Add the `ci-passed` job, needing every other job (design decision 1).
- [x] 6.2 Push the branch and open the PR into `main`. Verify that every job passes and `ci-passed` is green.

## Workflow follow-up

- Tick the matching boxes on #105 after the PR merges.
- Archive the change after merge.
