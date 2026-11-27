# Plan: detector-js 3.0.0 npm release + post-3.0 backlog (vanillaJS)

- **Date**: 2026-10-20 - **Re-verified**: 2026-11-27 (all Phase A blockers re-checked against the repo, the registry and the tag list; none had been resolved in the meantime)
- **Goal**: publish the vanillaJS monorepo as **detector-js@3.0.0** and synced **@detector-js/\*@3.0.0** on npm, then continue with the verified post-3.0 backlog
- **Baseline verified**: `main` at `2.0.11`, npm latest `detector-js@2.0.11`, scoped packages on npm still `0.0.x`
- **Source of truth**: this file only. Prior `docs/audits/*`, `docs/reviews/*`, and `docs/plans/oss.md` were removed after code verification. Product items below supersede the checklist framing in `docs/roadmap.md` for execution tracking.

Every checkbox was checked against the repo (or against `npm view` / `pnpm pack --dry-run`). Do not invent work; mark `[x]` only when the code or registry proves it.

**Phases**

| Phase | When | Sections |
| --- | --- | --- |
| A - Ship 3.0.0 | Blocks npm major | 1, 2, 3, 5 |
| B - After 3.0.0 is on npm | Must not delay publish | 4 |

---

## 0. Already done (do not re-implement)

Verified on `main` / in tree:

- [x] VanillaJS monorepo: `packages/{core,feature,software,hardware,detector}` are ES6 `.js` sources (no TypeScript implementation)
- [x] Zero external runtime dependencies; internal deps use workspaces
- [x] Build toolchain: esbuild (`scripts/build.mjs`), marked docs, JSDoc → `.d.ts` (`scripts/build-dts.mjs`)
- [x] Breaking v3 behaviors documented in `docs/migration.md` (named exports, `cssFlags` default `false`, `upgrade()`, detection fixes)
- [x] Full MDN Web API catalog in `Feature` (`scripts/update-webapis.mjs`; ~1021 interface flags)
- [x] Apple Silicon / Client Hints OS upgrade path in source
- [x] Release tooling: `pnpm release` / `--dry-run` / `--skip-publish` (`scripts/release.mjs`)
- [x] ADR folder with 001–003; governance, funding, releases, CONTRIBUTING, CoC, SECURITY
- [x] OSS plan F1–F5 from the deleted plan (governance links, contribution pipeline, CLA/DCO explicit non-requirement, funding transparency, release cadence docs)
- [x] `pnpm release --dry-run` currently computes **next = 3.0.0** from `2.0.11` + breaking commits on `v2.0.11..HEAD`

---

## 1. Blockers before `pnpm release` (must fix) — Phase A

### 1.1 Orphan `v3.0.0` tag (never published to npm)

Evidence:

- Local + `origin` tag `v3.0.0` → commit `5950eca` (`chore(release): 3.0.0`)
- That commit is **not** an ancestor of `HEAD` (`git merge-base --is-ancestor v3.0.0 HEAD` fails)
- Working tree / `package.json` were reset to baseline **2.0.11** after that tag
- `npm view detector-js version` → **2.0.11** (3.0.0 never landed on the registry)
- `git describe --abbrev=0 --tags` on `HEAD` → `v2.0.11`, so release math is fine, but `git tag v3.0.0` will collide

- [x] **1.1.1** Confirm 3.0.0 is absent from npm (`npm view detector-js versions`) - verified 2026-11-27: latest is `2.0.11`, the version list has no `3.0.0`
- [x] **1.1.2** Delete orphan tag locally and on origin: `git tag -d v3.0.0` then `git push origin :refs/tags/v3.0.0` - done 2026-11-27: local tag removed (was `5950eca`) and `[deleted] v3.0.0` pushed to origin; `git ls-remote --tags origin` no longer lists it
- [x] **1.1.3** If a GitHub Release exists for that tag, delete it so the real 3.0.0 can be announced later - verified 2026-11-27: `gh release list` returns only `v2.0.3`, so there is nothing to delete

### 1.2 Type declarations missing from published tarballs

Evidence from `pnpm pack --dry-run` / `pnpm -r pack --dry-run`:

- Root `files: ["dist"]` and `types: "./index.d.ts"` → tarball has **no** `index.d.ts`
- Each `@detector-js/*` has `files: ["dist"]` and `types` / `exports.types` pointing at `./lib/*.d.ts` → tarball has **no** `lib/` and **no** `.d.ts`

