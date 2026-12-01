# Interactive Starfield — Roadmap

## Project goal

Release a lightweight, reusable, configurable,
dependency-free JavaScript starfield library on npm
with comprehensive documentation and a live interactive demo.

The library should be suitable for production websites,
landing pages, portfolios and web applications.

## Core objectives

- Zero runtime dependencies.
- Framework-agnostic architecture.
- Simple and intuitive public API.
- Customizable visual effects.
- Multiple independent instances.
- Desktop and mobile support.
- High-DPI display support.
- Long-running animation stability.
- Efficient memory and resource management.
- Accessibility and reduced motion support.
- TypeScript support.
- Comprehensive documentation.
- Interactive demo and performance benchmarks.

---

## Milestone 0 — Repository setup

- [x] Create GitHub repository
- [x] Add repository description
- [x] Add GitHub topics
- [x] Add MIT license
- [x] Add .gitignore
- [x] Add initial README
- [x] Set repository visibility to private
- [x] Clone repository locally
- [ ] Import original JSFiddle prototype
- [ ] Add AGENTS.md
- [ ] Add ROADMAP.md
- [ ] Commit original prototype and project documentation

Original prototype:
https://jsfiddle.net/Jaason/yztaebxm/

---

## Milestone 1 — Project foundation

- [x] Initialize package.json
- [x] Configure Vite
- [x] Create src/ directory
- [x] Create demo/ directory
- [x] Extract Star class
- [x] Extract ShootingStar class
- [x] Extract Starfield class
- [x] Extract default configuration
- [x] Review shared utility extraction (none needed for this extraction)
- [x] Create public entry point
- [x] Verify development environment
- [x] Verify visual parity with the original prototype

### Acceptance criteria

- [x] Project runs locally using Vite
- [x] Original prototype remains unchanged
- [x] Existing visual effects are preserved
- [x] Existing configuration values are preserved
- [x] Code is organized into ES modules
- [x] No unnecessary abstractions introduced
- [x] No runtime errors

### Foundation verification and approved scope exception

Implemented, verified, and approved by the user on 2026-11-25.
Milestone 1 is complete with the approved scope exception below.
Subsequent milestone progress is recorded below.

- Vite development server, production build, and production preview verified.
- Public entry point imported in Node without browser globals.
- All three prototype SHA-256 hashes match their pre-extraction values.
- Eighteen seeded Chrome comparisons matched canvas pixels and particle state:
  nine scenarios at each of DPR 1 and DPR 3. See README verification notes.
- Development and production preview rendered without JavaScript exceptions.
- Runtime dependency tree is empty. No shared utility abstraction was necessary.
- Short rendering-cost samples were recorded; these do not establish FPS targets,
  post-GC memory stability, cross-browser compatibility, or long-running stability.

The user approved the foundation-only plan, including deferring inherited lifecycle
limitations to Milestone 3. For this milestone only, the definition-of-done resource
cleanup requirement is deferred: listeners and animation callbacks still retain
instances, and stop/destroy, visibility handling, and duplicate-loop protection
are not implemented. This is an explicit scope exception, not a claim that those
issues are resolved. Configuration isolation remains Milestone 2 work.

---

## Milestone 2 — Public library API

- [x] Design Starfield constructor API
- [x] Support canvas elements and CSS selectors
- [x] Support partial user configuration
- [x] Implement nested configuration merging
- [x] Remove global mutable state
- [x] Support multiple independent instances
- [x] Support container-based sizing
- [x] Validate configuration
- [x] Handle invalid configuration gracefully
- [x] Prevent mutation of default configuration
- [x] Prevent shared mutable configuration between instances

### Acceptance criteria

- [x] Library can be initialized through its public API
- [x] Partial configuration preserves default values
- [x] Multiple instances operate independently
- [x] Each instance owns its configuration and state
- [x] Invalid initialization produces meaningful errors
- [x] No framework-specific dependencies

### API verification and approved scope exception

Implemented, verified, and approved by the user on 2026-11-25.
Milestone 2 is complete with the approved scope exception below.
Milestone 3 implementation and verification are recorded below.

- Constructor accepts a canvas or selector and optional partial configuration.
- Each instance owns a copied, validated, frozen configuration and local state.
- CSS determines canvas size; DPR scales only the drawing buffer. A size guard
  prevents intrinsic canvas layout from repeatedly multiplying buffer dimensions.
