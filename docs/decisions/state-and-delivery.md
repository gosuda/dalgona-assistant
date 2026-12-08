# State ownership and delivery

Status: accepted design decision for the specification. No application runtime or
provider integration is implemented by this repository.

## Decision

Agenda uses one owner per aggregate, local transactions for that owner's changes,
and explicit acknowledgement boundaries for external effects. A chat transcript
and a model response are proposals or evidence of a request; neither is the domain
store. The normative contracts are [domain](../spec/domain.md),
[protocol](../spec/protocol.md), [calendar](../spec/calendar.md),
[notifications](../spec/notifications.md), [Mindful](../spec/mindful.md), and
[privacy](../spec/privacy.md).

| State | Authoritative owner | Consequence |
| --- | --- | --- |
| Native tasks, goals, plans, events, private blocks | Go host domain store | Device edits remain pending until owner acceptance |
| Connected calendar event and sharing permissions | Calendar provider | Confirmed source state stays distinct from desired edits |
| Desired provider edit and its receipt | Go host domain store | Local acceptance cannot stand in for provider confirmation |
| Live focus and voluntary support session | Explicit start device | Host synchronization carries projections and permitted history, never a second timer |
| Reminder definition and configured delivery owner | Go host domain store | A finite device bundle grants only its specified delivery scope |
| Cue admission and immediately restrictive local controls | Assigned delivery device | Local stop works offline; another device cannot claim immediate remote cancellation |

This separation follows decisions that change independently: planning, provider
synchronization, device clocks, and notification transports. Each boundary exposes
a typed command, receipt, or projection rather than sharing mutable tables across
owners. The normative ownership map is `DOM-001`.

## Local transaction boundary

Use an embedded transactional store for the authoritative Go domain state and a
durable local store for the start device's owned session state. The initial host
implementation uses SQLite as specified by the architecture. The specification
does not require distributed consensus, a general event-sourcing framework, or a
second durable event log that competes with the owning state.

The domain mutation, revision increment, command receipt, canonical request digest,
audit reference, and necessary outbox intents share one transaction (`DOM-010`).
Expected revisions are checked inside that transaction. Provider requests, model
calls, push submission, and operating-system registration occur after durable
intent exists. A local plan can commit atomically while its provider effects later
have partial outcomes (`DOM-009`, `CAL-013`).

User-facing status follows the actual acknowledgement boundary: saved on a device,
accepted by its owner, installed on a delivery device, and confirmed by a provider.
These facts apply independently; they do not form a universal four-step progress
bar (`DOM-011`).

## Replay protection and deletion

One idempotency key identifies one semantic command in its authenticated owner and
store-epoch scope. Native UUIDs are normalized as identifiers; user strings and
array order are preserved. The owner stores an HMAC-SHA-256 digest of the defined
canonical request to detect key reuse without exposing a public fingerprint of a
low-entropy title (`API-003`). A transport retry can change correlation identity
but cannot change its logical command identity.

Receipt lookup precedes new-command revision checks. A successful retry can
therefore return its original receipt even when that operation already advanced
the aggregate revision (`API-005`). A lost reply does not authorize another effect.

Sensitive receipt bodies are encrypted and subject to the privacy retention and
deletion contract. Minimal replay and erasure fences are a separate data class.
They remain while their active epoch can admit stale commands, offline sources, or
restored state; an arbitrary short expiry cannot safely replace this boundary.
Retiring an epoch closes those admission paths. Restoring a backup cannot revive a
retired epoch, old lease, canceled cue, or queued external effect (`API-008`,
`DOM-014`). A receipt whose body was erased reports that outcome without rebuilding
the private content.

## Delivery admission and uncertainty

The delivery owner serializes cue admission with known suppression, quiet policy,
expiry, source revisions, and ownership checks. Admission is the explicit point
after which an external attempt can already be in flight. A cancellation committed
before admission prevents that attempt. A later cancellation prevents subsequent
admissions and does not claim to retract an already submitted notification
(`NOT-006`).

A claim is not admission. Recovery can retry work that demonstrably never reached
admission. After an external side effect may have occurred, recovery either uses
the same supported idempotency identity, obtains positive outcome evidence, or
records an unknown result. It does not blindly resend a non-idempotent effect
(`NOT-007`, `CAL-011`). Neither provider acceptance nor push acceptance proves that
a person saw a notification.

A direct local focus stop has a deliberately narrower authority than an aggregate
edit: it immediately installs a durable restrictive suppression fence for that
session. If a concurrent edit makes the revisioned `focus.stop` command stale, the
fence remains effective while the bridge reconciles the aggregate state using a
fresh expected revision. This does not waive revision checks on general commands
(`API-011`, `API-015`, `NOT-008`).

## Offline ownership

Each reminder rule or focus session has one delivery owner. A finite schedule
bundle supplies explicit ownership, validity, source state, stable occurrence
identities, and bounded policy. Installation is reported only after the local
notification mechanism acknowledges registration. Handoff needs acknowledged
cancellation or enforceable expiry of the former owner; connectivity loss alone
does not grant a second device authority (`NOT-011`, `NOT-012`).

Focus duration uses the start device's suspend-inclusive elapsed clock. Wall-clock
changes do not redefine elapsed time. Uncertain reboot continuity becomes an
explicit interrupted state, not a claim of measured activity or a burst of missed
cues. The chosen planning boundary is distinct from policy expiry and does not
force the person's work to stop. The detailed contract remains in Mindful.

## Alternatives rejected

| Alternative | Reason for rejection |
| --- | --- |
| Chat or model memory as task and calendar authority | It cannot provide revisioned owner transactions or reliable replay recovery |
| Model generation on every due-notification path | Model availability and latency would become delivery dependencies |
| Last-write-wins merge for provider events | It can overwrite organizer changes and conceal conflicting intent |
| Every device as an independent native aggregate writer | It adds a distributed conflict model before the first replacement workflow is established |
| Silent delivery failover during disconnection | An offline former owner may still hold valid delivery authority |
| Whole-plan replay after partial provider failure | It can repeat already completed external effects |
| Short-lived idempotency records with indefinitely valid offline queues | It can turn a stale retry into a new mutation or delivery |

## Costs and validation

Users can encounter pending edits, incomplete installation, stale source coverage,
or unknown external outcomes. The product must explain those states and preserve
the user's intent. Connected-provider updates cannot be made globally atomic.
Offline devices cannot immediately know about remote revocations. Provider-owned
or unrelated calendar applications can still deliver their own notifications.
These limits are part of the interface rather than hidden recovery behavior.

Validation must exercise transaction crash points, duplicate requests, stale
revisions, expired epochs, partial provider writes, admission/cancellation races,
offline ownership handoff, and backup restoration. The acceptance cases in the
linked normative documents define expected results. The repository's schema and
traceability checks establish specification consistency only; runtime cases remain
unexecuted until the corresponding implementation exists.
