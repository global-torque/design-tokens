# Repository guide

## Ownership

This repository owns shared colors, typography, spacing, radii, brand inputs, and generated design-token artifacts. Component behavior, application layout, and business logic belong to consumers.

## Source map and contracts

`src/tokens.ts` is the TypeScript entry point; token JSON is authoritative input and generated CSS and package artifacts follow from it. `schemas/` describes token data and `release/` holds release outputs. Do not edit generated CSS or artifacts by hand.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.34.5` from the package metadata. Existing checks include `pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `pnpm run test`, and `pnpm run build`. `format:write` mutates files; do not use it as a check.
