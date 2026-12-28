# VendFlow

A portfolio project for a simulated payment and device management platform for
connected vending machines, demonstrating AI-native software development for
fintech and IoT.

> **Simulation only.** VendFlow is designed for synthetic data and will not
> process real payments. Never enter real card details. It is not PCI DSS
> certified.

## Status

Pre-implementation: the repository contains project standards and a target
design, with no application code yet. A feature stays "Planned" until it is
implemented and verified by passing tests.

| Capability | Status |
| --- | --- |
| Payment transaction simulation | Planned |
| Duplicate transaction prevention | Planned |
| IoT device management | Planned |
| Refund processing | Planned |
| Financial reconciliation | Planned |
| Analytics dashboard | Planned |

## The problem

A vending sale spans two unreliable systems: a payment processor and a physical
machine. Connections drop, devices retry and products jam. VendFlow explores how
to charge once, capture only after a confirmed vend, and find records that disagree.

## Target architecture

This is the intended design. It will be implemented incrementally and may change.

```mermaid
flowchart LR
  Device[Simulated device] --> API[Express API]
  Web[React dashboard] --> API
  API --> DB[(PostgreSQL)]
  API --> Processor[Simulated processor]
  Settlement[Synthetic settlement file] --> API
```

## Planned design decisions

- **Integer cents** avoid floating-point money errors. The initial currency is
  CAD, with payments from 1 to 1,000,000 cents (CAD 0.01 to CAD 10,000.00).
- **Database-enforced idempotency** prevents duplicate charges under concurrency.
- **Authorize, vend, capture** avoids capturing payment for a failed vend.
- **An append-only ledger** keeps financial history auditable.
- **A modular monolith** keeps transactions simple and boundaries clear.

## Planned technology

Node.js 26 LTS, TypeScript, Express, React, PostgreSQL, Vitest, Docker and
GitHub Actions.

## Getting started

There is nothing to run yet. Setup instructions will be added with the
application scaffold.

## AI-native development

Claude Code is used under human direction:

- [CLAUDE.md](CLAUDE.md) defines the target architecture, business rules and
  quality bar.
- [.claude/settings.json](.claude/settings.json) restricts what the agent can do
  without approval.
- The repository owner approves plans and merges changes.

## Review policy

In a professional environment, changes to payments, refunds, authentication and
reconciliation would require senior engineering review before merge. This is a
solo project, and no such independent review has been performed.

## Security

Do not commit secrets or real personal or payment data. If you find a
vulnerability, do not include sensitive details in a public issue.

## License

[MIT](LICENSE)
