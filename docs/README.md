# Engineering context

## About this repository

This repository provides Roslyn analyzers for Particular codebases.

- `src/` — implementation and tests
- `.github/workflows/` — CI pipelines

## Start here

- [Analyzer source](../src/Particular.Analyzers/) — find the implementation behind a diagnostic
- [Repository README](../README.md) — repository overview and contributor entry points
- [Contributing](../CONTRIBUTING.md) — contribution process

## Decisions and rationale

- [Architecture and design decisions](decisions/)

### Decisions recorded in pull requests

- Allow an explicit equality comparer to define key equality instead of requiring the key type to implement `IEquatable<T>` — [#287](https://github.com/Particular/Particular.Analyzers/pull/287)

Keep this index current when a canonical source is added, replaced, or retired; link, do not copy.