- [x] **1.2.1** Ship types with the package. Prefer one of:
  - expand `files` to include `index.d.ts` (root) and `lib/**/*.d.ts` (scoped), **or**
  - emit `.d.ts` into `dist/` and point `types` / `exports.types` there
  - done 2026-11-27, first option: root `files: ["dist", "index.d.ts"]`; each `@detector-js/*` `files: ["dist", "lib/*.d.ts"]` (the 17 `.d.ts` are already tracked in git, so no build-order dependency for pack)
- [x] **1.2.2** Re-run pack dry-run and confirm `.d.ts` appear in every tarball - verified 2026-11-27: root ships `index.d.ts` (+ 21 `dist/` files); `core` ships `lib/{asserts,core,cssFlagsClass,flagsClass}.d.ts`, `feature` 3, `hardware` 5, `software` 4, `detector` 1
- [x] **1.2.3** Keep `pnpm types:check` green after the packaging change - `pnpm types:check` exit 0, `pnpm lint` exit 0, `pnpm -r test` exit 0 (2026-11-27)

### 1.3 Publish graph: root CJS/ESM + `workspace:*`

Evidence:

- Root `dist/detector.js` / `dist/detector.mjs` leave `@detector-js/*` as **externals** (by design in `scripts/build.mjs`)
- Root and several packages declare `"workspace:*"` deps
- Browser IIFE bundles are self-contained (OK for CDN / `<script>`)
- Scoped packages on npm are still **0.0.x** from the old TS era

- [x] **1.3.1** On publish, ensure pnpm rewrites `workspace:*` → concrete `3.0.0` (verify with packed `package.json` or a dry publish) - verified on the packed manifests 2026-11-27: `@detector-js/detector` tarball declares `@detector-js/{core,feature,hardware,software}: 2.0.11` (same mechanism yields `3.0.0` after the bump)
- [x] **1.3.2** Publish order: all `@detector-js/*` first, then root `detector-js` (already the order in `scripts/release.mjs`) - verified 2026-11-27: `pnpm -r publish --dry-run` targets exactly the five scoped packages (`core`, `feature`, `hardware`, `software`, `detector`) and never the workspace root, then `release.mjs` runs `pnpm publish` for `detector-js`; all six manifests carry `publishConfig.access: public`, so no scoped package hits a 402
- [ ] **1.3.3** Smoke-install from a temp dir: `npm i detector-js@3.0.0` and `npm i @detector-js/detector@3.0.0` and run a require/import of `Detector`
  - partial 2026-11-27 (local tarballs): the five scoped tarballs install into a temp project, `tsc --strict` against the shipped `lib/*.d.ts` is clean, and `new Detector('ua', true, false)` runs under the mocked DOM from `test/smoke.js`. The root tarball cannot be smoke-installed before publish because its deps still resolve to unpublished `@detector-js/*@3.0.0`
- [ ] **1.3.4** (Optional hardening) document that Node/bundler consumers of the root package need the scoped packages as transitive deps; CDN users use `detector.browser*.min.js` only

### 1.4 CI / Pages vs default branch `main`

Evidence:

- `.github/workflows/ci.yml` and `pages.yml` used to trigger on `vanilla` / `master` only
- `origin/HEAD` -> **main**; `git ls-remote --heads origin` lists **only** `refs/heads/main`, so `vanilla` / `master` are gone from the remote
- CONTRIBUTING used to name `vanilla` as the merge target

