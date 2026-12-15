# Contributing

Thank you for your interest in Stock Trading Lab.

## Before contributing

1. Read README.md.
2. Read AGENTS.md and relevant sections of docs/PRD.md.
3. Check docs/DECISIONS.md before proposing architectural changes.
4. Search existing issues and pull requests to avoid duplicate work.

## Scope

The current focus is screenshot-based chart intelligence and classical pattern research. Contributions that expand into full account management, automated trading, or unrelated market-terminal functionality should begin with a product-scope discussion.

## Development expectations

- Use Python 3.12 for the initial backend unless a documented decision changes it.
- Keep the Core Service independent of transport and provider-specific SDKs.
- Add tests for deterministic logic and edge cases.
- Use mocked providers for offline tests.
- Keep secrets, private screenshots, user databases, and personal trading records out of Git.
- Document data/image provenance and redistribution permissions for fixtures.
- Avoid unsupported performance, accuracy, or profitability claims.

## Pull requests

A useful pull request should include problem statement and motivation, implementation summary, relevant issue link, tests run and exact results, documentation updates, and known limitations or follow-up work.

Keep changes focused and reasonably small. Do not force-push shared branches or rewrite history without agreement.

## Pattern and research contributions

Pattern definitions must be explicit enough to test. Include positive, negative, and ambiguous cases. Historical research must document data source, sample selection, date range, labels, validation method, and limitations. Do not submit fabricated backtests or unsupported probability claims.