- Mouse/touch positions are mapped to each canvas, including after scrolling.
- Thirteen focused Node check groups passed with `npm run verify:api`.
- Forty-two deterministic Chrome comparisons matched the original canvas output
  and particle state at DPR 1 and DPR 3. Multiple-instance checks passed at DPR 2.
- Invalid initialization registered no event listeners or animation frames.
- Development preview, production build/preview, and zero runtime dependencies
  were verified. The original prototype remains unchanged.
- Bounded rendering samples and their limitations are documented in README.

The user approved extending the lifecycle scope exception through Milestone 2.
Window listeners and animation callbacks still retain successfully initialized
instances; cleanup, stop/start/destroy, duplicate-loop protection, visibility,
and large-delta handling remain Milestone 3 work. No observers or global instance
registry were added. Container dimensions refresh at initialization and window
resize; independent container resize observation also remains Milestone 3 work.
The overall cleanup requirement is explicitly deferred for this milestone, not
claimed as satisfied. Full Vitest setup remains Milestone 5 work.

---

## Milestone 3 — Lifecycle management

- [x] Implement start()
- [x] Implement stop()
- [x] Implement destroy()
- [x] Implement updateConfig()
- [x] Prevent duplicate animation loops
- [x] Clean up event listeners
- [x] Cancel animation frames
- [x] Handle container resizing
- [x] Disconnect observers when destroyed
- [x] Handle document visibility changes
- [x] Handle large deltaTime values after inactivity
- [x] Evaluate off-screen rendering suspension
- [x] Define behavior after an instance is destroyed

### Acceptance criteria

- [x] start() does not create duplicate animation loops
- [x] stop() suspends animation
- [x] Animation can be restarted safely
- [x] destroy() releases instance-owned resources
- [x] Repeated lifecycle operations do not accumulate resources
- [x] No active animation frames after stop() or destroy()
- [x] No retained event listeners after destroy()
- [x] Returning from a background tab does not cause
      unexpected animation jumps

### Lifecycle verification

Implemented, verified, and approved by the user on 2026-11-25.
Milestone 3 is complete. Milestone 4 progress is recorded below. The lifecycle scope exceptions from
Milestones 1 and 2 are resolved by this implementation and its cleanup checks.

- Added idempotent start/stop, destroy with listener/observer/frame cleanup,
  and atomic partial configuration updates against the current configuration.
- Guarded stale callbacks and partial initialization failures.
- Implemented native document-visibility suspension, a shared active-time clock,
  zero delta on resume, and a 50 ms cap for other delayed frames.
- Added ResizeObserver with a window-resize fallback, unchanged-size detection,
  deferred resizing while stopped/hidden, and zero-size suspension/recovery.
- Evaluated off-screen suspension: viewport-only IntersectionObserver suspension
  is deferred; document visibility and invalid/zero-size suspension are supported.
  Off-screen nonzero canvases can be stopped explicitly by the host.
- All 13 API and 20 lifecycle check groups passed, including repeated operations,
  rollback, failed updates, post-destroy behavior, and multiple instances.
- Chrome verified native tab switching, native container resize observation,
  100 start/stop operations, configuration updates, and resource cleanup.
- A bounded browser memory test completed three batches of 100 destroy cycles
  after warm-up. Post-GC weak references found no retained tested instances or
  removed canvases; no tracked listeners, observers, or frames remained.
- Forty-two rendering comparisons passed with the reference timeline normalized
  for the approved clock change. All prototype files remain unchanged.
- Build, development/production preview, and zero runtime dependencies verified.
- README records method contracts, timing changes, measurements, and limits.
  Long-running animation and cross-browser stability are not claimed by these tests.

---

## Milestone 4 — Presets

- [x] Create preset configuration architecture
- [x] Implement Default preset
- [x] Implement Deep Space preset
- [x] Implement Milky Way preset
- [x] Implement Constellation preset
- [x] Allow user configuration to override presets
- [x] Support changing presets at runtime
- [x] Document preset configuration

### Acceptance criteria

