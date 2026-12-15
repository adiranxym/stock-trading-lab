# Product and Architecture Decision Log

Accepted decisions should change only through explicit discussion and a new dated entry. Do not silently rewrite the rationale for an earlier decision.

## D-001 — Focused product positioning
**Status:** Accepted  
**Date:** 2026-12-15

Stock Trading Lab's current positioning is an open-source AI chart analysis and historical pattern research platform. A broader trading decision-support system remains a possible future expansion, not the current product scope.

**Rationale:** Validate the visual-analysis workflow and pattern engine before taking on market-data, portfolio, and account complexity.

## D-002 — v0.1 starts with screenshot analysis
**Status:** Accepted  
**Date:** 2026-12-15

The primary workflow is one chart screenshot → image validation and extraction → user correction → classical structure/pattern analysis → explainable report.

Screenshot-only analysis must not call external market-data APIs, quote pages, news, financial statements, or capital-flow services to fill gaps.

## D-003 — Historical research is staged
**Status:** Accepted  
**Date:** 2026-12-15

- v0.1: classical structure and pattern recognition from visible chart information.
- Phase 2: historical analog retrieval from validated OHLCV sequences.
- Phase 3: forward outcome statistics using documented samples and validation.

Statistical thresholds and sample-size gates must be researched and documented before becoming product rules.

## D-004 — Recognition confidence is not outcome probability
**Status:** Accepted  
**Date:** 2026-12-15

A confidence score for reading an image or recognizing a pattern must never be represented as the probability of future price movement.

## D-005 — Core engine is interface-independent
**Status:** Accepted  
**Date:** 2026-12-15

The Python Core Service is the single application workflow used by Web, REST, MCP, and later CLI adapters. Transport adapters must not duplicate analysis logic.

## D-006 — Modular monolith initially
**Status:** Accepted  
**Date:** 2026-12-15

Start with a Python modular monolith. Do not introduce microservices or distributed infrastructure without a demonstrated requirement.

## D-007 — Vision provider is replaceable
**Status:** Accepted  
**Date:** 2026-12-15

Use a provider-neutral Vision Adapter. v0.1 may implement one real provider, but provider-specific SDKs and response formats must not leak into Core Service or pattern engine.

## D-008 — No automated brokerage execution
**Status:** Accepted  
**Date:** 2026-12-15

The project will not place brokerage orders. Any future trade-planning feature is decision support only and must include explicit risk assumptions.

## D-009 — Data-source research does not block screenshot-only v0.1
**Status:** Accepted  
**Date:** 2026-12-15

The A-share data-source validation report is retained as research for future historical OHLCV capabilities. BaoStock is a conditional local-prototype candidate only and is not approved as the sole production data source.

## D-010 — Private user data stays out of Git
**Status:** Accepted  
**Date:** 2026-12-15

API keys, private chart screenshots, local databases, account data, and personal trading records must not be committed. Public test fixtures must have clear provenance and redistribution permission.

## Decision change process

When a decision changes:
1. Explain the new requirement or evidence.
2. Identify affected PRD, architecture, roadmap, tests, and interfaces.
3. Add a new decision entry; do not silently erase history.
4. Update the relevant normative documents in the same change set.
