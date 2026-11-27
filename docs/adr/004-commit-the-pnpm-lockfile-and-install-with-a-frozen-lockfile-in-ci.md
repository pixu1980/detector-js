# 004: Commit the pnpm lockfile and install with a frozen lockfile in CI

- **Date**: 2026-11-27
- **Status**: accepted
- **Tags**: ci, supply-chain, pnpm, reproducibility
- **Author**: Emiliano Pisu <pisuemiliano.1980@gmail.com>

## Context

pnpm-lock.yaml sat in .gitignore while every dependency was pinned to an exact version in package.json. A clone therefore resolved the dependency graph again from the registry, so two checkouts of the same commit could install different code. SECURITY.md claimed the toolchain was pinned by the lockfile, and CI ran pnpm 9 with --frozen-lockfile=false, so nothing enforced a resolution at all.

## Decision

Track pnpm-lock.yaml in git, pin pnpm 12 (the major that writes it and understands the allowBuilds map used by the workspace config) in every workflow, and install with pnpm install --frozen-lockfile. A dependency change must commit the updated lockfile in the same pull request.

## Consequences

Installs are reproducible and reviewable: a lockfile diff shows exactly which versions a change brings. CI fails on a stale lockfile instead of resolving silently. Cost: every dependency bump touches a 99 KB file, and contributors must use pnpm 12 to avoid rewriting it in a different format.

## What would end this

The project drops pnpm for another package manager, or a dependency resolution strategy makes the lockfile redundant.

## Alternatives Considered

1. Keep the lockfile out of git and rely on exact versions only: exact manifests pin direct dependencies but not the transitive graph, and npm-style resolution can still shift.
1. Track the lockfile but keep --frozen-lockfile=false in CI: the lockfile would be advisory and fixes would silently drift.
1. Pin pnpm 9 in CI to match the previous setup: pnpm 9 does not read the allowBuilds map, so build-script authorisation and the resolution would diverge between local runs and CI.
