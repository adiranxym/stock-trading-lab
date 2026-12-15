# Product Requirements Document

**Product:** Stock Trading Lab  
**Positioning:** Open-source AI Chart Intelligence  
**Primary market context:** China A-share (Shanghai and Shenzhen)  
**Initial interaction language:** Simplified Chinese  
**Initial workflow:** Upload one chart screenshot and receive an evidence-based analysis report  
**Status:** Focused product baseline for v0.1

## 1. Product vision

Stock Trading Lab is an open-source, agent-ready platform for understanding stock charts and researching technical patterns. Its immediate purpose is to turn a chart image into a structured, explainable analysis—not to build a complete trading terminal.

The long-term product may grow into a broader trading decision-support system. Account management, portfolio risk, multi-stock ranking, and trade journaling are future extensions and are not v0.1 acceptance requirements.

## 2. Target users and use cases

Initial users are individual traders, researchers, and developers who want to:

1. Upload a chart screenshot and identify visible security, timeframe, chart structure, and indicators when legible.
2. Understand trend direction, market structure, visible support/resistance areas, and candidate classical patterns.
3. See evidence supporting each conclusion, including counter-evidence and invalidation conditions.
4. Receive conditional scenarios rather than deterministic price predictions.
5. Correct visual-extraction fields before relying on the analysis.
6. Use the same analysis engine from a web interface or compatible AI agent/programmatic client.

## 3. Product principles

- Evidence first: every material conclusion should point to visible image evidence or a clearly identified deterministic calculation.
- Distinguish directly observable facts, technical interpretations, and conditional trading hypotheses.
- Use unknown, estimated, or unreadable states rather than guessing.
- Do not output exact price levels when the image's price axis cannot support them.
- Keep deterministic pattern rules testable independently of a vision model.
- Keep vision-provider integration behind an adapter.
- Keep the core service independent of any chat client or agent framework.
- Keep API keys, private screenshots, personal trade records, and local databases out of source control.

## 4. v0.1 scope

### 4.1 Input and image validation

- Accept one PNG, JPG, or JPEG image per analysis.
- Expect one primary security chart.
- Validate file type, size, dimensions, and basic readability.
- Detect or warn about multiple chart panels, cropping, overlays, unreadable labels, or missing axes when possible.
- Do not silently select one chart from a multi-chart image.
- Preserve the original image only according to configured local storage and retention policy.

### 4.2 Visual extraction

Extract only information actually visible and legible:

- Security code/name and market, if displayed.
- Timeframe and visible date range, if displayed.
- Price-axis labels and visible price range, if readable.
- Candlestick direction and visible local highs/lows.
- Volume bars and their visible relationship to price.
- Moving averages or indicators only when their identity/labels are clear.
- Current price or crosshair values only when explicitly displayed.

Each extracted field must include a status such as read, estimated, or unknown, plus confidence or equivalent uncertainty information. Estimated prices must be marked as estimates.

### 4.3 User correction

Present key extracted fields for confirmation where practical. Users must be able to correct security, timeframe, date range, price-axis interpretation, and indicator labels. Reports must distinguish model-extracted values from user-confirmed or corrected values.

### 4.4 v0.1 technical analysis

The initial analysis covers:

- Visible trend direction and market structure.
- Uptrend, downtrend, and range-bound structure.
- Candidate support and resistance zones, expressed as ranges or relative chart locations when exact prices are unreliable.
- Visible volume behavior.
- Supported classical patterns from the initial catalog.
- Breakout and pullback context when evidence is visible.
- Bullish, bearish, and neutral/sideways conditional scenarios.
- Counter-evidence, failure conditions, and follow-up observations.

The initial pattern catalog is deliberately limited and defined in [PATTERN_DEFINITIONS.md](PATTERN_DEFINITIONS.md). The system may return multiple candidates or uncertain; it must not force a label.

### 4.5 Report structure

1. Summary and overall analysis confidence.
2. Image/extraction summary and field-status table.
3. Directly observable facts.
4. Trend and market-structure interpretation.
5. Candidate patterns and supporting evidence.
6. Key price zones, with precision limited by readable scale.
7. Conditional scenarios and triggers.
8. Counter-evidence and invalidation conditions.
9. Image limitations and missing context.
10. Statement that the analysis is not a guaranteed forecast.

### 4.6 Interfaces

- Lightweight Chinese-language web interface for upload, review/correction, and report display.
- REST API backed by the same Core Service.
- MCP adapter after core request/response contracts stabilize.
- CLI as a later convenience interface, not a v0.1 blocker.

