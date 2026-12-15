# Testing and Validation

## Current status

The repository is currently at the documentation/foundation stage. No application test suite or production behavior is claimed until code and tests are added.

## Test layers

### Unit tests
- Image/file validation.
- Typed domain contracts and field-status handling.
- Trend and market-structure rules.
- Each supported pattern rule.
- Evidence and invalidation output.
- Report serialization and schema validation.

### Vision adapter tests
- Mock provider responses for offline and deterministic tests.
- Valid structured response.
- Missing or unknown fields.
- Malformed provider output.
- Provider timeout and error handling.
- Low-quality or ambiguous image cases.
- Ensure API keys are not exposed in logs or exceptions.

### API tests
- Upload validation.
- Request/response schema.
- User correction flow.
- Report retrieval and deletion.
- Verify routes delegate to Core Service rather than implementing separate analysis logic.

### Integration tests
- One end-to-end workflow using a mocked vision provider.
- Local storage and deletion behavior.
- Configuration validation.

## Fixtures

Prefer synthetic chart fixtures or images with documented permission to use and redistribute. Do not commit private user screenshots or personal trading records.

Each labeled fixture should document source/provenance, expected pattern or uncertain result, relevant timeframe/context if known, known ambiguity, and permission/license status.

## Historical research validation (future phases)

Before reporting retrieval or outcome statistics:
- Define labels and thresholds before evaluation.
- Separate development and out-of-sample periods.
- Prevent look-ahead leakage and overlapping-window contamination.
- Account for survivorship bias and transaction/data conventions where relevant.
- Report sample counts, date range, regime, confidence intervals, and missing-data policy.
- Do not infer future outcome probability from image-recognition confidence.

## Completion claims

A feature is not complete because code exists. It is complete only when its acceptance criteria are met and relevant tests have actually passed. Report skipped tests and environmental blockers explicitly.
