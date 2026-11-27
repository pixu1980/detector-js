# Contributing to DetectorJS

Thanks for helping! This project values **zero external dependencies**, **privacy by design**, and **support for old platforms**.

## Quick start

```sh
pnpm install          # dev toolchain (esbuild, eslint, node:test, playwright)
pnpm build            # builds all packages + root bundles (dist/)
pnpm lint             # eslint on packages, test, browser, scripts
pnpm types:check      # tsc --noEmit on the generated .d.ts (test-types/usage.ts)
pnpm test             # unit tests (node:test) + e2e (playwright, chromium+webkit) + smoke
pnpm serve            # serves the site on the first free port
```

## Repo layout (monorepo)

```
packages/
  core/       @detector-js/core       Asserts, FlagsClass, CssFlagsClass, polyfills
  feature/    @detector-js/feature    Feature, AudioFeature, VideoFeature
  software/   @detector-js/software   Browser, Engine, OS
  hardware/   @detector-js/hardware   Platform, Device, CPU, GPU
  detector/   @detector-js/detector   Detector (composer)
browser/      esbuild entry for the UMD/global bundle (window.Detector)
scripts/      build & test orchestration (esbuild, no rollup/babel)
test/         integration smoke + e2e (playwright)
docs/         governance, getting-started, API, privacy, security docs
```

## Rules

1. **No new runtime dependencies - ever.** If you think one is needed, open an issue first (it will likely be closed: we polyfill or implement in-house).
2. **No network, no storage, no telemetry.** The privacy contract in [PRIVACY.md](PRIVACY.md) is a test: `test/e2e/privacy.e2e.js` asserts a page embedding the bundle makes zero requests. Any new capability probe must be read-only or self-cleaning, and added to that test.
3. **Keep it vanilla & old-platform friendly.** Source is ES2016+ with optional chaining used sparingly; the build targets `es2016` (polyfills cover the rest). Avoid APIs like `Map`/`Set` in hot paths without need; keep `assists` in safe mode (`Asserts.one/all(..., true)`).
4. **Style:** run `pnpm lint`. Follow existing patterns (getters + `_checkAssertsResult`, `toFlags`/`toValues`, `get`-prefixed factory methods in `Feature`).

## Adding a new detection

- **Browser/Engine/OS:** add a getter in `packages/software/lib/*.js` following the `Asserts.one/all([...])` + `_reTest` pattern, with a UA-based sanity check in the unit tests table.
- **WebAPI flag:** add a `get*()` method + constructor assignment in `packages/feature/lib/feature.js`, follow alphabetical placement, and add a unit-test assertion. Verify support with MDN Browser Compatibility Data before merging.
- **Values:** add read-only getters (like `pixelRatio`, `deviceMemory`, `touchPoints`).

## Install

```sh
pnpm install
```

Use **pnpm 12**, the major that writes the committed `pnpm-lock.yaml` and the one CI pins.
CI installs with `pnpm install --frozen-lockfile`, so a dependency change means committing the
updated lockfile in the same PR.

No `pnpm approve-builds` step is required. `pnpm-workspace.yaml` allow-lists the only
dependencies whose build scripts are trusted (`esbuild`, `playwright`, `@playwright/test`)
and declares `core-js-pure` as ignored (its postinstall only prints a donation notice,
which is why it used to surface as `ERR_PNPM_IGNORED_BUILDS` on every run). A dependency
that needs a build script is declared there in the same PR that introduces it, never
approved locally.

## Testing

```sh
pnpm test                       # everything
pnpm --filter @detector-js/core test
pnpm exec playwright install chromium   # once, for e2e
```

- Unit tests: `node:test` per package (`packages/*/__tests__/*.test.js`).
- Integration smoke: `test/smoke.js` - real UA table against built bundles.
- E2E: `test/e2e/*.e2e.js` - real Chromium, real `navigator`, privacy (zero requests).

## Pull requests

1. Branch from `main` (the default branch).
2. Keep PRs small; one logical change each.
3. PR checklist: lint ✅, unit ✅, e2e ✅, privacy review ✅, changelog entry (if user-facing), ADR for breaking changes.

## Issue to merge pipeline

```mermaid
flowchart TD
    A[Open issue] --> B{Label issue}
    B -->|good first issue| C[Pick up & work]
    B -->|bug report| D[Triage: verify, reproduce]
    D --> E[Fix & test]
    E -->|pending maintainer review| F[Open PR]
    F --> G[CI passes: lint + test + privacy]
    G --> H[Maintainer review & approve]
    H --> I[Merge to main]
    I --> J[Release notes & changelog]
```

- Issues are labeled on arrival (bug, enhancement, good first issue)
- Good first issues are prioritized for new contributors
- Bug reports go through triage → fix → test → PR pipeline
- All PRs must pass CI (lint, unit, smoke, e2e, privacy contract)
- Merge target is `main`; release notes updated automatically

See [GitHub Docs](https://docs.github.com/en/repositories/managing-your-repository/managing-settings-for-your-repository/enabling-labels-for-your-repository) for label management.

## Commit style
Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, `build:`, with `!` for breaking).

## Releasing (maintainers)
See [GOVERNANCE.md](GOVERNANCE.md): semantic versioning, tagged release, `dist/` rebuilt and verified in CI before tagging. Current next major target: **monorepo restructure**.

## License
By contributing you agree your contributions are licensed under the MIT License (see [LICENSE](LICENSE)).

No Contributor License Agreement (CLA) and no Developer Certificate of Origin (DCO) sign-off is required. Inbound contributions are accepted under the same MIT terms (inbound = outbound); no bot or CI check enforces signatures.