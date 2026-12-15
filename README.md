# Stock Trading Lab

**Open-source AI Chart Intelligence**

An agent-ready platform for AI-assisted Chinese A-share chart understanding, technical pattern research, and—over time—historical analog retrieval and evidence-based outcome statistics.

> Current release focus: chart screenshot analysis and explainable classical pattern recognition. Historical similarity search and outcome statistics are staged for later phases. This project is research software, not an automated trading or brokerage system.

## Product direction

Stock Trading Lab is an open-source, agent-ready chart intelligence platform for the China A-share market. Its immediate purpose is to turn a chart image into a structured, explainable analysis—not to build a complete trading terminal.

The long-term vision may expand into a broader trading decision-support system. Account management, portfolio risk, multi-stock ranking, and trade journaling are future extensions and are not v0.1 acceptance requirements.

## Current scope

- Upload one chart screenshot for one primary security.
- Extract only information visibly supported by the image.
- Separate observable facts, technical interpretations, and conditional trading hypotheses.
- Identify a deliberately limited first set of trends, market structures, and classical patterns.
- Explain evidence, uncertainty, counter-evidence, and invalidation conditions.
- Expose the same core analysis capabilities through a lightweight web interface and programmatic interfaces.

## Planned research phases

1. **v0.1 — Screenshot analysis and classical patterns:** image validation, visual extraction, user correction, basic structure/pattern analysis, and evidence-based report generation.
2. **Phase 2 — Historical analog retrieval:** retrieve similar historical price-action structures from validated OHLCV data.
3. **Phase 3 — Outcome statistics:** estimate forward outcome distributions only from sufficient, documented samples with out-of-sample validation.

Historical pattern probabilities are not part of v0.1. A model's visual-recognition confidence must never be presented as the probability of a future price move.

## Design principles

- Evidence before conclusions; uncertainty must be explicit.
- Never invent prices, dates, symbols, timeframes, indicators, or unseen candles.
- Keep visual extraction, deterministic analysis, and language-model explanation separate.
- Keep the Python core independent from Web, REST, MCP, CLI, and any specific agent client.
- Use adapters for vision providers and future market-data providers.
- User-provided API keys remain local and must never be committed.
- No automatic brokerage orders.
- No fabricated backtests, accuracy claims, or outcome probabilities.

## Architecture at a glance

- **Core service:** shared application-level analysis workflow.
- **Vision adapter:** provider-neutral interface for image understanding; v0.1 may ship one concrete provider.
- **Pattern engine:** deterministic, testable rules for supported patterns.
- **Report layer:** structured results and human-readable explanations.
- **Adapters:** Web and REST first; MCP as a thin adapter after core contracts stabilize; CLI can follow.
- **Future historical engine:** OHLCV ingestion, analog retrieval, and validated outcome research.

See [docs/PRD.md](docs/PRD.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), and [docs/ROADMAP.md](docs/ROADMAP.md).

## Development status

The repository is in its documentation and foundation stage. No production application code or automated test suite is claimed to exist yet. See [CHANGELOG.md](CHANGELOG.md) and [docs/research/DATA_SOURCE_VALIDATION.md](docs/research/DATA_SOURCE_VALIDATION.md) for current research status.

## Safety and limitations

This project provides research and decision-support information, not personalized financial advice. Chart patterns are uncertain and can fail. Any future trade-planning functionality must include explicit assumptions, risk controls, and a clear option not to trade.

## Contributing

Contributions are welcome after reviewing [CONTRIBUTING.md](CONTRIBUTING.md). Please propose changes through issues or pull requests and include tests for deterministic logic.