- [x] Each preset provides a distinct visual appearance
- [x] Presets do not mutate default configuration
- [x] User configuration takes precedence over preset values
- [x] Presets can be switched safely at runtime
- [x] Preset changes do not cause resource accumulation

### Preset verification

Implemented, verified, and approved by the user on 2026-11-26.
Milestone 4 is complete.
Milestone 5 has not been started.

- Four immutable internal presets resolve through the existing configuration
  validation and atomic update path; no rendering or lifecycle changes were needed.
- Explicit preset selection resets previous overrides; overrides in the same call
  win. Ordinary partial updates retain their existing behavior.
- All 13 API, 20 lifecycle, and 13 preset check groups passed; build and zero
  runtime dependencies verified. Original prototype hashes remain unchanged.
- Ten deterministic Chrome comparisons matched Default against omitted preset at
  DPR 1 and 3. Browser captures show distinct appearances for the four presets.
- Four batches of 100 browser switches preserved two independent instances and
  fixed resource counts. Post-GC checks found zero retained replaced configurations
  or star collections; final destruction removed all tracked resources.
- README records settings, switching semantics, bounded rendering/memory results,
  and limitations. These checks do not establish long-running or mobile performance.

---

## Milestone 5 — Quality and performance

### Current status — 2026-11-26

Implementation and bounded verification are in progress. Milestone 5 is **not
complete**. The user approved committing and pushing the current work on
2026-11-26. The user subsequently authorized Milestone 6 while the outstanding
Milestone 5 checks remain recorded below. Deployment has not been authorized.

- 61 Vitest tests, TypeScript checks, demo and benchmark builds pass.
- Browser checks cover corrected rendering, reduced motion, native visibility,
  emulated touch/viewport sizes, DPR, multiple instances, and post-GC cleanup.
- Checked benchmark/reporting tasks below describe bounded samples, not long-run
  certification. Chromium checks used headless Chrome; mobile and refresh-rate
  emulation are not substitutes for physical devices/displays.
- A fresh continuous 30-minute Chrome run completed on 2026-11-26: about 60 FPS,
  no recorded errors/interruptions/dropped frames, and post-GC used JS heap
  3.14 MiB at the start / 1.06 MiB at the end. Results and limitations are in
  `docs/PERFORMANCE.md`; an earlier interrupted attempt is preserved separately.
- The user explicitly deferred the eight-hour test on 2026-11-26. It remains
  unexecuted, with its runner and procedure saved for later.
- The user explicitly deferred Safari and Firefox compatibility tests on
  2026-11-26. Safari requires remote automation to be enabled; Firefox requires
  installation. Physical mobile checks also remain outstanding.
- Physical-display performance targets, eight-hour trends, CPU/GPU usage, and
  benchmark overhead verification remain open. See `docs/PERFORMANCE.md`.

### Rendering and architecture review

- [x] Review deltaTime handling
- [x] Review frame-rate-dependent mouse repulsion
- [x] Align connections with rendered star positions
- [x] Review galaxy generation algorithm
- [x] Review rendering performance
- [x] Review per-frame object and array allocations
- [x] Review quadratic connection calculations
- [x] Review Canvas 2D shadowBlur performance
- [x] Review canvas resizing behavior
- [x] Review high-DPI canvas memory consumption
- [x] Evaluate configurable device pixel ratio limits
- [x] Evaluate configurable rendering limits
- [x] Review resource cleanup
- [x] Review garbage collection behavior
- [x] Avoid premature optimization
- [x] Measure performance before and after optimizations

### Accessibility and compatibility

- [x] Support prefers-reduced-motion
- [x] Ensure decorative canvas does not interfere
      with accessibility
- [x] Ensure canvas does not block page interaction
- [ ] Test mobile behavior
- [x] Test touch interaction
- [x] Test high-DPI displays
- [x] Test different viewport sizes
- [ ] Test different refresh rates
- [x] Test Chromium-based browsers
- [ ] Test Firefox (deferred by user on 2026-11-26)
- [ ] Test Safari (deferred by user on 2026-11-26)

### Automated testing

- [x] Configure Vitest
- [x] Add configuration merging tests
- [x] Add configuration validation tests
- [x] Add preset tests
- [x] Add star generation tests
- [x] Add lifecycle management tests
- [x] Add resource cleanup tests
- [x] Add multiple instance tests
- [x] Add deltaTime handling tests
- [x] Add regression tests for identified bugs
- [x] Add TypeScript declarations
- [x] Verify TypeScript declarations

