# Changelog

## [Unreleased]

## [0.5.0] - 2026-12-16

### Changed

- **Breaking:** Support `autumn-web` 0.12. The plugin now needs `autumn-web`
  0.12. Apps on `autumn-web` 0.11 stay on 0.4.0.

## [0.4.0] - 2026-11-20

### Changed

- **Breaking:** Support `autumn-web` 0.11. The plugin now needs `autumn-web`
  0.11. Apps on `autumn-web` 0.10 stay on 0.3.0.

## [0.3.0] - 2026-11-06

### Changed

- **Breaking:** Support `autumn-web` 0.10. The plugin now needs `autumn-web`
  0.10 and Rust 1.97. Apps on `autumn-web` 0.9 stay on 0.2.0.

## [0.2.0] - 2026-10-31

### Changed

- Support `autumn-web` 0.9. The plugin now needs `autumn-web` 0.9.

## 0.1.0

- `AthenaPlugin` and the `Athena` extractor.
- `AthenaQuery` with bound parameters, `execute`, `fetch` and `fetch_as`.
- A timeout, a row limit, a byte limit and a concurrency limit for each query.
- The plugin stops timed-out, dropped and open-at-shutdown queries in Athena.
- A readiness check and Prometheus metrics.
- `FakeAthena` for tests (feature `test-support`).
