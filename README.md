# Dalgona Assistant

**Agenda** is a personal agent built around Dalgona, considered design, and
neurodivergent ergonomics. It helps people capture, plan, start, pause, return,
research and write while retaining control of their time and attention.

This repository contains **reviewable specifications and specification checks**.
The application, runtime policy extension, mobile clients and support content
are not implemented here. A requirement is a contract to satisfy, not evidence
that a feature already works.

## Philosophy

**AI should strengthen human agency and capability.** Agenda helps people pursue
their own purposes while preserving their authority over goals and assistance.
It must not be designed to erode human judgment or manufacture dependence.

Learning support is voluntary. Delegating work and keeping long-term assistive
support are valid choices. The product must remain open to correction and offer
a usable exit with the person's work. Read the [governing philosophy](PHILOSOPHY.md)
and its concrete requirements in the [product contract](docs/spec/product.md).

## Product

- Own everyday tasks, native calendars, goals and private work blocks.
- Replace the declared daily TODO/calendar workflows, including migration,
  supported recurring events and selected Google Calendar synchronization.
- Account for preparation, travel, transitions and protected recovery time.
- Offer **Mindful**: voluntary focus boundaries, easy stopping, resumption
  checkpoints, quiet rest and explicitly chosen grounding.
- Use Dalgona for bounded research, drafting and proposals. Keep ordinary
  editing, timekeeping and reminders usable without a model.

Autistic people, people with ADHD and people with trauma-related needs inform
co-design. No diagnosis is required. Support preferences remain individual;
the product does not assess a condition or claim clinical efficacy.

## Read the specification

Start with the [specification index](docs/README.md), then read:

| Question | Contract |
| --- | --- |
| What should the product do? | [Product](docs/spec/product.md) |
| Which component owns a decision? | [Architecture](docs/spec/architecture.md) |
| What can change, and under which preconditions? | [Domain](docs/spec/domain.md) and [protocol](docs/spec/protocol.md) |
| How do calendars and reminders recover? | [Calendar](docs/spec/calendar.md) and [notifications](docs/spec/notifications.md) |
| How does Mindful preserve choice? | [Mindful](docs/spec/mindful.md) and [design](docs/spec/design.md) |
| What reaches models, plugins or providers? | [Privacy](docs/spec/privacy.md), [plugins](docs/spec/plugins.md), [Dalgona integration](docs/spec/dalgona-integration.md) |
| What blocks a release? | [Verification](docs/verification.md) and [roadmap](docs/roadmap.md) |

The first deployment target is a personal Linux host and an Android companion.
The web client uses React, Vite and Park UI. Go owns canonical planning state;
a live focus session has one explicit device owner. Dalgona is reused through
a restricted protocol adapter after an upstream policy boundary is available.

## Check the contracts

Use Python 3.13 or later and [uv](https://docs.astral.sh/uv/):

```sh
uv sync --frozen
uv run python scripts/check_specs.py
```

The check validates document links, requirement traceability and declared JSON
Schema fixtures. It does not execute the proposed assistant, establish mobile
delivery reliability or certify accessibility or clinical effectiveness.

See [contribution rules](CONTRIBUTING.md), [evidence](docs/sources.md) and
[rights and attribution](NOTICE.md). Implementation starts from the gated work
packages in the roadmap; unavailable upstream capabilities remain explicit.
