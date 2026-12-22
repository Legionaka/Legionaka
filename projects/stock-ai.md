# Stock AI — Market Research Agent

> **Repository visibility:** private. This is a public overview of the project; the source repository and local data are not publicly browseable.  
> **Deployment status:** local research application. No hosted production service or automated scheduled ingest is claimed.

## Overview

Stock AI is a market-research assistant with two parts:

1. A quantitative backend that ingests historical market data, builds technical features, evaluates forecasting models and returns probabilistic estimates with uncertainty.
2. A tool-calling language-model interface that retrieves figures from the backend and explains the results with their source and limitations.

The project is designed to make the analysis inspectable, not to produce confident-sounding investment predictions.

## Engineering work

- **Data pipeline:** market-data ingestion, validation and cleaning, SQLite persistence, idempotent upserts and incremental refresh.
- **Feature engineering:** hand-written pandas indicators and forward-return targets, with checks that future data does not leak into past features.
- **Model evaluation:** chronological walk-forward backtesting, horizon-based purging, fold-local probability calibration and comparison with simple baselines.
- **Uncertainty:** probabilistic direction estimates, volatility-based return ranges, calibration diagnostics and block-bootstrap intervals.
- **API:** Flask endpoints for health, quotes, indicators, forecasts and research questions.
- **LLM integration:** provider adapters and validated tool dispatch, with source-aware responses, request limits and explicit out-of-scope handling.
- **Testing:** offline test suite using fixtures and mocks rather than requiring live market-data or model-provider calls.

## Technical approach

| Area | Implementation |
|---|---|
| Language and data | Python, pandas, scikit-learn |
| Storage | SQLite |
| API | Flask |
| Modelling | Logistic regression, gradient boosting and GARCH volatility |
| Evaluation | Walk-forward validation, calibration and baseline comparison |
| LLM integration | Tool-calling adapters for supported providers |
| Quality | pytest, Ruff and GitHub Actions |

## Verification evidence and limitations

The project README records a local verification on **21 December 2026** with **328 offline tests passing**, alongside Ruff, compilation and results-consistency checks. This is the repository's recorded local result, not an independent re-run in this profile update.

The project is also explicit about what the evidence does **not** show:

- No demonstrated directional forecasting edge.
- No completed prospective forward test.
- No hosted API or verified scheduled ingestion.
- A small live-provider pilot is a workflow check, not evidence of model quality.

Forecast outputs are research estimates with uncertainty, not price targets or buy/sell recommendations. This distinction is enforced in the project's own response rules and documentation.

## Access

The implementation repository is private. This overview describes the engineering approach and documented verification without implying public source access, live deployment or investment performance.
