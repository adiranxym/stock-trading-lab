# Product Roadmap

A phase is not complete merely because a design or task list exists. Completion requires evidence and acceptance checks.

## Phase 0 — Product and architecture baseline

- [x] Confirm open-source AI chart intelligence positioning.
- [x] Prioritize screenshot analysis and classical pattern recognition for v0.1.
- [x] Defer the full trading decision-support suite.
- [x] Record historical analog retrieval as Phase 2.
- [x] Record forward outcome statistics as Phase 3.
- [ ] Publish and review the documentation baseline.
- [ ] Review project license and data/image redistribution constraints.

## v0.1 — Screenshot analysis and classical patterns

**Goal:** complete one end-to-end workflow from chart image to explainable report.

### Milestone 1: Core foundation
- [ ] Python 3.12 project configuration and isolated virtual-environment instructions.
- [ ] Typed domain contracts and Core Service.
- [ ] Image upload validation and local storage policy.
- [ ] Configuration and secret handling.
- [ ] Unit-test foundation and CI.

### Milestone 2: Vision extraction
- [ ] Provider-neutral Vision Adapter interface.
- [ ] One real vision provider implementation.
- [ ] Structured extraction schema with read/estimated/unknown status.
- [ ] Offline mocked-provider tests.
- [ ] User review and correction of extracted fields.

### Milestone 3: Pattern and structure analysis
- [ ] Uptrend, downtrend, and range-bound structure.
- [ ] Double top and double bottom candidates.
- [ ] Ascending and descending triangle candidates.
- [ ] Bullish and bearish engulfing candidates where candle data is sufficiently visible.
- [ ] Breakout and breakout-retest context where visible evidence supports it.
- [ ] Evidence, counter-evidence, invalidation, and uncertainty for each candidate.

### Milestone 4: Report and interfaces
- [ ] Chinese-language report.
- [ ] Web upload/review/report flow.
- [ ] REST API backed by the same Core Service.
- [ ] Persistence and deletion behavior.
- [ ] Installation and usage documentation.

### v0.1 exit criteria

All v0.1 acceptance criteria in PRD.md are met and tests pass in a clean supported environment. No accuracy claim is made without a documented evaluation dataset and method.

## Phase 2 — Historical analog retrieval

**Goal:** retrieve structurally similar historical price-action windows from validated OHLCV data.

- [ ] Select and document data sources and usage rights.
- [ ] Build source adapters and normalized OHLCV schema.
- [ ] Validate continuity, missing sessions, corporate-action adjustment, units, suspensions, and outliers.
- [ ] Define a reproducible similarity representation.
- [ ] Compare swing structure, normalized price path, candle characteristics, volume, volatility, prior trend, and pattern location.
- [ ] Return analog examples with dates, source provenance, similarity method, and limitations.
- [ ] Test for look-ahead leakage and duplicate/overlapping windows.

Phase 2 does not automatically imply statistically reliable forward probabilities.

## Phase 3 — Forward outcome statistics

**Goal:** calculate descriptive and, only when justified, inferential statistics for historical analog cohorts.

- [ ] Predefine horizons such as 5, 10, and 20 trading sessions.
- [ ] Predefine up/down/sideways labels and volatility-aware thresholds.
- [ ] Define handling when upper and lower thresholds are touched in the same daily bar.
- [ ] Calculate outcome distributions, MFE, MAE, time-to-threshold, and false-breakout rates where appropriate.
- [ ] Report sample counts, sample period, regime, confidence intervals, and out-of-sample performance.
- [ ] Address overlapping samples, look-ahead bias, survivorship bias, and overfitting.
- [ ] Suppress or qualify estimates when sample size or validation is inadequate.

No probabilities may be fabricated or inferred from visual-recognition confidence.

## Future extensions — broader trading decision support

Long-term possibilities, not v0.1 commitments:

- Market and sector context.
- Multi-stock comparison and watchlists.
- Trade planning with explicit entry, exit, and risk assumptions.
- Account and portfolio risk management.
- Trade journaling and performance review.
- Optional market-data API workflows.

Each extension requires a separate scope decision and validation plan.

## Release discipline

For every milestone, update this roadmap, record material decisions, add tests, document limitations, and do not claim completion based on unverified assumptions.
