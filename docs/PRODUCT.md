# Product concept

## Mission

Make payment integration accessible, repeatable and testable without real money or dependence on provider support hours.

## Users

Individual developers, students, software teams, QA engineers, institutional IT departments and payment providers seeking better onboarding infrastructure.

## Core experience

The workspace contains provider profiles, environments, test service providers, bills, simulated payments, request logs, callback deliveries, scenarios and test reports. A virtual terminal allows a developer to look up a synthetic bill, select a simulated payment channel and trigger a provider-native event. The terminal must distinguish simulated balances from real funds.

## UX direction

Use React, Tailwind and shadcn/ui as proposed defaults. Provide a workspace navigation rail, transaction explorer with filters, request/response split view, XML tree and raw views, validation findings, callback timeline and a scenario editor. Keep test environment identity visible everywhere. Support keyboard navigation and accessible status indicators.

## Scope

MVP: one verified GePG profile, local single-user environment, synthetic credentials, bill lifecycle, callback inspection and deterministic test runner. Later: additional providers, shared environments, hosted service, private profiles and enterprise administration.

## Non-goals

Real payment processing, settlement, custody, production credential storage, official certification or a mandatory universal payment abstraction.

## Success measures

Time to first successful simulated integration; proportion of documented scenarios covered; reproducibility of tests; external provider contributions; developer-reported onboarding friction. Establish baselines through pilot users before setting numeric targets.
