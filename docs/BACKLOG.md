---
type: backlog
summary: The one list of open work on the JS bindings. Each entry has a priority, a status, what is known and what is still missing. docs/ROADMAP.md puts the entries in release order.
---

# Backlog

[`ROADMAP.md`](ROADMAP.md) orders these entries into releases.

- **Priority.** Now: in the next release. Next: in the two releases after it. Later:
  everything else.
- **Numbers.** An entry keeps its number and never moves. A finished entry is removed; git
  history keeps it.
- **Sources.** Two drafts from 2026 are named under Source: an improvement roadmap (April,
  reviewed in May) and a release roadmap (July). Neither was committed.
  `docs/dev/NEXT_RELEASE.md` is the June shortlist made from the first. Their open items
  were carried into this file on 2026-12-08, after each was checked against `main`.
- **Decisions.** A line under "What is still missing" that names the maintainer is a
  decision nobody has made yet. Do not assume its answer.
- **The core.** "The core" is the `centaur_technical_indicators` crate. Its repository has
  its own `docs/BACKLOG.md` and a `docs/2_0_PLAN.md`.

## B1 · Core 1.4.0, with tests for the fixes it brings

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: the July draft; the core's `docs/2_0_PLAN.md` → "NaN/inf audit", sites 1, 2 and 9

### What is known
- `Cargo.toml` pins the core to `=1.3.0`.
- Core 1.4.0 is planned to change three results: the stochastic oscillator and Williams %R
  on flat input, and the bulk `log` on a non-positive price.
- 1.3.0 set the pattern for a fix that arrives through the core: a regression test for each
  one, and a changelog entry that states the change a caller sees.
- Whether a call returns `NaN` or throws is part of this package's contract, and regression
  tests lock it (`AGENTS.md` → "Error model").

### What is still missing
- Core 1.4.0.
- Which of the three a JS caller can see. The bulk `log` is in `basic_indicators`, which
  this package does not bind.

## B2 · An enum drift test against the core

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 1; the April draft, task 6.1; the July draft

### What is known
- `src/lib.rs` holds four hand-written mirrors of core enums: `ConstantModelType`,
  `DeviationModel`, `MovingAverageType` and `Position`.
- `test/bindingRegistry.node.test.js` pins the namespaces and function names. Nothing pins
  the enum variants.
- The proposal is `test/enumParity.node.test.js`: read each exported enum's keys, drop the
  numeric keys of the reverse mapping, and compare what is left with a hand-written list.
- When the test fails, fix the mirror first and the list second. Never skip the test.

### What is still missing
- How the test notices a change in the core. A hand-written list pins the JS side only. The
  April draft asked for a failure on a contrived core change, and suggested taking the list
  from the core once it has `FromStr`.

## B3 · `wasm-opt` back on for the published build

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 1; the April draft, task 2.5; the July draft

### What is known
- `Cargo.toml` sets `wasm-opt = false`, to avoid a failed download in CI. The published
  package has never been through `wasm-opt`.
- The release build is still optimised by the compiler; `wasm-opt` is a further pass. Its
  expected gain is size, estimated at 20 to 40 percent, with a smaller gain in compute.
- The recommended route leaves `Cargo.toml` as it is and runs `wasm-opt` from a pinned
  binaryen release as a step in `publish.yml`, with no third-party Action. A smoke test then
  runs against the optimised files.

### What is still missing
- The maintainer's approval of the change to `publish.yml`.
- The measured change in size.

## B4 · A TypeScript typecheck in CI

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 2; the April draft, task 1.3; the July draft

### What is known
- `index.d.ts` is written by hand, and nothing compiles it. The registry test checks names,
  not types.
- The proposal is a `typecheck` script that runs `tsc --noEmit`, and a CI step that calls
  it.
- The package has no dependencies and no development dependencies today. TypeScript would be
  the first.

### What is still missing
- The maintainer's approval of the development dependency and of the CI change.

## B5 · A pinned `wasm-pack` in CI

- Priority: Now
- Status: open
- Date: 2026-12-08
- Release: 1.4.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 2; the April draft, task 1.7; the July draft

### What is known
- `ci.yml`, `docs.yml` and `publish.yml` each run `cargo install wasm-pack`, which compiles
  it from source on every job.
- The proposal downloads a pinned release binary instead, with no third-party Action.

### What is still missing
- The version to pin.
- The maintainer's approval of the CI change.

## B6 · Core 1.5.0

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: the July draft

