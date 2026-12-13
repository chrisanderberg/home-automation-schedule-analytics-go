# Home Automation Analytics

A hobby project for understanding *how* and *when* people (or automations) change
home controls, then turning that raw event stream into analysis-ready artifacts.

The main goal is simple: make it easier to answer questions like:
- "Which control states are typical at different times of week?"
- "How often are changes human-driven transitions?"
- "What patterns are stable vs noisy over time?"

## Core hypothesis

For the same control and time-of-week bucket, different automation models may
produce different occupancy patterns, but user-correction behavior should reveal
a stable underlying preference signal.

This project tests that by combining:
- holding time (what the automation did)
- user-initiated transitions (what users corrected toward)
- CTMC stationary distributions as a comparable preference estimate

## What this repo is

This monorepo has two parts:
- `aggregation` (Go): ingest events and build dense, bucketed aggregates in SQLite
- `analytics` (Dagster + Python): read exported snapshots and produce analysis outputs

In short: **aggregate first, analyze second**.

## Why the split exists

Keeping ingestion/aggregation separate from analytics makes the system easier to
reason about:
- aggregation stays deterministic and storage-focused
- analytics can iterate independently without touching live ingestion state
- snapshots create a clean contract between the two layers

## Planned reports

The long-term output is human-readable reports (framework TBD, e.g. Evidence-like
publishable reports) that present **evidence**, not just raw tensors/metrics.

Planned report views include:
- model-vs-model comparison for the same control/time bucket
- clock-vs-clock comparison (UTC, local, solar variants) for the same model
- KDE-smoothed behavior summaries to reduce sparse/noisy bucket effects
- CTMC-derived stationary distributions as preference estimates
- agreement/divergence signals across models to test the core hypothesis

The reporting layer is intended to answer "which model and clock explain observed
user corrections best?" in a way that is reviewable by humans.

## Current status

- Aggregation service and snapshot export are implemented.
- Dagster analytics scaffolding exists.
- Advanced analytics (KDE/CTMC/report hardening) are planned milestones.

Status is tracked in `PLAN.md` (current milestone: 14).

## Quick start

From the repo root:

```bash
go test ./...
```

For additional run/test commands by component, see `TESTING.md`.

## Repository guide

- High-level requirements:
  - `REQUIREMENTS.md`
  - `AGGREGATION_REQUIREMENTS.md`
  - `ANALYTICS_REQUIREMENTS.md`
- Milestones and execution order:
  - `PLAN.md`
  - `CURRENT.md`
  - `STATUS.md`
- System behavior and contracts:
  - `ARCHITECTURE.md`
  - `API_CONTRACTS.md`
  - `INVARIANTS.md`
  - `GLOSSARY.md`
- Working assumptions and decisions:
  - `DECISIONS.md`

## License

See `LICENSE`.
