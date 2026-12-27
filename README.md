# pact

An embeddable webhook and job delivery engine written in [Blood](https://github.com/anomalyco/blood), backed by pure-Blood SQLite (`sql` + `sql.sqlite`) with zero external database dependencies.

## Features

- **Durable SQLite queue (`store.blood`)** — atomic idempotent enqueue (`UNIQUE(endpoint_id, idempotency_key)`), transactional job leasing (`claim_due_jobs`), crash recovery via lease expiration (`reclaim_expired_leases`), immutable delivery attempt audit logs, and dead-letter queue (DLQ) inspection & replay.
- **Per-endpoint resilience (`policy.blood`, `engine.blood`)** — overflow-safe exponential backoff with deterministic jitter, integer-millitoken token-bucket rate limiting, and a `Closed` / `Open` / `HalfOpen` circuit breaker that defers jobs without burning retry attempts.
- **Typed effect seams (`transport.blood`, `api.blood`)** — swap `Deliver.Http` for `Deliver.Chaos` or custom test layers; `@derive(http.Api)` generates the HTTP router (`PactApi.Http.App`), typed client (`PactApi.Http.Client`), and OpenAPI schema from a single service definition.
- **Virtual-time simulator (`pact simulate`)** — runs outage, flaky, rate-limit, and worker-crash scenarios against in-memory SQLite at hundreds of times real-time with zero wall-clock sleeps.
- **Formal verification (`pact_tests.blood`)** — SQLite integration tests, zero-socket `http.Call.Loopback` API tests, shrinking property tests (`verify.property`), and an exhaustive finite-state model check (`verify.spec` + `Spec.explore`) proving delivery lifecycle invariants across all reachable states.

## Quick Start

Requires [Blood](https://github.com/anomalyco/blood) (`v0.0.25+`).

```sh
# Fetch locked dependencies, typecheck, lint, and run all tests (unit + property + model check)
blood pkg fetch
blood check
blood lint
blood test

# Build native binary
blood build pact.main -o pact
```

### Run virtual-time simulations

```sh
./pact simulate outage --jobs 100 --seed 42
./pact simulate flaky --jobs 80 --seed 1
./pact simulate rate-limit --jobs 60 --seed 5
./pact simulate crash-recovery --jobs 50 --seed 7
```

### Manage a local SQLite queue

```sh
./pact init --db pact.db
./pact endpoint add billing https://hooks.example.test/billing --rate 10 --burst 20 --max-attempts 5 --db pact.db
./pact enqueue 1 inv_001 invoice.paid '{"amount":4200}' --db pact.db
./pact tick --db pact.db
./pact job 1 --db pact.db
./pact dlq list --db pact.db
./pact dlq replay all --db pact.db
./pact stats --db pact.db
./pact openapi
```

## Project Layout

| File | Purpose |
|---|---|
| `types.blood` | Domain models (`Endpoint`, `Job`, `Attempt`, `Stats`, `PactError`) |
| `policy.blood` | Backoff + jitter, HTTP status classification, `TokenBucket`, `CircuitBreaker` |
| `store.blood` | Pure-Blood SQLite schema, idempotent enqueue, leasing, DLQ, stats |
| `transport.blood` | `Deliver` service with `Deliver.Http`, `Deliver.AlwaysOk`, and `Deliver.Chaos` |
| `engine.blood` | Delivery scheduler (`tick`) and virtual-time simulator (`run_simulation`) |
| `api.blood` | `@derive(http.Api)` ingest & management API + OpenAPI generation |
| `main.blood` | CLI entrypoint |
| `pact_tests.blood` | Integration, loopback HTTP, simulation, shrinking property, and model-check tests |
