# SDK strategy

SDKs are independent open-source libraries, not mandatory Gwara clients. Preserve provider-native types and behavior. Support configurable endpoints, transport, timeouts, signing and trust configuration; provide safe defaults and explicit test configuration. Never disable production signature verification to accommodate simulation.

## Initial Java work

Audit gepg-java licence, public API, XML utilities, dependencies, signing, error handling and tests. Decide with the maintainer whether to retain its existing repository and coordinates or introduce a new package. Preserve backward compatibility where practical.

## Distribution candidates

Java/Maven Central, Go modules, TypeScript/npm, PHP/Packagist, Python/PyPI, .NET/NuGet. Prioritize by contributor availability and demonstrated demand; do not promise simultaneous releases.

## Quality contract

Every SDK needs a quick start, synthetic credentials, golden serialization/signature tests, callback verification examples, typed errors, timeout guidance, release notes and CI against pinned simulator profiles. Cross-language fixtures should be shared where redistribution is permitted.

SDKs must work without Gwara and must not silently send test data to production. Official onboarding remains separate.