### Benchmark infrastructure

- [x] Create benchmark/ directory
- [x] Create dedicated benchmark page
- [x] Implement FPS measurement
- [x] Implement frame duration measurement
- [x] Implement update and rendering time measurement
- [x] Implement dropped frame tracking
- [x] Implement configurable star count
- [x] Implement individual effect toggles
- [x] Implement multiple instance testing
- [x] Implement repeated lifecycle testing
- [x] Implement long-running test scenarios
- [x] Ensure benchmark data does not grow indefinitely
- [ ] Ensure benchmark instrumentation does not introduce
      significant performance overhead
- [x] Create docs/PERFORMANCE.md

### Long-running stability and performance tests

#### Performance targets

- Target 60 FPS with the default configuration on a
  documented reference device with a 60 Hz display.
- Target total frame duration within the 16.67 ms
  frame budget.
- Target library update and rendering time below 8 ms
  per frame on the reference device.
- Maintain zero runtime dependencies.
- Support at least 8 hours of continuous rendering
  without progressive performance degradation.
- Maintain stable memory usage after garbage collection.
- Avoid excessive CPU, GPU and memory consumption.
- Avoid blocking the main thread.
- Leave sufficient resources for the host application.

#### Stability tests

- [x] Profile memory usage during a 30-minute animation (headless Chrome; see `docs/PERFORMANCE.md`)
- [ ] Run an extended 8-hour stability test (deferred by user on 2026-11-26; see `docs/PERFORMANCE.md`)
- [ ] Verify heap usage stabilizes over time
- [x] Test 100 initialization and destruction cycles
- [x] Test 100 start and stop cycles
- [x] Test 100 configuration updates
- [x] Test repeated canvas resizing
- [x] Test background tab and visibility changes
- [x] Test high-DPI displays
- [ ] Test desktop and mobile devices
- [x] Benchmark 100, 250, 500 and 1000 stars
- [x] Benchmark with all visual effects enabled
- [x] Benchmark individual visual effects
- [x] Benchmark multiple simultaneous instances
- [x] Verify resource cleanup after destroy()

#### Acceptance criteria

- [ ] No detected memory leaks
- [ ] No unbounded heap growth
- [ ] No unbounded internal collection growth
- [ ] No progressive FPS degradation
- [ ] No progressive increase in frame duration
- [ ] No browser freezes or crashes
- [ ] No unhandled runtime errors
- [ ] No accumulating event listeners or observers
- [ ] No duplicate animation loops
- [ ] No retained destroyed Starfield instances
- [ ] No active animation frames after stop() or destroy()
- [ ] Stable behavior after returning from a background tab
- [ ] Stable behavior after repeated configuration changes
- [ ] Stable behavior after repeated resizing
- [ ] Performance targets met with the default configuration
- [x] Zero runtime dependencies verified

#### Benchmark reporting

- [x] Document reference hardware and operating system
- [x] Document browser and browser version
- [x] Document viewport size and device pixel ratio
- [ ] Document display refresh rate
- [x] Record tested configuration and enabled effects
- [x] Record test duration
- [x] Record average FPS and frame duration
- [x] Record p95 and p99 frame duration
- [x] Record dropped frames and long tasks
- [x] Record initial, peak and final heap usage
- [x] Record post-GC heap usage where measurable
- [ ] Record CPU and GPU usage where measurable
- [x] Compare results before and after optimizations
- [x] Document known limitations and trade-offs
- [x] Save benchmark results in docs/PERFORMANCE.md

Performance targets are reference goals, not universal
guarantees across all devices and configurations.

JavaScript heap usage alone is not sufficient to evaluate
total memory consumption. Canvas backing stores, browser
resources and GPU memory should also be considered
where measurable.

Temporary memory fluctuations caused by garbage collection
are expected. The primary concern is sustained,
unbounded memory growth over time.

Tests must be executed and results documented before
marking them as completed.

Do not mark unexecuted tests as passed or fabricate
benchmark results.

---

## Milestone 6 — Interactive demo page

