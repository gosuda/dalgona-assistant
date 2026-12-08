# Architecture

Status: normative implementation contract; implementation and runtime evidence pending.

Agenda is one Go application with an authoritative local store, bounded workers,
and explicit adapters. A paired Android device owns a cache, pending local intent,
notification admission for assigned rules, and any focus session started there.
These are distinct forms of ownership.

## Ownership

**ARC-001** The Go host MUST own canonical tasks, native calendars, plans,
accepted memory, grants, and long-term preferences. A connected provider owns
its confirmed external event representation. Agenda MUST preserve confirmed,
pending, and conflicting state separately; an optimistic client edit is not
host acceptance or provider confirmation. See [domain](domain.md) and
[calendar](calendar.md).

| State or effect | Owner | Other components receive |
| --- | --- | --- |
| Canonical task, calendar, plan and grant | Go host | Revisioned projections and command receipts |
| Confirmed provider event | Provider; mirrored by its adapter | Source revision, freshness and pending change status |
| Offline task/event edit | Originating device until host admission | Durable intent with base revisions; no independent canonical write |
| Live focus session | Explicit starting device | Receipts and a synchronized host projection |
| Reminder admission | One assigned delivery device per rule | Acknowledged ownership, validity and delivery state |
| Agent turn and execution trace | Restricted Dalgona runtime | Validated output and bounded execution references |
| Plugin computation | Supervised plugin worker | A validated proposal; no authoritative state handle |

**ARC-002** A live focus session MUST have exactly one owner. Its first-party
device owner validates and durably accepts local focus commands, advances the
timer, and admits its cues. Synchronizing history MUST NOT restart a timer or
transfer task/calendar authority. Disconnected devices may own distinct sessions;
Agenda MUST NOT claim global session exclusivity. The state machine and expiry
contract are defined in [Mindful](mindful.md).

## Application boundaries

```mermaid
flowchart TD
    UI["Signed interface"] --> API["Validated commands"]
    Phone["Paired Android device"] --> API
    API --> Core["Go state owner"]
    Core --> Store["SQLite and outbox"]
    Core --> Proposal["Projection and proposal adapter"]
    Proposal --> Agent["Restricted Dalgona"]
    Store --> Effects["Bounded effect workers"]
    Effects --> Provider["Calendar provider"]
    Effects --> Device["Assigned reminder owner"]
    Plugin["Supervised plugin worker"] --> API
```

**ARC-003** All UI, connector, model-assisted and plugin-originated mutations
MUST enter the same owner-controlled command boundary. Before admission, the
owner authenticates the caller, derives authority, validates the versioned
schema and checks the relevant revisions and invariants. Caller-supplied actor
identity, diagnostic text, or a model's assertion of consent MUST NOT grant
authority. [Protocol](protocol.md) defines command envelopes, owner epochs,
idempotency, and typed errors.

**ARC-004** A successful local mutation MUST commit its aggregate changes,
minimal receipt and outbox intents in one owner-store transaction. A failed
precondition commits no aggregate changes or effect intents. An optional immutable
rejected receipt follows the protocol contract. External effects occur after the
owning transaction and have their own pending, confirmed, failed, conflicting or
uncertain outcome. Partial provider success MUST NOT become a claim of atomic
remote success or trigger replay of the entire plan. Receipt payload retention,
redaction and non-replay fences follow [protocol](protocol.md) and
[privacy](privacy.md); deletion MUST NOT reauthorize an old command.

**ARC-005** The model and executable extensions MUST consume admitted
projections and return proposals. They MUST NOT receive a database handle,
notification dispatcher, broad provider credential, or raw Dalgona connection.
The owner revalidates each proposed change against current state and authority
before acceptance. A proposal retains its input revisions, source freshness,
scope and explanation; source text never becomes executable authority.

### Package responsibilities

These are proposed package boundaries, not existing packages in this repository.

| Package | Decision it hides |
| --- | --- |
| `domain` | Aggregate state and invariants |
| `store` | SQLite transactions, revisions, receipts and outbox persistence |
| `planning` | Bounded deterministic placement and repair |
| `calendar` | Civil time, recurrence, exceptions and source authority |
| `schedule` | Derived commitments and linked private blocks |
| `notify` | Rule materialization, ownership and effect admission |
| `focus` | Device-owned elapsed-time state and finite cue identities |
| `support` | Reviewed content selection and player state |
| `integrations/dalgona` | Runtime negotiation and projection/proposal conversion |
| `integrations/googlecalendar` | Provider versions, synchronization and reconciliation |
| `api` | Authentication, schema validation and command routing |
| `plugins` | Later supervised execution and scoped proposal admission |

