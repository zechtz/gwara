# Gwara

**Real integrations. Simulated money.**

Gwara is a proposed open-source payment sandbox and developer toolkit, born in Tanzania and designed for developers everywhere. Its name comes from Tanzanian street slang for five shillings.

## Why Gwara?

Payment integrations should not depend on another person's availability. Developers integrating with Tanzania's Government e-Payment Gateway (GePG) can face PDF-based specifications, limited self-service testing and repeated implementation of signing, serialization and callbacks. Gwara aims to turn that experience into a reproducible, local development workflow.

## What Gwara aims to provide

- Provider-native payment API simulation, starting with GePG.
- A virtual payment terminal for simulated bill lookup and payment.
- Request inspection, schema validation and signature diagnostics.
- Callback delivery, acknowledgement inspection, retries and replay.
- Deterministic failure scenarios and automated compatibility tests.
- Independent SDKs and executable integration examples.
- A documented provider extension contract for community contributions.

## How it works

```mermaid
flowchart LR
 A[Developer application] -->|Native provider request| B[Gwara provider adapter]
 B --> C[Simulation engine]
 D[Virtual payment terminal] --> C
 C --> E[Callback dispatcher]
 E --> A
 C --> F[Transaction and request explorer]
```

Gwara emulates provider protocols rather than requiring a new proprietary payment API. Moving to a real provider should require configuration changes and any provider-specific onboarding, not a rewrite of business logic.

## Project status

**Concept / pre-implementation.** Features in this README are planned, not claims of working software. No installation command, container image or public endpoint is published by this document.

## Planned developer workflow

1. Start a local Gwara instance.
2. Select a versioned provider compatibility profile.
3. Create a test service provider and synthetic credentials.
4. Point your application at the simulator.
5. Submit a bill and inspect the response.
6. Simulate payment using the virtual terminal.
7. Verify callback handling and run repeatable regression scenarios.
8. Complete official provider onboarding and acceptance testing separately.

## Provider roadmap

GePG is the initial reference provider. Mobile money, bank APIs and payment aggregators are candidates for later contributions, subject to available specifications and verification. No affiliation or endorsement is implied.

## SDKs

The existing [gepg-java](https://github.com/zechtz/gepg-java) project is a candidate starting point for Java support. Its current API, licence and compatibility must be reviewed before adoption. Future Go, TypeScript, Python, PHP and .NET libraries should remain independently usable against real providers.

## Documentation

- [Product concept](docs/PRODUCT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Provider contract](docs/PROVIDER_CONTRACT.md)
- [GePG compatibility plan](docs/GEPG.md)
- [SDK strategy](docs/SDK_STRATEGY.md)
- [Roadmap and acceptance criteria](docs/ROADMAP.md)
- [Commercial strategy](docs/COMMERCIAL_STRATEGY.md)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)

## Relationship to NipeTano

NipeTano focuses on communications simulation; Gwara focuses on payment simulation. Both should work independently and may be composed in end-to-end tests through normal application interfaces.

## Licence and disclaimer

Apache-2.0 is the proposed licence, pending maintainer approval and review of third-party materials. Gwara is an unofficial simulator, not a payment gateway, financial institution or certification authority. Never use real payment credentials, customer data or funds in simulation. Passing Gwara tests does not imply official provider approval.