- [x] Create responsive demo layout
- [x] Create full-screen starfield preview
- [x] Add interactive configuration panel
- [x] Add preset selector
- [x] Add live configuration updates
- [x] Add star count controls
- [x] Add star size controls
- [x] Add star speed controls
- [x] Add star color controls
- [x] Add twinkle controls
- [x] Add parallax controls
- [x] Add mouse repulsion controls
- [x] Add shooting star controls
- [x] Add galaxy generation controls
- [x] Add connection controls
- [x] Add glow controls
- [x] Add reset to defaults
- [x] Add FPS counter
- [x] Add start and stop controls
- [x] Add copy configuration button
- [x] Add installation and usage examples
- [x] Add GitHub repository link
- [ ] Add npm package link after publication (not applicable before publication)
- [x] Add benchmark page link
- [x] Verify mobile layout
- [x] Verify keyboard accessibility

### Acceptance criteria

- [x] Configuration changes are reflected in real time
- [x] Configuration updates do not accumulate resources
- [x] Presets can be switched without page reload
- [x] Users can copy a valid configuration
- [ ] Demo works on desktop and mobile devices (desktop and mobile emulation verified; physical mobile check pending)
- [x] Demo uses the public library API
- [x] Demo does not depend on internal library implementation
- [x] Demo controls do not interfere with canvas interaction

### Playground implementation and verification

Implemented, verified locally, and approved by the user on 2026-11-26.
Outstanding device checks and the post-publication npm link remain recorded below.
Milestone 5's deferred and outstanding verification remains open; no unexecuted
browser/device checks are claimed here.

- Responsive full-screen canvas, collapsible desktop panel/mobile sheet, all
  configuration controls, preset/reset, pause/resume, bounded FPS meter, and
  configuration/source export implemented using only the public library API.
- Changes are coalesced in one pending timer/patch, with validation and cleanup;
  UI pointer movement does not bubble into canvas interaction handlers.
- Page teardown cancels the meter and queued changes, aborts demo listeners and
  destroys its instance; page restoration creates one replacement instance.
- Demo and benchmark share one production build with relative asset/link paths.
  A local `/interactive-starfield/` production preview passed browser checks;
  no hosting, GitHub Actions workflow, or publication was performed.
- 66 Vitest tests, type checks, both builds, and zero runtime dependencies verified.
- Chrome checked dev and built pages, 100 preset switches, fixed resource counts,
  reduced motion, clipboard branches, keyboard/focus, native tab suspension,
  simulated page lifecycle restoration, 390px layout and emulated touch.
- Desktop and mobile screenshots reviewed; physical-mobile checks remain pending.
  npm instructions accurately describe source usage until the package is published.
- Library source and original prototype remain unchanged. README records the
  demo contracts, validation method, and limitations.

---

## Milestone 7 — Documentation

### README

- [x] Project introduction
- [x] Feature overview
- [ ] Live demo link (pending deployment; local demo instructions provided)
- [x] Installation instructions
- [x] Quick start
- [x] Configuration reference
- [x] Presets reference
- [x] Public API documentation
- [x] Lifecycle management documentation
- [x] Usage examples
- [x] TypeScript usage examples
- [x] Browser compatibility
- [x] Accessibility recommendations
- [x] Performance recommendations
- [x] Known limitations
- [x] Demo screenshots or GIFs
- [x] Benchmark results summary
- [x] License information
- [x] Contribution guidelines

### Additional documentation

- [x] Complete docs/PERFORMANCE.md
- [x] Document benchmark methodology
- [x] Document reference hardware
- [x] Document performance results
- [x] Document memory management approach
- [x] Document rendering trade-offs
- [x] Create CONTRIBUTING.md
- [x] Create CHANGELOG.md

### Acceptance criteria

- [x] Installation instructions are verified
- [x] All documented examples work
- [x] All public API methods are documented
- [x] Configuration options and defaults are documented
- [x] Performance claims are supported by measurements
- [x] Known limitations are clearly documented

### Documentation verification

Implemented and verified on 2026-11-26; approved by the user on 2026-11-27.
The live-demo link remains pending deployment, as recorded above.
The npm package and public demo remain unpublished. Missing public URLs are not
replaced with speculative links; source usage and local commands are documented.

- README now provides the feature overview, screenshot, source quick start, all
  32 resolved option defaults, presets, API/lifecycle, TypeScript, accessibility,
  compatibility status, performance summary, license, and contributor links.
