# Handoff: v3 npm release plan consolidation

- **Branch**: `main`
- **Commit range**: `7a26dcf..de7629a` (3 commits ahead of prior tip)
- **Date**: 2026-10-20
- **Document**: `docs/handoff/01-v3-npm-release-plan.md`

## Project Identity

- Description: DetectorJS, zero-dependency platform/environment detector written in ES6
- Version in tree: **2.0.11** (npm latest also 2.0.11; 3.0.0 not published)
- Scoped packages on npm still **0.0.x**

## Session outcome

- Removed `docs/audits/`, `docs/reviews/`, and old `docs/plans/oss.md` after verifying against code
- Single execution plan: `docs/plans/v3-npm-release.md` (Phase A ship 3.0.0; Phase B post-3.0 backlog)
- `docs/roadmap.md` now points only at that plan
- OSS docs added: funding, governance discovery page, releases cadence, GitHub Sponsors + good-first-issue template
- Deps pinned exact in root + bundler example; `package.json` funding field

## ADR Log

| # | Status | Title | Tags |
|---|--------|-------|------|
| 003 | accepted | README static, flex cards, semantic HTML, no em-dash | frontend, documentation, accessibility |
| 002 | accepted | Conventional-commits in-house release script (`pnpm release`) | release, tooling, versioning |
| 001 | accepted | esbuild as build toolchain (replace rollup + babel) | toolchain, build, esbuild |

## Phase A blockers (do next; evidence in plan)

1. Orphan tag `v3.0.0` on origin (commit `5950eca`, not ancestor of HEAD; never on npm) — delete before retag
2. `.d.ts` missing from npm tarballs (`files: ["dist"]` vs types on `index.d.ts` / `lib/*.d.ts`)
3. Root CJS/ESM leave `@detector-js/*` external + `workspace:*` — publish all scoped packages then root; verify rewrite
4. CI/Pages trigger `vanilla`/`master` only; default branch is `main`
5. Install approve-builds friction (`core-js-pure` ignored builds)

## Phase B (after 3.0.0 on npm; in same plan §4)

- More browsers/OS/engines; GPU `family`/`generation`; JSDoc hardening; coverage/size; optional ES5, jsdoc HTML, BCD matrix, benchmarks, CSP guide

## Commits this handoff covers

```
de7629a docs(plan): consolidate v3 npm release plan and OSS docs
41baaac chore(github): add Sponsors funding and good-first-issue template
fc20c16 chore(deps): pin exact versions and add funding metadata
```

## Definition of done for 3.0.0

See `docs/plans/v3-npm-release.md` §5 Phase A: registry at 3.0.0 for root + five scoped packages, types resolve, browser bundle works, tag matches tarball, CI green on `main`.

### Resume Prompt

```prompt
Resume work on detector-js from docs/handoff/01-v3-npm-release-plan.md.
Run `pix_tool_handon` first: it checks which claims in this handoff still hold before any of them are trusted.
Source of truth for work: docs/plans/v3-npm-release.md (Phase A then Phase B).
First step: §1.1–1.2 — confirm 3.0.0 absent from npm, delete orphan tag v3.0.0 (local + origin), then fix package `files` / types so `.d.ts` ship in every tarball (`pnpm pack --dry-run`).
The ADR log and the context snapshot capture what has been decided; do not re-ask answered questions.
Every commit is `type(scope): subject`; the commit-msg hook rejects a scope-less message.
Do not push unless explicitly asked.
```
