# Handoff: Phase A blockers cleared, release cut is the remaining step

- **Branch**: `main`
- **Commit range**: `7a26dcf..ea434a6` (23 commits, all pushed)
- **Date**: 2026-11-27
- **Supersedes**: the blocker list in `docs/handoff/01-v3-npm-release-plan.md` (the plan itself is still the source of truth)
- **Document**: `docs/handoff/02-phase-a-blockers-cleared.md`

## Project Identity

- Description: DetectorJS, zero-dependency platform/environment detector written in ES6
- Version in tree: **2.0.11** (npm latest also 2.0.11; scoped packages still 0.0.6/0.0.7 on npm)
- Single execution plan: `docs/plans/v3-npm-release.md` (26 done / 26 open)

## Session outcome

Every Phase A blocker is closed except the ones that need the publish itself:

| Plan item | State | What changed |
| --- | --- | --- |
| 1.1.1 / 1.1.3 | done | 3.0.0 confirmed absent from npm; no GitHub Release existed |
| 1.1.2 | done | orphan tag `v3.0.0` deleted locally and on origin |
| 1.2.1 to 1.2.3 | done | `files` now ships `index.d.ts` (root) and `lib/*.d.ts` (scoped); verified with `pnpm pack --dry-run` and a strict `tsc` against installed tarballs |
| 1.3.1 / 1.3.2 | done | `pnpm pack` rewrites `workspace:*` to concrete versions; `pnpm -r publish` targets only the five scoped packages, all with `access: public` |
| 1.3.3 | open | needs the registry: smoke install of the real 3.0.0 |
| 1.3.4 | open | optional consumer docs |
| 1.4.1 to 1.4.3 | done | CI/Pages listen on `main`; wording aligned; first green run ever ([46025016166](https://github.com/pixu1980/detector-js/actions/runs/46025016166), `verify (22)` + `verify (24)`) |
| 1.5.1 / 1.5.2 | done | explicit `allowBuilds` denial for `core-js-pure`; silent install verified on a tree without a lockfile; `## Install` section in CONTRIBUTING |
| 1.6.1 to 1.6.3 | done | `pnpm-lock.yaml` committed, pnpm 12 pinned, `--frozen-lockfile` in all three workflows, SECURITY.md corrected |
| 3.4 escalation | done | `## Escalation` table in GOVERNANCE.md |

Two latent failures appeared on the first real CI run and are fixed:

1. the Node 18 matrix leg could not install Playwright 1.62 (requires Node 20+): matrix is now `[22, 24]` (ADR 005)
2. `test/helpers/browser-mock.cjs` and `test/smoke.js` replaced `global.WebAssembly` with a stub, breaking undici's lazy llhttp init and failing `node:test` through unhandledRejection: both mocks now leave the real global alone

## ADR Log

| # | Status | Title | Tags |
|---|--------|-------|------|
| 005 | accepted | Test on the maintained Node LTS lines, not on the library minimum | ci, node, support-matrix |
| 004 | accepted | Commit the pnpm lockfile and install with a frozen lockfile in CI | ci, supply-chain, pnpm, reproducibility |
| 003 | accepted | README static, flex cards, semantic HTML, no em-dash | frontend, documentation, accessibility |
| 002 | accepted | Conventional-commits in-house release script (`pnpm release`) | release, tooling, versioning |
| 001 | accepted | esbuild as the build toolchain (replace rollup + babel) | toolchain, build, esbuild |

## Verified state (do not re-verify blindly)

- `pnpm release --dry-run` computes **`major → 3.0.0`** from `v2.0.11..HEAD`; no tag collision remains
- `pnpm lint`, `pnpm build`, `pnpm types:check`, `pnpm check:size`, `pnpm test`, `pnpm test:coverage`, `pnpm audit --prod`, `pnpm pack --dry-run` green on Node 22 and 24
- Static site rebuilt from markdown (33 pages), no missed twins
- Working tree clean; CI and Pages green on `main`

## Next step

1. `2.1` clean tree on `main`, then `pnpm release --dry-run` (expect 3.0.0)
2. `pnpm release` (or `--skip-publish` first), then `git push && git push --tags`
3. `1.3.3` / `2.5` / `2.6` after the registry has 3.0.0
4. Phase B (§4) only after Phase A definition of done (§5)

## Known warts, deliberately untouched

- `pkg-2-readme.template.md` builds a badge pointing at `/blob/master/LICENSE` (branch gone)
- `CONTRIBUTING.md` still says "next major target: monorepo restructure", which is already shipped
- local branches `master` / `vanilla` are stale; `origin/vanilla` no longer exists
- `docs/adr/README.md` duplicates the generated index in `docs/adr/ADR.md`
- `SECURITY.md` still advertises `^2.0.11` as the version to pin (release window item 3.1)
- no automated guard yet that a declared `types` entry actually lands in the tarball

## Resume Prompt

```prompt
Resume work on detector-js from docs/handoff/02-phase-a-blockers-cleared.md.
Run `pix_tool_handon` first: it checks which claims in this handoff still hold before any of them is trusted.
Source of truth for work: docs/plans/v3-npm-release.md (Phase A then Phase B).
Phase A blockers are closed; the next step is the release cut (§2). Confirm with the user before tagging or pushing a tag.
Every commit is `type(scope): subject`; the commit-msg hook rejects a scope-less message and a multi-value scope.
Do not push unless explicitly asked.
```
