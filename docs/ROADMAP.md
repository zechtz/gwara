# Roadmap

All milestones are proposed and gated by evidence, not fixed delivery dates.

| Milestone      | Deliverables                                           | Exit criteria                                                   |
| -------------- | ------------------------------------------------------ | --------------------------------------------------------------- |
| M0 Discovery   | Authorized specs, protocol matrix, licence decision    | Required GePG flows documented; unknowns tracked                |
| M1 Core        | Local runtime, registry, SQLite, synthetic credentials | Offline startup and isolated reset verified                     |
| M2 GePG        | Native bill flow and signature validation              | Positive/negative golden fixtures pass                          |
| M3 Terminal    | Simulated payment, callbacks, inspector                | Sample application completes full loop; retries observable      |
| M4 TestKit     | Scenario runner, CLI, CI examples                      | Deterministic reruns and meaningful exit codes                  |
| M5 OSS release | Docs, contributor template, packaging, Java example    | Clean-machine onboarding tested; security review complete       |
| M6 Expansion   | Second provider, additional SDKs                       | New provider added without invasive core changes                |
| M7 Cloud       | Shared environments and hosted controls                | Tenant isolation, egress security and operating costs validated |

## MVP release checklist

- [ ] No real money or production credentials required.
- [ ] Native request and callback formats verified against authorized evidence.
- [ ] Full bill-to-payment loop demonstrated.
- [ ] Duplicate and failure scenarios repeatable.
- [ ] Logs redacted; local callback policy documented.
- [ ] Known compatibility gaps published.
- [ ] Installation and contribution instructions tested.
