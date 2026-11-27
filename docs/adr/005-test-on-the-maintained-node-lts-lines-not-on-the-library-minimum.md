# 005: Test on the maintained Node LTS lines, not on the library minimum

- **Date**: 2026-11-27
- **Status**: accepted
- **Tags**: ci, node, support-matrix
- **Author**: Emiliano Pisu <pisuemiliano.1980@gmail.com>

## Context

The CI matrix listed Node 18, 20 and 22, but the workflows listened on branches that no longer exist, so they had never run on main. On the first real run the Node 18 leg failed before executing a single test: Playwright 1.62 refuses to install on Node below 20. package.json still declares engines: >=14, which describes what the published bundles can run on, not what the test toolchain supports.

## Decision

Run CI on Node 22 and 24, the two maintained LTS lines, and keep the engines field unchanged because it is a consumer-facing claim about the dist bundles rather than a statement about the test toolchain. A Node line leaves the matrix when it reaches end of life, not when a dev dependency stops supporting it.

## Consequences

Every commit is verified on both supported runtimes, and e2e runs everywhere. The cost is losing a signal for very old runtimes; the es2016 build target and the browser-support docs cover that ground instead.

## What would end this

The library drops its engines: >=14 claim, or Node.js changes its release cadence so that two LTS lines no longer cover the realistic consumer base.

## Alternatives Considered

1. Keep Node 18 and skip the e2e step there: half the matrix would test a subset of the suite, and the runtime is end-of-life.
1. Test only the newest line: cheaper, but a regression that only shows on the older maintained LTS would reach users.
1. Raise engines to >=20 to match the toolchain: that would drop consumers the bundles still work for, for no product reason.
