# Architecture

## 1. Goals

Support an open-source chart-analysis engine used by people through a web interface and by external AI agents/programmatic clients. The core analysis workflow must be independent of the interface and any specific vision-model vendor.

## 2. Architectural style

Use a Python modular monolith initially. Avoid microservices and distributed infrastructure until concrete requirements justify them.

~~~text
Web UI ───────┐
REST API ─────┼──> Core Service ──> Vision Adapter
MCP Adapter ──┤         │          Pattern Engine
CLI (later) ──┘         │          Report Builder
                        └────────> Local Storage
~~~

All interfaces call the same Core Service. Business and analysis logic must not be reimplemented in route handlers or MCP wrappers.

## 3. Core modules

### core
Owns application use cases and orchestration. Coordinates image validation, extraction, user corrections, pattern analysis, and report generation. Does not import Web, MCP, or vendor-specific SDKs.

### vision
Defines provider-neutral request/response contracts, image preparation, and one initial real provider adapter. Returns structured observations with field-level status and confidence. Validates model output against schemas and never silently fills missing values.

### patterns
Implements deterministic, testable rules for supported patterns and structures. Returns candidates, evidence, invalidation conditions, and rule/version metadata. Supports uncertain and multiple candidates.

### reports
Converts validated analysis objects into stable structured output and human-readable Chinese reports. Keeps facts, technical interpretations, and conditional hypotheses separate.

### storage
Stores analysis metadata, user corrections, report versions, and configurable local image references. Defines deletion behavior. Private data remains outside source control.

### api
FastAPI routes and request/response schemas. Thin transport layer; delegates all work to Core Service. No pattern rules embedded in endpoints.

### mcp
Planned thin MCP adapter after Core Service contracts stabilize. Exposes tools that call Core Service; contains no independent analysis logic.

### cli
Optional later interface for batch/local workflows. Calls Core Service.

### historical (future)
OHLCV ingestion and normalization, data-source adapters and provenance, historical analog retrieval, and forward outcome evaluation. Not required for screenshot-only v0.1.

## 4. Data flow

1. Receive an image and validate file type, size, and dimensions.
2. Create an analysis record and image reference under configured local storage policy.
3. Call the configured Vision Adapter.
4. Validate structured extraction.
5. Present key fields for user confirmation/correction.
6. Convert confirmed observations into normalized analysis inputs.
7. Run deterministic pattern and market-structure rules.
8. Build a report containing evidence, uncertainty, counter-evidence, and invalidation conditions.
9. Persist report metadata and corrections according to retention settings.
10. Return the same domain result through Web or REST.

## 5. Domain contracts

Prefer explicit typed models for AnalysisRequest, ImageMetadata, ExtractedField, ChartObservation, PatternCandidate, EvidenceItem, Scenario, and AnalysisReport.

ExtractedField should include a status such as read, estimated, unknown, or user_confirmed. Contracts should be versioned when changes affect API or MCP consumers.

## 6. Vision and deterministic logic boundary

The vision model interprets pixels and extracts candidate observations. It is not the sole authority for technical conclusions.

Deterministic code should handle calculations and rule checks whenever inputs support them. If the screenshot does not provide reliable numerical data, the engine must remain qualitative or return unknown rather than fabricate precision.

Record provider prompts, model identifiers, image preprocessing settings, and schema versions where practical.

## 7. External interfaces

### Web
A lightweight server-rendered interface is sufficient for v0.1. FastAPI with Jinja2 and HTMX is a reasonable default; a separate SPA is not required.

### REST
Expose documented endpoints for upload/analysis, extraction review, and report retrieval. Routes call Core Service only.

### MCP
Add MCP after Core Service contracts stabilize. MCP tools are thin wrappers around existing use cases. MCP support depends on the client being compatible and configured; it does not make every agent automatically compatible.

### CLI
Add only when it materially improves developer workflows. It must call the same Core Service.

## 8. Storage

- SQLite may store analysis metadata, user corrections, and report records.
- Original screenshots belong in a configurable local upload directory, not the repository.
- Define deletion and retention semantics.
- Historical OHLCV storage is deferred; Parquet/DuckDB can be evaluated when Phase 2 begins.
- Do not store API keys in the database without an explicitly reviewed secure design.

## 9. Configuration and secrets

Use environment variables and a local ignored .env file. Commit only placeholder-only .env.example. Validate required configuration and never print keys in logs, exceptions, or reports.

## 10. Testing

- Unit-test deterministic rules independently of vision providers.
- Use mocked vision responses for offline tests.
- Test malformed provider output, unknown fields, low-quality images, and ambiguous charts.
- Test that API routes delegate to Core Service.
- Use fixed synthetic fixtures where redistribution rights for real chart images are unclear.

## 11. Provisional v0.1 technology choices

- Python 3.12.
- FastAPI and Pydantic.
- Pillow and/or OpenCV for image validation/preprocessing.
- NumPy as needed for deterministic feature calculations.
- SQLite for local analysis metadata.
- Jinja2 and HTMX for a lightweight web interface.
- Pytest for tests.
- One real vision provider behind a replaceable adapter.

Pandas, DuckDB, and Parquet are reserved for future structured historical-data work unless an immediate v0.1 use case is demonstrated.

## 12. Explicit non-goals

No microservices, Docker requirement, Redis, Kubernetes, automatic brokerage integration, or independent copies of analysis logic in each interface.
