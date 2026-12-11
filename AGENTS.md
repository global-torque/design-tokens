# Repository guide

## Ownership

This repository owns shared colors, typography, spacing, radii, brand inputs, and generated design-token artifacts. Component behavior, application layout, and business logic belong to consumers.

## Source map and contracts

`src/tokens.tokens.json` is the authoritative token input. `scripts/build.mjs` generates `dist/index.css` for the package; generated output is not committed. Do not edit generated CSS or artifacts by hand.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.34.5` from the package metadata. Run `pnpm run ci` for formatting, lint, and package build/pack checks. `format:write` mutates files; do not use it as a check.