### What is known
- The pin moves to `=1.5.0`.
- Core 1.5.0 is planned to add `FromStr` on the public enums. That changes nothing here:
  this package takes typed enum values, never strings.

### What is still missing
- Core 1.5.0.

## B7 · A runtime smoke test for the web and bundler builds

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 3; the April draft, tasks 4.2 and 4.4; the July draft

### What is known
- The web and bundler builds are built and never run. The registry test reads `index.js` as
  text because plain Node cannot load it.
- The proposal is a headless-browser test with Playwright: load the package, call `init()`,
  compute one RSI. It also covers loading from an ESM CDN.

### What is still missing
- The maintainer's approval of Playwright as a development dependency.
- Whether the CDN case is part of the same suite or a separate plain HTML page.

## B8 · `Float64Array` in the TypeScript input types

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 4; the May review, item C-3.4; the July draft

### What is known
- The README and the JSDoc say a `Float64Array` is accepted. The TypeScript signatures allow
  only `number[]`, so a TypeScript caller needs a cast.
- The proposal is `type NumericArray = number[] | Float64Array`, used for the numeric
  inputs. Callers that pass `number[]` are unaffected.
- The typecheck in B4 should cover it.

### What is still missing
- A check of which parameters really accept a typed array at run time.

## B9 · `breakDownTrendsWithConfig`: a config object in place of nine arguments

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 4; the April draft, task 2.4; the July draft

### What is known
- `chartTrends.breakDownTrends` takes nine positional arguments. Nothing stops a caller
  swapping two of them, such as `softDurbinWatsonMin` and `hardDurbinWatsonMin`.
- The proposal adds `breakDownTrendsWithConfig(prices, config)` beside it. Adding a function
  breaks nothing.

### What is still missing
- The maintainer's choice of whether the nine-argument form is removed in 2.0 (B12).

## B10 · An `examples/` directory

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 4; the April draft, task 5.2; the July draft

### What is known
- Runnable `quickstart.js`, `rsi.js` and `bollinger.js`, each started by an npm script.
- The repository has no examples directory today.

### What is still missing
- Whether CI runs the examples.

## B11 · A CI job that builds against the core's 2.0 release candidate

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 1.5.0
- Source: the July draft; the core's `docs/2_0_PLAN.md` → "Cross-repo coordination checklist"

### What is known
- The job builds and tests the package against core `2.0.0-rc.1`. It may fail without
  blocking; it shows early what 2.0 breaks.
- The core tags 2.0 only after this package passes against the candidate.

### What is still missing
- The release candidate.
- How the job points an exact pin at a pre-release.
- The maintainer's approval of the CI change.

## B12 · Core 2.0, and the deprecated wrappers removed

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: the July draft; the core's `docs/2_0_PLAN.md`

### What is known
- Core 2.0 removes the functions behind four wrapped indicators: `slowStochastic`,
  `slowestStochastic` and `signalLine` (each in `single` and `bulk`), and the bulk
  `volatilitySystem`. Their wrappers go too.
- The core dependency moves to 2.0, and `docs/binding_registry.json` loses the four names.
- Any other breaking change to the API's shape lands in this release, with a migration
  section in the changelog.

### What is still missing
- Core 2.0.

## B13 · The decision on parameterised variants

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/dev/RELEASE_1.3.0.md` → "Deferred"; the July draft

### What is known
- The core has enum variants that carry parameters, and the JS mirrors leave them out:
  `PersonalisedMovingAverage` on `ConstantModelType`, and `CustomAbsoluteDeviation`,
  `StudentT` and `EmpiricalQuantileRange` on `DeviationModel`.
- The question, recorded at 1.3.0: should this package expose configurable variants at all?
  It mirrors the core's public surface, and a second configuration path would have to be
  maintained by hand.
- The Python binding plans structured constructor objects for the same variants in its 2.0.
- B16 and B23 wait on the answer.

### What is still missing
- The maintainer's decision.

## B14 · The duplicate `[1.0.0]` changelog heading

- Priority: Next
- Status: open
- Date: 2026-12-08
- Release: 2.0.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 5; the April draft, task 5.3; the July draft

### What is known
- `CHANGELOG.md` has two `## [1.0.0]` headings: one for the rebranded package and one for
  the earlier `ti-engine` release.
- The proposal renames the older one to `[1.0.0-tiengine]`.

### What is still missing
- Nothing. It is ready to do.

## B15 · A JS benchmark

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.1.0
- Source: the April draft, task 5.5; the July draft