- Detailed API and playground contracts are in `docs/API.md` and
  `docs/PLAYGROUND.md`. Earlier verification reports moved to
  `docs/VERIFICATION.md`, preserving their historical context and measurements.
- Added `CONTRIBUTING.md` and `CHANGELOG.md` with an Unreleased section; no release
  or compatibility results were fabricated. Performance documentation now also
  explains ownership, cleanup, and the limits of JS-heap measurements.
- `npm ci` succeeded against the current package and lockfile in an isolated
  temporary directory. The documented repository-root Vite command served the
  examples and demo successfully. Full tooling requirements distinguish Vitest 5
  from Vite's broader Node engine range; no package metadata was changed.
- All 66 existing Vitest tests, type checks (including the documented TypeScript
  example), both site builds, and the documentation verifier passed.
- The verifier checks local links/anchors, all 32 defaults, seven JavaScript
  snippets, synchronized TypeScript text, and two-instance cleanup. Chrome also
  rendered both HTML examples, exercised cleanup/restoration, and captured the
  actual playground image used in README.
- The GitHub repository URL and private visibility were confirmed through the
  connected GitHub metadata API. No npm or public deployment URL is claimed.
- Library, demo behavior, original prototype, runtime dependencies, and API remain
  unchanged. Deferred browser/device/eight-hour checks remain explicitly recorded.

---

## Milestone 8 — npm package preparation

- [x] Configure Vite library mode
- [x] Generate ESM build
- [x] Generate UMD build
- [x] Configure package exports
- [x] Include TypeScript declarations
- [x] Configure package metadata
- [x] Configure package keywords
- [x] Configure repository URL
- [x] Configure homepage URL
- [x] Configure bugs URL
- [x] Configure published files
- [x] Exclude prototype from npm package
- [x] Exclude demo from npm package
- [x] Exclude benchmark from npm package
- [x] Exclude development-only files
- [x] Verify zero runtime dependencies
- [x] Verify package bundle size
- [x] Inspect npm pack output
- [x] Test package in an external vanilla JavaScript project
- [x] Test package in an external TypeScript project
- [x] Test package in a React application
- [x] Verify npm package name availability

### Acceptance criteria

- [x] Package builds successfully
- [x] ESM imports work correctly
- [x] UMD build works correctly
- [x] TypeScript declarations are resolved correctly
- [x] Package contains only intended distribution files
- [x] Package can be installed from a local npm tarball
- [x] Library works outside the development repository
- [x] Importing the package does not start rendering
      or access browser globals prematurely
- [x] Zero runtime dependencies verified

### Package verification

Implemented, verified, and approved by the user on 2026-11-27.
The user authorized committing and pushing this milestone on 2026-11-27.
Publication, deployment, and Milestone 9 remain separate approval steps.

- Added an independent Vite library build in `dist-lib/`, ESM and UMD formats,
  conditional import/require exports, matching ESM/CommonJS declarations,
  repository/homepage/issues metadata, keywords, and an explicit files allowlist.
- `npm pack` rebuilds through `prepack`. The real tarball contains exactly eight
  intended files and installs in an isolated external project with no runtime,
  optional, or peer dependencies. Prototype, demo, benchmark, source, tests,
  development tooling, and screenshots are excluded.
- Verified ESM/CommonJS imports with browser-global reads made to throw; package
  import performs no initialization. Installed declarations passed NodeNext in
  ESM/CommonJS and Bundler modes, including invalid API cases.
- Seeded ESM/UMD rendering operations match the unchanged source. Per-format
  checks cover independent instances, configuration, visibility, and 100 lifecycle
  cycles with no tracked frames/listeners/observers left after destruction.
- External vanilla JavaScript, TypeScript, classic UMD, and React 19.3.1 pages
  passed headless Chrome checks in development and production: rendered pixels,
  ten remounts each, fixed resource counts, cleanup, and no runtime exceptions.
  React development StrictMode effect replay was explicitly verified.
- All 66 existing Vitest tests, source type checks, site/library builds, package
  and documentation verification passed. Production playground browser checks
  also passed, including the benchmark link; standalone benchmark initialization
  passed as well. A side-effects allowlist preserves
  repository startup scripts that a blanket `sideEffects: false` would remove.
