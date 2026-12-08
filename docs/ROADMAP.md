---
type: roadmap
summary: Open work on the JS bindings, as releases in priority order with no dates. The detail behind each line is its entry in docs/BACKLOG.md.
---

# Roadmap

In priority order. Each item is one release, and each line under it is an entry in
[`BACKLOG.md`](BACKLOG.md).

Each release follows the core crate's release of the same number: the core ships first, and
this package pins the core to an exact version. A security patch ships at once.

1. 1.4.0: follows core 1.4
   - Core 1.4.0, with tests for the fixes it brings (B1)
   - An enum drift test against the core (B2)
   - `wasm-opt` back on for the published build (B3)
   - A TypeScript typecheck in CI (B4)
   - A pinned `wasm-pack` in CI (B5)
2. 1.5.0: follows core 1.5
   - Core 1.5.0 (B6)
   - A runtime smoke test for the web and bundler builds (B7)
   - `Float64Array` in the TypeScript input types (B8)
   - `breakDownTrendsWithConfig`: a config object in place of nine arguments (B9)
   - An `examples/` directory (B10)
   - A CI job that builds against the core's 2.0 release candidate (B11)
3. 2.0.0: follows core 2.0
   - Core 2.0, and the deprecated wrappers removed (B12)
   - The decision on parameterised variants (B13)
   - The duplicate `[1.0.0]` changelog heading (B14)
4. 2.1.0: measured performance
   - A JS benchmark (B15)
   - The specialised part of `basic_indicators`, if B13 allows it (B16)
   - Tests for more than one model variant per indicator (B17)
5. 2.2.0: follows core 2.2
   - Streaming bindings, if the non-goal is reopened (B18)
6. Unscheduled
   - Array-conversion helpers extracted (B19)
   - A hosted playground page (B20)
   - Docs for use from an ESM CDN (B21)
   - Publishing to JSR (B22)
   - Docs for the variants JS cannot reach, and a README "Limitations" section (B23)
   - A documented import path the export map does not allow (B24)

## Not planned

Ask the maintainer before starting any of these.

- Calculation on the JS side. This package is a wrapper: a new indicator lands in the core
  first.
- Binding the simple statistics in `basic_indicators` (mean, median, mode, variance,
  standard deviation, min, max). Plain JS is likely faster than a call across the WASM
  boundary.
- A different test runner. `node:test` is enough.
- Prettier or ESLint configuration.
- Custom error subclasses. A thrown `Error` is enough.
- Generating `index.d.ts`. The hand-written file is the right shape for users.
- Hand-rolled FFI.
- Refactors nobody asked for.

Streaming and parameterised variants are also non-goals today. B18 and B13 are where each is
asked again.
