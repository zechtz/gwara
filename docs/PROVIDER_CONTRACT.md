# Provider extension contract (draft)

## Design

Use compile-time Go registration initially. Avoid arbitrary runtime plugin execution. The public providerapi package should be versioned independently of internal engine types. A provider owns wire formats and protocol semantics; core owns persistence, scheduling, environment isolation and inspection.

```go
// Illustrative API, not a published interface.
type Provider interface {
    Manifest() Manifest
    Routes() []Route
    Handle(ctx context.Context, req Request, env Environment, svc Services) (Response, error)
    Simulate(ctx context.Context, event Event, env Environment, svc Services) error
    Scenarios() []Scenario
}
```

Request and Response preserve raw bytes, headers, method and path. Services expose scoped storage transactions, clock, synthetic ID generation, test signing, trace findings and durable callback enqueueing. Adapters must not directly access other environments or uncontrolled network destinations.

## Required profile metadata

Provider ID, profile version, contract version, supported operations, authentication/signature modes, documentation references, fixture provenance, known limitations and compatibility status. Version profiles independently and pin them per environment.

## Contributor workflow

Create an adapter package; register routes and capabilities; implement native parsing, validation and response encoding; define provider-specific state transitions and callbacks; add positive and negative fixtures; run the contract suite; submit documentation and a PR. No core modifications should be necessary for ordinary provider additions.

## Acceptance

Validate malformed requests, missing credentials, duplicate events, callback retries, isolation and deterministic execution. Distinguish documented, observed, assumed and unsupported behavior. Unverified behavior must be labelled and not silently presented as provider-compatible. Review documentation redistribution rights before including fixtures.
