# Proposed architecture

## Technology choices

Go backend; React/TypeScript with Tailwind and shadcn/ui; SQLite for local mode; PostgreSQL for future hosted mode; Docker packaging. These are proposed defaults, not existing implementation. Prefer a modular monolith initially.

## Components

| Module             | Responsibility                                                          |
| ------------------ | ----------------------------------------------------------------------- |
| HTTP ingress       | Environment resolution, routing, size limits, correlation IDs           |
| Provider registry  | Versioned profiles and adapter registration                             |
| Simulation engine  | State transitions, synthetic IDs, scenario execution                    |
| Credential service | Test-only keys, signing and verification                                |
| Callback worker    | Durable outbox, retries, acknowledgement capture                        |
| Inspector          | Redacted request/response traces and validation findings                |
| Test runner        | Fixtures, assertions, deterministic clock and seed                      |
| Persistence        | Environments, bills, payments, events, delivery attempts                |
| UI/API             | Management and simulation controls separate from native provider routes |

## Data and reliability

Scope every record to an environment. Store monetary values as exact decimal or integer minor units with explicit currency rules; never floats. Keep immutable event history and separate delivery attempts. Use transactional outbox and idempotency keys; provider-specific duplicate behavior must remain configurable. Record event time separately from delivery time. Provide reset and fixture import/export with redaction.

## Deployment

Local mode binds to loopback by default; no mandatory telemetry or external dependencies at runtime. Permit explicit local callback destinations. Hosted mode requires tenant isolation, authentication, quotas, controlled egress, encryption and retention policies before public launch.

## Testing

Unit tests for state and cryptography; golden wire fixtures for protocol compatibility; integration tests for persistence and callback delivery; end-to-end tests using a sample application. Inject clock and random source for repeatability. Do not claim parity without documented evidence.

## Suggested layout

```
cmd/gwara/
internal/{engine,store,callbacks,security,httpapi}/
providers/gepg/
providerapi/
web/
fixtures/
examples/
docs/
```
