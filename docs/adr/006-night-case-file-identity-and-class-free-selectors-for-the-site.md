# 006: Night case file identity and class free selectors for the site

- **Date**: 2026-11-27
- **Status**: accepted
- **Tags**: frontend, css, design, accessibility
- **Author**: Emiliano Pisu <pisuemiliano.1980@gmail.com>

## Context

The published site used a generic dark theme with violet and teal gradients, pill badges and large radii, so it looked like any other generated landing page. The footer was also broken. The global nav rule that sets the header height also matched the footer columns, so each column heading sat to the left of its list and every list overflowed the sixty pixel bar.

## Decision

Give the site one identity called night case file. Bottle green dark ground, a single amber lamp accent, stamp red for seals, serif display headings, monospace labels, folder tabs and exhibit numbers. Element and attribute selectors only, with data attributes as component hooks and body data page for context. Flex first layout. Every chrome selector is scoped to its landmark so a footer column cannot inherit header geometry.

## Consequences

One stylesheet vocabulary with no classes and no inline styles, and a footer that cannot inherit header height. axe stays clean with one h1 and unskipped headings on every page. The cost is that components now depend on data attributes, and the three hand written pages still duplicate the chrome.

## What would end this

A component generator or CSS framework owns the tokens and the chrome, making the hand written attribute hooks redundant.

## Alternatives Considered

1. Keep the existing dark theme and only fix the footer, which is fastest but leaves the identity generic. Use an aged paper archive look instead, equally distinctive but a full inversion of the dark pages. Keep component classes and only retheme colors, smaller diff but keeps the unscoped nav failure mode.