- ESM is 19,705 bytes / 5,515 bytes gzip; UMD is 16,718 / 5,082. The tested archive
  is 19,286 bytes compressed and 61,994 bytes unpacked. These are bundle-size
  measurements, not claims of improved animation performance.
- Public npm registry lookup returned E404 for `interactive-starfield`; no public
  package was found. Availability is not reserved or guaranteed and must be
  rechecked before publication. `private: true` and version `0.0.0` are retained.
- See `docs/PACKAGING.md` for commands, results, format choices, and limits.
  Source, original prototype hashes, and repository dependencies are unchanged.
  Deferred browser/device/eight-hour verification remains open.

---

## Milestone 9 — CI/CD and deployment

### Current status — 2026-11-27

The user approved public repository visibility and Pages deployment on 2026-11-27.
The repository is public and the first Pages deployment passed for commit
`da8e4ad` in run `45977542241`. Live Chrome checks passed for the playground
and benchmark. Milestone 9 remains open for failure-path and repeated
deployment verification. The user approved committing and pushing these records.

- [x] Configure GitHub Actions
- [x] Automate dependency installation
- [x] Automate unit tests
- [x] Automate build validation
- [x] Automate TypeScript declaration validation
- [x] Automate npm package validation
- [x] Configure demo deployment workflow
- [x] Deploy demo to GitHub Pages
- [x] Deploy benchmark page
- [x] Verify production build (local, hosted CI, and live deployment)
- [x] Verify asset paths (local and live HTTPS assets verified)
- [x] Update GitHub website URL
- [x] Add CI status badge to README
- [ ] Add npm version badge after publication
- [x] Add license badge to README

### Acceptance criteria