## 5. Explicit non-goals for v0.1

- Full real-time stock quote terminal.
- Automatic full-market stock screening or ranking.
- Automatic brokerage orders or trading execution.
- Account balance, holdings, portfolio risk, or drawdown management.
- Personalized share quantity, position sizing, commissions, or slippage derived from a chart screenshot.
- Complete backtesting platform.
- Historical analog retrieval or forward outcome probabilities.
- Multi-user SaaS, microservices, Kubernetes, or infrastructure without demonstrated need.

## 6. Screenshot-only data boundary

The screenshot-analysis path must not call market-data APIs, quote pages, news, financial statements, capital-flow services, or other external sources to fill gaps in the image.

It must not infer unseen candles, hidden dates, adjustment status, missing price ticks, or unreadable indicator values. A screenshot is not a substitute for a complete OHLCV time series.

If the image is blurry, cropped, ambiguous, or missing essential context, state the limitation and request a better image or clarification rather than inventing precision.

## 7. Historical research roadmap

Historical analysis is a separate future capability and must not be implied by screenshot-only reports.

### Phase 2 — Historical analog retrieval

- Accept validated OHLCV sequences from documented data sources or user-provided data.
- Normalize price sequences and compare price-action structure, swing points, candle bodies/wicks, volume behavior, volatility, preceding trend, and pattern location.
- Retrieve comparable historical windows with source, date, similarity method, and limitations.
- Avoid pixel-only screenshot similarity as the primary method when structured OHLCV is available.

### Phase 3 — Forward outcome statistics

- Define forward horizons (initial research candidates: 5, 10, and 20 trading sessions) and outcome labels before testing.
- Define thresholds using a documented volatility-aware method such as ATR; define up, down, or sideways outcomes.
- Measure outcome distributions, MFE, MAE, time to threshold, and false-breakout frequency where applicable.
- Report sample size, date range, market regime, confidence intervals, and out-of-sample results.
- Prevent look-ahead leakage, overlapping-window contamination, survivorship bias, and parameter overfitting.
- If daily bars touch both upper and lower thresholds within the same bar and intraday order is unavailable, do not guess which threshold was reached first.
- Never fabricate probabilities. If sample size or validation is inadequate, show descriptive results with an explicit warning or no probability estimate.

Visual-recognition confidence is not a forward-return probability.

## 8. Architecture requirements

- Python modular monolith for the initial implementation.
- Core analysis service independent of Web, REST, MCP, CLI, and specific agent clients.
- Typed contracts for inputs and outputs.
- Vision provider accessed through a replaceable adapter.
- Deterministic pattern logic separated from model-generated explanations.
- Local persistence for analysis metadata and user corrections; private uploads remain local and configurable.
- Historical data storage may use Parquet/DuckDB in a future phase; it is not a v0.1 requirement.
- No Docker or distributed infrastructure requirement for the initial local prototype.

See [ARCHITECTURE.md](ARCHITECTURE.md).

## 9. Privacy and security

- Read API keys from environment variables or local ignored configuration.
- Provide a placeholder-only .env.example.
- Never log secrets or include them in reports.
- Do not commit private screenshots, user data, local databases, or raw personal trading records.
- Document image retention and deletion behavior before enabling persistent uploads.
- Validate uploaded file content, not only filename extensions.

## 10. v0.1 acceptance criteria

1. A user can upload one valid chart screenshot.
2. Invalid, ambiguous, or low-quality images receive a clear validation response.
3. Extracted fields distinguish read, estimated, and unknown states.
4. Users can correct key extraction fields before finalizing analysis.
5. Reports separate facts, interpretations, and hypotheses.
6. The initial pattern catalog can be tested with deterministic fixtures or controlled examples.
7. Reports explain evidence, counter-evidence, uncertainty, and invalidation conditions.
8. Screenshot-only analysis makes no external market-data or news calls.
9. Web and REST invoke the same Core Service.
10. Automated tests cover core contracts, pattern rules, validation, and mocked vision-provider behavior.
11. Setup works in a clean Python 3.12 environment without requiring Docker.
12. No secrets or private user data are present in the repository.

## 11. Future extensions

The following are long-term possibilities, not current v0.1 scope:

- Multi-stock comparison.
- Market-data adapters and normalized historical OHLCV storage.
- Trade planning with explicit entry, exit, and risk assumptions.
- Account and portfolio risk tools.
- Trade journal and performance review.
- Broader trading decision-support workflows.

Each extension requires its own requirements, data-quality validation, and acceptance criteria before implementation.