**ARC-006** Domain and deterministic planning code MUST NOT depend on UI,
Dalgona, provider SDKs or plugin runtimes. Use typed Go errors, context-bearing
operations and narrow interfaces at real substitution boundaries, including
clocks, delivery and model execution. Keep state transitions deterministic from
explicit inputs. Do not introduce pass-through service layers or a distributed
event bus to mediate local calls.

## Availability and trust

**ARC-007** Model failure, missing credentials, incompatible runtime versions
or exhausted model budget MUST disable only affected agent work. Manual host
editing, deterministic planning and accepted reminder policies remain usable.
Offline devices retain supported local capture/edit intent, owner-local focus,
quiet/stop controls and cached support. An unavailable Go host does not turn a
cached phone projection into canonical task/calendar state.

**ARC-008** External work MUST use bounded queues, worker counts, input/output
limits, deadlines and cancellation. Model calls, provider requests and plugin
compilation MUST NOT run on the reminder-admission path or hold a canonical
store transaction open. Queue saturation returns a typed busy/limit outcome;
it MUST NOT create unbounded goroutines or silently discard accepted intent.

**ARC-009** The web client MUST be a signed static React, Vite and Park UI
bundle, with strict TypeScript, explicit unions, Effect and Valibot at wire
boundaries. The Android shell exposes only a narrow first-party cache, action,
focus and notification bridge. The bridge MUST authenticate its caller and
validate messages; remote navigation, embedded untrusted content and plugins
MUST NOT inherit bridge access. [Design](design.md) owns the interface contract.
The frontend decision and inspected support evidence are recorded in
[upstream sources](../sources-upstream.md#frontend-and-execution-runtime).

**ARC-010** Paired clients MUST use authenticated transport to the application
API. The initial deployment uses a personal Linux host and a private-network
paired Android connection; a relay is a later separate contract. The application
MUST NOT expose the raw Dalgona socket or an unauthenticated control endpoint.
Connection loss leaves unacknowledged remote commands pending. Local quiet and
stop remain available on the device that can actually enforce them.

**ARC-011** Canonical personal data MUST use the storage, key and deletion
contract in [privacy](privacy.md). Store migrations require a tested recovery
path; incompatible schema rollback MUST fail explicitly. Restore MUST follow
the owner-epoch contract before accepting queued commands or effects. Runtime
homes, provider mirrors and plugin state MUST NOT become alternate authoritative
stores for tasks or personal memory.

## Acceptance cases

All cases below are required future runtime checks. None has run for this
documentation publication.

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| `ARC-A01` | `ARC-001`, `ARC-004` | Accept a local event move; lose the provider response after one of two writes | Local acceptance and each external outcome remain distinct; no whole-plan replay |
| `ARC-A02` | `ARC-002` | Start distinct sessions offline on two devices, stop one, then synchronize stale projections | One owner per session; no restarted timer, invented global exclusivity or calendar mutation |
| `ARC-A03` | `ARC-003`, `ARC-005` | Forged actor/grant fields, stale model proposal and direct plugin mutation attempt | Owner rejects invalid authority or revisions before state or effects change |
| `ARC-A04` | `ARC-006`, `ARC-007` | Disable the model and provider adapters; run deterministic fixtures and supported offline actions | Core transitions do not depend on adapters; offline intent remains visibly provisional |
| `ARC-A05` | `ARC-008` | Saturate model/plugin queues and block an external request while a reminder becomes due | Bounded resources and cancellation; reminder admission does not wait on that work |
| `ARC-A06` | `ARC-009`, `ARC-010` | Remote page requests native bridge access; unpaired client sends commands; paired connection drops | Access denied; no raw runtime access; unacknowledged changes remain pending |
| `ARC-A07` | `ARC-004`, `ARC-011` | Delete sensitive receipt payload, compact under the epoch contract, then restore an old backup/queue | Redacted prior outcome or expired identity; no replay and no silent incompatible migration |
