# Specification index

Status: proposed implementation contracts. Publication date: 2026-12-09.
Application implementation and runtime acceptance evidence remain pending.

## Authority and reading order

The [governing philosophy](../PHILOSOPHY.md) defines human augmentation as the
product's purpose. Its enforceable behavior and evidence limits are stated in
the product and design contracts below.

`spec/` contains normative behavior. A bold requirement identifier defines one
requirement; code-form identifiers are references. A requirement's owner,
preconditions, outcomes and acceptance cases govern implementation. Decisions
record reasons. Sources establish current evidence. The roadmap is sequencing,
not a promise of an implementation date.

Resolve a contradiction by correcting the affected contracts together; do not
silently choose the easiest document. Machine schemas validate only their stated
structural scope. They cannot grant authority or establish domain invariants.

| Document | Requirement prefix | Responsibility |
| --- | --- | --- |
| [Product](spec/product.md) | PROD | Outcomes, scope and replacement claim |
| [Architecture](spec/architecture.md) | ARC | Ownership, boundaries and failure isolation |
| [Domain](spec/domain.md) | DOM | Entities, state and local transactions |
| [Protocol](spec/protocol.md) | API | Commands, retries, versions and typed errors |
| [Calendar](spec/calendar.md) | CAL | Time, recurrence, provider authority and migration |
| [Notifications](spec/notifications.md) | NOT | Consent, delivery admission and devices |
| [Mindful](spec/mindful.md) | MND | Focus sessions, chosen boundaries and support |
| [Design](spec/design.md) | UX | Interaction, presentation and accessibility |
| [Privacy](spec/privacy.md) | PRV | Disclosure, retention, export and deletion |
| [Dalgona integration](spec/dalgona-integration.md) | DAL | Required runtime boundary and reuse |
| [Plugins](spec/plugins.md) | PLG | Extension contracts, grants and containment |

## Decisions and evidence

- [Human scheduling](decisions/human-scheduling.md)
- [State and delivery](decisions/state-and-delivery.md)
- [Runtime and extensions](decisions/runtime-and-extensions.md)
- [Primary sources](sources.md) and [upstream audit](sources-upstream.md)
- [Release verification](verification.md)
- [Implementation roadmap](roadmap.md)

## Machine-readable scope

The [command schema](../spec/command.schema.json) and its
[fixtures](../spec/fixtures/cases.json) demonstrate four bounded operations:
task creation/completion and focus start/stop. The protocol documents additional
operations; they are not falsely presented as schema-covered. The
[requirement register](../spec/requirements.json) maps every defined requirement
to proposed acceptance cases. The roadmap defines the release gates.

Specification validation can pass while every runtime acceptance case remains
pending. Runtime evidence must identify the implementation revision, platform,
test procedure, observed result and limitations before a gate is passed.
