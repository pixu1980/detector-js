# Releases

## Cadence

There is **no fixed calendar schedule**. Releases are cut **on demand** when
merged changes warrant one:

- A breaking change (`!` in a conventional commit subject) triggers a **major**.
- A `feat` triggers a **minor**.
- Anything else (`fix`, `perf`, `docs`, `chore`, …) triggers a **patch**.

The version is computed from conventional commits since the last tag
(`scripts/release.mjs`), so contributors can plan around a simple rule:
**merge to `vanilla`, and the next release picks it up with the correct
SemVer bump automatically.**

History confirms the on-demand pattern: release bursts follow development
activity (for example several tags on 2023-05-29, then `v2.0.11` and `v3.0.0`
in August 2026), with quiet periods in between.

## Process (maintainers)

1. `pnpm release --dry-run` — preview the bump, changelog, and publish plan.
2. `pnpm release` — bump (root + workspace packages in sync), changelog,
   rebuild `dist/`, full test suite, commit + tag (`vX.Y.Z`), `npm publish`.
3. Pushing a `v*` tag triggers the publish-check workflow (pack dry-run for
   every workspace package).

See [GOVERNANCE.md](../GOVERNANCE.md) (`Releases & versioning`) and
[CONTRIBUTING.md](../CONTRIBUTING.md) (`Releasing`) for the full rules.

## Announcements

Every release is announced in two places:

- [GitHub Releases](https://github.com/pixu1980/detector-js/releases) —
  per-tag notes, the primary announcement channel. Watch the repository
  (Releases only) to get notified.
- [CHANGELOG.md](../CHANGELOG.md) — full history in the repo.

There is no mailing list or separate announcement feed. If you need to plan
around an upcoming release (for example a breaking major), open an issue and
ask for the timing.
