# Security policy (draft)

Gwara is intended for simulation only. Use synthetic credentials, certificates, bills and payment data. Never import production private keys or real customer records.

## Security requirements

Disable XML external entities and DTD processing; limit payload size and parsing depth; protect test private keys; redact sensitive headers and fields; prevent production endpoint use by default; enforce environment isolation. Hosted callback delivery must block private, loopback, link-local and metadata destinations, validate DNS and redirects, and apply egress restrictions. Local callbacks require an explicit policy suitable for local development.

Use durable delivery logs with bounded retention, dependency scanning, least-privilege execution and secure defaults. Never weaken signature validation in SDK production mode.

## Reporting

Do not disclose exploitable vulnerabilities publicly before maintainers have had a reasonable opportunity to respond. A private reporting channel must be configured before public release (for example GitHub private vulnerability reporting). No monitored security email or response SLA is established yet.

## Supported versions

No supported release exists at the concept stage. Publish a version support policy with the first release.