### What is known
- The README's Performance section links the core's benchmarks. Those leave out the copy
  each call makes across the WASM boundary, which is the cost a JS caller cares about.
- The proposal is a harness under `bench/`, run on Node and in a headless browser, against a
  pure-JS library for the indicators both have. The numbers go in the README.

### What is still missing
- The maintainer's choice: numbers in the README, or a companion repository like the core's.
- The pure-JS library to compare with.

## B16 · The specialised part of `basic_indicators`, if B13 allows it

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.1.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 1b; the July draft

### What is known
- `basic_indicators` is the only core module this package does not bind: 15 functions in
  `single` and 14 in `bulk`. The June audit found every other public core function bound.
- The simple statistics stay unbound (see "Not planned" in the roadmap).
- The specialised functions have no JS equivalent: `log`, `log_difference`,
  `log_standard_deviation`, `absolute_deviation`, `student_t_adjusted_std`,
  `laplace_std_equivalent`, `cauchy_iqr_scale`,
  `empirical_quantile_range_from_distribution` and `price_distribution`.
- `absolute_deviation` needs two new enum mirrors, `CentralPoint` and `DeviationAggregate`.
  Two other functions overlap the question in B13.

### What is still missing
- B13.

## B17 · Tests for more than one model variant per indicator

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.1.0
- Source: `docs/dev/NEXT_RELEASE.md`, tier 3; the April draft, task 4.3; the July draft

### What is known
- Most indicators are tested with one `ConstantModelType` or one `DeviationModel`. A wrong
  conversion for any other variant would pass.
- The proposal tests at least two variants for each indicator, with expected values taken
  from the core's tests. The work can be spread over several pull requests.

### What is still missing
- The list of indicators, and the second variant for each.

## B18 · Streaming bindings, if the non-goal is reopened

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: 2.2.0
- Source: the July draft; `docs/dev/NEXT_RELEASE.md` → "Explicitly NOT planned"

### What is known
- Streaming is a non-goal today. That was decided when the core handled arrays only.
- Core 2.2 is planned to add stateful indicators that update in O(1) per bar.
- The July draft asked for the question to be put again when the core ships them, since a
  browser chart that updates on every tick is a use only this package can serve.
- If it is reopened, it needs its own plan first. The draft suggested
  `docs/dev/STREAMING_PLAN.md`.

### What is still missing
- The core's API.
- The maintainer's decision to reopen the non-goal.

## B19 · Array-conversion helpers extracted

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: `docs/dev/NEXT_RELEASE.md`, tier 5; the April draft, task 2.2; the July draft

### What is known
- An internal refactor of the wrapper modules. The built output must stay byte-identical.

### What is still missing
- The maintainer's request. `AGENTS.md` allows a refactor only when asked.

## B20 · A hosted playground page

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- A page on the project site that runs the indicators in the browser through this package.
- The core's backlog holds the same idea. Build it once and link it from both.

### What is still missing
- Which repository owns the page, and where it is hosted.

## B21 · Docs for use from an ESM CDN

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- A short guide to importing the package from an ESM CDN such as esm.sh or jsDelivr, with no
  bundler.

### What is still missing
- Import lines that have been run. The smoke test in B7 would prove them.

## B22 · Publishing to JSR

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the July draft

### What is known
- JSR is a second registry, used from Deno and by TypeScript-first projects.
- The cost is small once the typecheck in B4 exists.

### What is still missing
- The maintainer's decision: a second registry, or npm only.

## B23 · Docs for the variants JS cannot reach, and a README "Limitations" section

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: `docs/dev/NEXT_RELEASE.md`, tier 4; the April draft, tasks 3.2 and 5.4

### What is known
- Only scattered notes say that a variant is not exposed.
- The proposal adds a `@remarks` block to each affected enum in `index.d.ts`, and a
  "Limitations" section to the README. The README has none today.

### What is still missing
- B13. The wording depends on whether the variants stay out for good.

## B24 · A documented import path the export map does not allow

- Priority: Later
- Status: open
- Date: 2026-12-08
- Release: unscheduled
- Source: the May review, item C-0.5

### What is known
- The README tells Node users they can import
  `centaur-technical-indicators/index.node.js`.
- `package.json` exports only `"."`, with `browser`, `require` and `import` conditions. Node
  refuses a subpath that the export map does not list.
- `npm run test:pack` runs `npm pack --dry-run`. It lists the packed files and imports
  nothing.

### What is still missing
- The maintainer's choice: export the subpath, or take it out of the README.
- A test that imports the packed package the way a consumer does.