- [x] CI runs on pull requests and main branch updates (PR #1 verified on 2026-12-01)
- [ ] Failed tests prevent successful CI validation
- [ ] Failed builds prevent deployment
- [ ] Demo deployment is reproducible
- [x] Production demo works correctly
- [ ] No credentials or secrets are exposed

GitHub Pages deployment may require making the repository
public or using a GitHub plan that supports Pages
for private repositories.

### Prepared workflow verification

- CI targets main pushes and PRs, using one Ubuntu job with Node 26.2.0,
  lockfile installation, unit/type/site/package/documentation checks, cache,
  timeout, and cancellation of superseded checks. Hosted Linux execution passed
  in run #1 for commit `04e9911`; PR-trigger behavior remains untested.
- Pages is manual-only and gated on main/public visibility. It reuses CI before
  building/uploading `dist/`; deployment depends on successful validation/build.
  Actions are pinned to official release SHAs; job permissions are scoped, checkout
  credentials are not persisted, and no personal/npm credentials are configured.
- actionlint 1.7.12 passed for both workflows. All 66 tests, types, builds, package
  and documentation checks passed locally; isolated lockfile installation passed.
- New site verification checks emitted HTML/CSS references at `/` and
  `/interactive-starfield/`. Both site builds passed; temporary broken builds
  with absolute asset paths, missing links, or missing module entries failed.
  This is not a browser renderer or a check of JavaScript-generated URLs.
- No hosting, repository visibility/metadata changes, or publication occurred.
  CI badge is added. Live demo links, PR checks, and deployment acceptance remain open.
  See `docs/DEPLOYMENT.md` for activation steps, permissions, and verification limits.
- Library/prototype behavior and runtime dependencies are unchanged. Deferred
  browser/device/eight-hour verification remains open.

### First CI result and pre-publication review — 2026-11-27

- GitHub CI run `45966417354` completed successfully for main-push commit
  `04e99116fd775e5fb794142167217c83fc6c302f`; all installation, test, type,
  build, path, package, and documentation steps passed. Pages was not triggered.
- A bounded review covered 29 reachable commits and 144 historical file blobs,
  filenames, commit messages, and author metadata. Gitleaks 8.30.1 found no leaks;
  supplementary checks found no common credential patterns or local user paths.
  Commit emails are GitHub noreply addresses. No AI conversation transcripts
  were found; project instructions and milestone records can remain in history.
- Scope and limitations are documented in `docs/DEPLOYMENT.md`. This does not
  certify every possible sensitive datum or replace review of subsequent changes.
  No history rewriting, visibility changes, deployment, or publication occurred.
- Separately reviewed the complete log of the only available hosted run/attempt
  (job `140396044889`). Token inputs and authorization are masked; no unmasked
  credentials, personal emails, developer-machine paths, or private conversations
  were found. Visible paths/IDs are hosted-runner metadata. No log deletion or
  workflow change was needed; subsequent runs require their own review.

---

## Pull-request CI verification — 2026-12-01

- PR #1 targets `main` from `docs/verify-pull-request-ci` with documentation-only
  changes. CI run `46634883231` used event `pull_request` and branch revision
  `94ef04e87c13316f782e5e482b850dbc1a466d82`; every job step passed.
- Hosted checks covered installation, tests, types, both builds, both site checks,
  package validation, and documentation. No Pages workflow was triggered.
- This verifies the positive PR path. Deliberate test/build failure propagation,
  repeated deployment, and required-check merge protection remain separate checks.
  The PR remains open; no merge or deployment was performed.

## Milestone 10 — First release

### Pre-release checklist

- [ ] Review all previous milestones
- [ ] Verify acceptance criteria
- [ ] Review outstanding bugs
- [ ] Review outstanding performance issues
- [ ] Review long-running stability test results
- [ ] Review memory profiling results
- [ ] Review public API
- [ ] Review documentation
- [ ] Review package contents
- [ ] Review license
- [ ] Review repository history for sensitive information
- [ ] Verify all tests pass
- [ ] Verify production build
- [ ] Finalize CHANGELOG.md
- [ ] Set version to 0.1.0

### Publication

- [ ] Change GitHub repository visibility to public
- [ ] Publish package to npm
- [ ] Create Git tag v0.1.0
- [ ] Create GitHub release
- [ ] Verify installation from npm
- [ ] Verify public demo
- [ ] Verify benchmark page
- [ ] Verify documentation links
- [ ] Update GitHub repository metadata
- [ ] Add project to portfolio

### Post-release

- [ ] Monitor reported issues
- [ ] Collect user feedback
- [ ] Review real-world performance
- [ ] Fix identified bugs
- [ ] Plan subsequent releases
- [ ] Review API stability before v1.0.0

---

## Definition of done

A milestone can be considered complete only when:

- All required tasks are completed.
- All applicable acceptance criteria are satisfied.
- Existing functionality is preserved unless changes
  have been explicitly approved.
- Relevant automated tests pass.
- The project builds successfully.
- No known critical bugs remain.
- No known memory leaks or resource accumulation
  issues remain.
- Performance regressions have been investigated.
- Relevant documentation has been updated.
- Known limitations and trade-offs are documented.
- Changes have been reviewed and approved.

Do not mark tasks as completed without verification.

Do not start the next milestone without approval.

Do not commit, push, deploy or publish without approval.

---

## Future considerations

The following features are outside the initial release scope.
Evaluate them only after the core library is stable.

- [ ] Additional visual presets
- [ ] Spiral galaxy generation
- [ ] Nebula effects
- [ ] Custom star shapes
- [ ] Custom color palettes
- [ ] Configurable background gradients
- [ ] Adaptive rendering quality
- [ ] Configurable FPS limits
- [ ] Spatial partitioning for particle connections
- [ ] OffscreenCanvas support
- [ ] Web Worker rendering
- [ ] React integration package
- [ ] Vue integration package
- [ ] Web Component integration
- [ ] Advanced plugin architecture
- [ ] WebGL renderer

Future features should be justified by actual use cases,
performance measurements or user feedback.

Avoid increasing complexity without a measurable benefit.

## Public demo deployment record — 2026-11-27

- Playground: https://jaason.github.io/interactive-starfield/
- Benchmark: https://jaason.github.io/interactive-starfield/benchmark/
- Pages run `45977542241` passed validation, build, and deployment. HTTPS is enforced.
- Live Chrome checks passed for controls, presets, lifecycle, accessibility,
  emulated mobile layout/touch, and the benchmark link without runtime exceptions.
- All seven public HTML/CSS/JS files returned HTTP 200 with correct MIME types
  and matched the local build byte for byte. GitHub website metadata was updated.
- npm remains unpublished. Deferred browser/device/eight-hour checks remain open.