- [x] **1.4.1** Add `main` to CI and Pages `on.push.branches` (keep `vanilla`/`master` if still used) - done 2026-11-27: both workflows now `branches: [main]`; `vanilla`/`master` dropped because the remote has neither
- [x] **1.4.2** Align CONTRIBUTING / docs/releases merge-target wording with the real default branch - done 2026-11-27: `CONTRIBUTING.md` (branch step, mermaid `Merge to main`, merge-target bullet) and `docs/releases.md` (cadence paragraph); the stale `v3.0.0` mention in the releases history is removed (never published, tag deleted), and the static pages were regenerated
- [x] **1.4.3** Confirm a green CI run on the release commit (lint, build, types, size, coverage, test, `pnpm audit --prod`, pack dry-run) - done 2026-11-27: [run 46025016166](https://github.com/pixu1980/detector-js/actions/runs/46025016166) green on both matrix legs (`verify (22)`, `verify (24)`) for commit `8c45852`; Pages deploy [run 46025016330](https://github.com/pixu1980/detector-js/actions/runs/46025016330) green as well. Two latent failures surfaced on the first real run, both fixed here:
  - the Node 18 leg died before any test (Playwright 1.62 requires Node 20+), so the matrix now covers the two maintained LTS lines **22 and 24**; the library's `engines: >=14` claim is unchanged because it describes consumers, not the test toolchain
  - `test/helpers/browser-mock.cjs` and `test/smoke.js` replaced `global.WebAssembly` with a stub holding only `compile`; Node's undici lazily instantiates llhttp through `WebAssembly.instantiate` and rejected after the tests ended, so `node:test` failed the run (unhandledRejection) while every assertion passed. Both mocks now leave the real global alone
  - local reproduction with the same Node versions: `pnpm test` 55/55 e2e+unit+smoke pass, `pnpm test:coverage` 87.9% (22) and 88.7% (24)

### 1.5 Install / approve-builds friction

Evidence:

- `pnpm-workspace.yaml` allow-lists builds for esbuild / playwright only
- Every `pnpm <script>` used to fail the pre-run install with `ERR_PNPM_IGNORED_BUILDS: core-js-pure@3.51.0` (transitive: `aria-query` -> `@babel/runtime-corejs3` -> `core-js-pure`)
- `core-js-pure@3.51.0` has a single `postinstall` that only prints a donation notice, wrapped in `try/catch`

- [x] **1.5.1** Ensure clean `pnpm install` on a fresh clone (approve or avoid needing ignored build scripts for release) - fixed 2026-11-27 in pnpm 12 syntax: `allowBuilds: { ..., 'core-js-pure': false }` (an explicit deny). Verified on a copy of the tree with no `pnpm-lock.yaml` (the lockfile is gitignored): `pnpm install` exit 0 with zero `ERR_PNPM_IGNORED_BUILDS` / approve-builds output, `esbuild` resolved its binary, `pnpm build` and `build-dts` then succeeded in that copy. In-place installs are silent too
- [x] **1.5.2** Document the approve-builds expectation in CONTRIBUTING if it remains required for esbuild/playwright - done 2026-11-27: new `## Install` section in `CONTRIBUTING.md` states that no `pnpm approve-builds` step is needed, which scripts are trusted, and that a new dependency needing a build script must be declared in `pnpm-workspace.yaml` in the same PR

---

### 1.6 Reproducible installs / supply chain (found in the 2026-11-27 re-check)

Evidence:

- `pnpm-lock.yaml` was listed in `.gitignore` and untracked, so a clone resolved dependency versions from scratch (observed on a copy of the tree: `@playwright/test` 1.62.1 vs 1.65.1 available, etc.)
- `SECURITY.md` claimed the dev toolchain was "pinned by `pnpm-lock.yaml`", which was false
- CI ran pnpm 9 with `pnpm install --frozen-lockfile=false`, while the workspace config uses pnpm 12 settings (`allowBuilds`)

- [x] **1.6.1** Stop ignoring the lockfile and commit it - done 2026-11-27: removed from `.gitignore`, `pnpm-lock.yaml` committed (99 KB, `lockfileVersion: '9.0'`)
- [x] **1.6.2** Align CI with the lockfile - done 2026-11-27: `ci.yml`, `pages.yml`, `publish.yml` pin `pnpm` 12 and run `pnpm install --frozen-lockfile`; verified on a clean copy of the tree (install exit 0, 291 packages, zero `ERR_PNPM_IGNORED_BUILDS`)
- [x] **1.6.3** Correct the supply-chain claim in `SECURITY.md` - done 2026-11-27: exact manifest versions + committed lockfile + frozen CI installs + per-dependency build-script authorisation; `CONTRIBUTING.md` states that pnpm 12 writes the lockfile and that dependency changes commit the updated lockfile

---

## 2. Release cut (execute once blockers are green) — Phase A

- [ ] **2.1** Working tree clean except intentional release edits; on `main` (or agreed release branch)
- [ ] **2.2** `pnpm release --dry-run` → expect `major → 3.0.0`, range from `v2.0.11`
- [ ] **2.3** `pnpm release` (or `--skip-publish` then manual publish after checks)
  - bumps root + `packages/*/package.json` to `3.0.0`
  - prepends `CHANGELOG.md` Version 3.0.0
  - rebuilds `dist/`, README, docs HTML, SRI snippets
  - commit + tag `v3.0.0`
  - `pnpm -r publish` then `pnpm publish`
- [ ] **2.4** `git push && git push --tags`
- [ ] **2.5** Verify registry: `npm view detector-js version` → `3.0.0`; same for all five `@detector-js/*`
- [ ] **2.6** GitHub Release for `v3.0.0` (notes from CHANGELOG); watchers notified per `docs/releases.md`
- [ ] **2.7** Pages deploy for the docs site (workflow on `main` after 1.4)

---

## 3. Docs / consumer readiness (same release window) — Phase A

- [ ] **3.1** README / examples / SECURITY pin lines show **3.0.0** (release script + `pnpm readme` should cover most of this)
- [ ] **3.2** `docs/migration.md` checklist remains the consumer guide; regenerate HTML via `pnpm build` / `build-docs`
- [ ] **3.3** Close the version story: docs that still advertise baseline `2.0.11` as "current" after publish must say 3.x
- [ ] **3.4** Finish thin OSS leftovers only if still missing after publish prep (not invent new process docs):
  - [x] Escalation path: one short section in `GOVERNANCE.md` or `CONTRIBUTING.md` (maintainer vs donor; how to escalate) — today funding independence is in `docs/funding.md`, roles in `GOVERNANCE.md`, but no explicit escalation heading - done 2026-11-27: `GOVERNANCE.md` gains an `## Escalation` table covering technical disagreement (veto/override + owner tie-break), conduct, security and donor/funding disputes, each pointing at the existing doc; states that no payer or committee sits above the maintainer. `GOVERNANCE.html` regenerated; no em dash added
  - [ ] ADR process pointer already in `GOVERNANCE.md`; keep using `docs/adr/` for future breaking changes

---

## 4. Post-3.0 backlog (was "out of scope for 3.0.0") — Phase B

Do **not** start these until Phase A definition of done (§5) is met. Evidence for each item comes from `docs/roadmap.md` and current source; none of these block the npm major.

### 4.1 P1 - Detection coverage

- [ ] **4.1.1 More platforms / browsers / OSs** — expand UA tables in `packages/software/lib/{browser,engine,os}.js`; verify against MDN BCD before merge (`CONTRIBUTING.md` → Adding a new detection); add smoke/unit rows
- [ ] **4.1.2 GPU / vendor parsing** — normalize identities: Apple M-series (M1…M5, Pro/Max/Ultra), NVIDIA GeForce, AMD Radeon, Intel Iris/Arc; expose structured `gpu.family` / `gpu.generation` in addition to raw WebGL strings (today `packages/hardware/lib/gpu.js` only sets vendor/model/renderer from `WEBGL_debug_renderer_info`)

### 4.2 P1 - Types hardening (beyond shipping .d.ts in the tarball)

§1.2 only requires **shipping** what `build-dts` already emits. After 3.0.0:

- [ ] **4.2.1** Richer JSDoc: `@typedef`, generics, `@memberof` mapping in `scripts/build-dts.mjs`
- [ ] **4.2.2** Keep `pnpm types:check` green as public API grows
- [ ] **4.2.3** Align generated root `index.d.ts` with named-export consumer usage in `test-types/usage.ts`

### 4.3 P2 - Maintenance and hardening

- [ ] **4.3.1** Bugfixes and compat as reported
- [ ] **4.3.2** Raise line coverage above current ~89% threshold path (`pnpm test:coverage`)
- [ ] **4.3.3** Keep size budget green (`pnpm check:size` in CI)

### 4.4 Backlog / ideas

- [ ] **4.4.1 True ES5 bundle** — esbuild cannot transpile classes/const/default-args to ES5; only a Babel legacy pass would work; weigh size vs IE11-era value; open an issue before implementing
- [ ] **4.4.2 jsdoc HTML docs** — committed `docs/*.html` from old jsdoc era are partly superseded by marked pages; regenerate with modern tooling **or** retire stale HTML in favor of marked static pages
- [ ] **4.4.3 Browser-support matrix** — formalize per-flag support table (MDN-driven JSON) linked from `docs/browser-support.md`
- [ ] **4.4.4 Benchmarks** — startup/perf micro-benchmark (esbuild metafile + CI chart)
- [ ] **4.4.5 CSP guide** — document `connect-src` / `script-src` recommendations when embedding the bundle (library makes zero network calls by design; see `PRIVACY.md`)

### 4.5 Non-goals (never)

- No runtime dependencies (external network / storage / telemetry = rejected)
- No server-side components; no data collection (`PRIVACY.md`)

---

## 5. Definition of done

### Phase A (3.0.0 shipped)

All of the following must be true:

1. `npm view detector-js version` and `npm view @detector-js/{core,detector,feature,hardware,software} version` all return `3.0.0`
2. Fresh install can `import { Detector } from 'detector-js'` and resolve types
3. CDN / browser path works with `dist/detector.browser.min.js` (or jsDelivr/unpkg pin) without Node
4. Tag `v3.0.0` points at the commit that matches the published tarball
5. CI green on `main` for that commit
6. Sections **1–2** checkboxes are all `[x]` (section **3** as needed for consumer-facing accuracy)

### Phase B (post-3.0)

- Sections **4.1–4.3** progress as prioritized minors/patches after 3.0.0
- Sections **4.4** remain optional; **4.5** stays forever rejected
