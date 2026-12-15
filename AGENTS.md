# Agent Instructions

These instructions apply to ChatGPT, Codex, and other coding agents working in this repository.

## Source of truth

- Read README.md, docs/PRD.md, docs/ARCHITECTURE.md, docs/ROADMAP.md, and docs/DECISIONS.md before material changes.
- The repository documents the agreed product direction. Do not silently broaden v0.1 into a complete trading terminal.
- If requirements conflict, stop and identify the conflict. Do not invent a resolution.
- Update relevant documentation when an accepted product or architecture decision changes.

## Product scope

- Current focus: open-source AI chart intelligence for screenshot analysis and classical pattern research.
- v0.1: one chart screenshot → extraction → user correction → supported pattern/structure analysis → explainable report.
- Phase 2: historical analog retrieval from validated OHLCV.
- Phase 3: forward outcome statistics with rigorous sample and out-of-sample validation.
- Full trading decision-support features are future extensions.
- No automatic brokerage execution.

## Engineering principles

- Keep the Python Core Service independent of Web, REST, MCP, CLI, and provider-specific SDKs.
- Keep transport adapters thin; all interfaces call the same Core Service.
- Keep vision-provider-specific code behind a replaceable adapter.
- Keep deterministic pattern logic separate from language-model interpretation.
- Use typed, validated input/output contracts.
- Prefer small, reviewable changes over large speculative scaffolding.
- Do not add infrastructure or dependencies without a concrete requirement.

## Evidence and financial-analysis safety

- Separate directly observable facts, technical interpretations, and conditional hypotheses.
- Never invent a symbol, price, date, timeframe, indicator value, candle, or volume observation.
- Mark uncertain or unreadable fields explicitly.
- Recognition confidence is not future-return probability.
- Never fabricate backtest results, accuracy metrics, sample sizes, or probabilities.
- Any future trade-planning capability must include assumptions, risk controls, and failure conditions.

## Privacy and security

- Never commit API keys, tokens, credentials, private screenshots, account data, personal trade records, or local databases.
- Keep .env local; commit only placeholder-only .env.example.
- Do not weaken ignore rules to make local user data appear in Git.
- Validate uploaded file content and handle untrusted model output as untrusted input.

## Workflow

1. Inspect repository state before editing.
2. Read relevant source files and existing tests.
3. State the intended small change and affected files.
4. Implement in a focused increment.
5. Add or update tests for changed behavior.
6. Run relevant tests and report exact results.
7. Update documentation and changelog where appropriate.
8. Never claim a test, network request, or integration succeeded unless actually executed.
9. Do not force-push or rewrite shared history without explicit authorization.
10. Preserve user work; inspect diffs before committing.

## Reporting

At task completion, report files changed, behavior added/changed, commands and tests actually run, known limitations, and whether changes were committed or pushed.
