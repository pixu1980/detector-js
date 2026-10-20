# Architecture Decision Records

Every decision this project has taken, newest first. The numbered files in
this directory are the source of truth; this index is generated from them by
`pix_tool_process_adr`, so editing it by hand is work the next call throws away.

## Index

| #                                                                                           | Title                                                                           | Date       | Status   | Tags                                                     |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ---------- | -------- | -------------------------------------------------------- |
| [003](003-readme-statico-card-flex-senza-shrink-html-semantico-e-convenzione-no-em-dash.md) | README statico, card flex senza shrink, HTML semantico e convenzione no-em-dash | 2026-08-26 | accepted | frontend, documentation, accessibility, git-hygiene, css |
| [002](002-conventional-commits-driven-in-house-release-script-pnpm-release.md)              | Conventional-commits driven in-house release script (pnpm release)              | 2026-08-25 | accepted | release, tooling, versioning                             |
| [001](001-use-esbuild-as-the-build-toolchain-replace-rollup-babel.md)                       | Use esbuild as the build toolchain (replace rollup + babel)                     | 2026-08-25 | accepted | toolchain, build, esbuild                                |

## What each decision says

The opening sentence of each decision and of what it cost, lifted from the
file. Where a line stops short the rest is in the ADR.

| ADR                                                                                         | Decision                                                                                                                                                                                                                       | Consequence                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [003](003-readme-statico-card-flex-senza-shrink-html-semantico-e-convenzione-no-em-dash.md) | Il template del README resta markdown statico senza blocchi handlebars non processati; le feature card della home page usano flex layout con flex-grow: 1 e flex-shrink: 0 (mai shrink); la home page adotta HTML semantico... | Positivi: README pubblicato pulito, card che riempiono lo spazio senza collassare, pannello dati navigabile da screen reader, cronologia git coerente senza caratteri tipografici problematici.                                |
| [002](002-conventional-commits-driven-in-house-release-script-pnpm-release.md)              | Implement an in-house, zero-dependency release script (scripts/release.mjs) driven by Conventional Commits: it analyzes the commit range since the last ancestor tag, computes the next SemVer (any BREAKING → major, else...  | Positive: zero new dependencies (fits the 0-dep ethos); single synced version for root + all @detector-js/* packages; version + changelog derived deterministically from conventional commits; dry-run mode; prints CDN/SRI... |
| [001](001-use-esbuild-as-the-build-toolchain-replace-rollup-babel.md)                       | Adopt esbuild (JS API in scripts/build.mjs and per-package scripts) as the single bundler/transpiler.                                                                                                                          | Positive: one fast binary instead of 8 deprecated packages; deterministic define-based version injection; correct global export (new Detector()); simpler scripts; esbuild target es2016 + bundled polyfills keeps legacy...   |

## By theme

Tags carried by 3 or more decisions. A decision appears under every
theme it carries, and the early ADRs that predate the tag field are listed last.

## Operating rules

- Record a structural decision with `pix_tool_process_adr`, when it is taken.
- Never rewrite an accepted decision. Supersede it with a new one that says why.
- Never edit this file. Edit the ADR and let the next call regenerate it.
