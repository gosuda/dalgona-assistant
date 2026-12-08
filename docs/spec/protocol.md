# Commands, receipts, and compatibility

Status: normative implementation contract. This document defines proposed Agenda
operations, not existing Dalgona APIs or an implemented Agenda service.

Read with [domain](domain.md), [calendar](calendar.md),
[notifications](notifications.md), [Mindful](mindful.md), and [privacy](privacy.md).

## Machine-readable scope

**API-001** The checked-in [command schema](../../spec/command.schema.json) and
[fixture manifest](../../spec/fixtures/cases.json) MUST describe only their actual
coverage: `task.create`, `task.complete`, `focus.start`, and `focus.stop`.
Structural validation MUST remain separate from domain acceptance. A fixture's
`expected_schema` is a schema assertion; `expected_domain` records a required
future owner behavior and MUST NOT be reported as an executed runtime test.

Other operations in this document are typed normative contracts. They MUST NOT
be advertised as machine-validated, callable, or implemented until their schemas,
owner handlers, compatibility cases, and runtime evidence are added. The schema
is a specification proof, not a generic unrestricted `payload` dispatch gateway.

## Command envelope

**API-002** Version 1 commands MUST use exactly this envelope. Unknown fields,
including caller-supplied actor, grant, policy, owner epoch, or authority, MUST be
rejected rather than ignored.

```json
{
  "schema_version": "1",
  "command_id": "a47f2f35-9a36-4b8b-9db7-b3b994dca417",
  "idempotency_key": "55980e9f-9bea-431b-88f3-a6864ec84757",
  "operation": "task.create",
  "target": {
    "kind": "task",
    "id": "91c0ea25-5e27-482d-8b3e-654972597a60"
  },
  "precondition": { "kind": "absent" },
  "payload": { "title": "Prepare the project outline" }
}
```

| Field | Type and meaning |
| --- | --- |
| `schema_version` | Exact string `1` for this contract |
| `command_id` | UUID identifying this submitted request for correlation |
| `idempotency_key` | UUID identifying one logical command within its authenticated owner scope |
| `operation` | Exact allowlisted operation name supported by the negotiated contract |
| `target` | Closed object with aggregate `kind` and UUID `id` |
| `precondition` | Exactly `{kind: absent}` or `{kind: revision, revision: integer}` |
| `payload` | Closed operation-specific object; no arbitrary executable content |

`revision` is in `0..9007199254740991`. UUIDs are parsed as identifiers and emitted
in canonical lowercase form. Provider identifiers and revisions are opaque strings
inside explicitly defined provider contracts, not replacements for native UUIDs.
All schema-required nested objects are closed. A transport retry may use a new
`command_id` but MUST preserve the logical key and semantic command content.

**API-003** The owner MUST calculate the request digest after strict typed decode.
Construct an object containing exactly `schema_version`, `operation`, `target`,
`precondition`, and `payload`, with native UUIDs in canonical lowercase. Do not
include `command_id` or `idempotency_key`. Serialize using
[RFC 8785 JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785),
preserving strings and array order; reject duplicate keys, invalid Unicode, and
numbers outside the permitted typed ranges. Do not trim, normalize, or reorder
user text or cue arrays to make an invalid command appear valid.

The stored digest MUST be `HMAC-SHA-256(epoch_key, canonical_bytes)`, with an
owner-store-epoch secret held outside public records. A keyed digest avoids a
public low-entropy title fingerprint. Digest equality MUST be checked in the same
authenticated scope as the idempotency key. Missing epoch keys MUST fail closed;
changing a key MUST NOT make old commands executable as new commands.

## Authentication and owner dispatch

**API-004** The trusted transport MUST attach principal identity, paired-device
identity when applicable, original command-lease/store epoch, and current authority.
The command body MUST NOT assert those values. Authorization MUST validate the
operation, target resource, fields, purpose and any expiry against current known
grants. A provider operation also needs provider permission. Model text cannot
satisfy these checks.

Offline commands MUST remain bound to the execution epoch under which they were
created. Re-pairing or renewing a connection MUST NOT silently re-sign an old
queue as new-epoch work. A historical focus receipt is a history-ingestion record,
not a fresh command. Local owner stop/quiet/restrictive actions remain available
after the permission to start or extend work expires; they cannot expand scope.

**API-005** The owner MUST process a command in this order:

1. Bound and strictly decode the envelope; resolve a supported operation/owner.
2. Authenticate the original execution scope and authorize receipt visibility.
3. Look up `(principal_scope, owner_store_epoch, idempotency_key)`.
4. If a receipt/fence exists, compare the canonical digest and return the recorded
   outcome or erased-body marker. Do not re-evaluate it as a new mutation.
5. For a new key, authorize the requested mutation, check current revisions and
   domain preconditions, and serialize owner mutation/receipt creation.
6. Commit the result, audit reference, and required outbox intent atomically.

A different digest under an existing logical key is `idempotency_conflict`. The
check MUST precede a new revision check: an earlier success may already have
advanced the revision. Two simultaneous submissions of one key MUST converge on
one outcome through a store uniqueness constraint and serialized commit.

## Commit and receipt semantics

**API-006** An owning command receipt MUST record receipt ID, original command ID,
logical key, epoch/principal scope, keyed digest, operation/target, terminal local
outcome, committed revision when applicable, owner commit time, and effect IDs.
Sensitive result bodies MUST be encrypted separately. The receipt and all domain
changes/outbox rows MUST commit together.

`committed` means a local owner transition or an explicitly declared harmless
no-op was accepted. It does not mean a provider write or device installation
completed. Domain refusals reached under an admitted key, such as stale revision,
MAY be stored as immutable `rejected` receipts; if stored, retries MUST return that
same refusal and a corrected action needs a new key. Decode/authentication failure
and storage failure before a receipt exists MUST NOT claim a durable outcome.

**API-007** A lost reply MUST lead to receipt lookup or retry of the same logical
key and digest. Clients MUST NOT generate another key simply because a timeout
occurred. Receipt lookup itself MUST authenticate and authorize the target scope.
An absence response from an unavailable or retired owner MUST NOT be treated as
proof that no earlier effect occurred.

An immutable command receipt reports the initiating local result. A separate
effect/status read reports current external progress. Replaying a receipt MUST
never execute its outbox rows again. A fresh key is appropriate only for a fresh
user decision, an explicitly resolved conflict, or a corrected rejected command.

**API-008** Sensitive full-result bodies MUST have a default 30-day retention
limit, with earlier deletion under the privacy contract. Expiration/deletion of
the body MUST preserve a minimal replay fence: authenticated scope/epoch, logical
key, keyed digest, target identity, terminal outcome, and effect references needed
for recovery. Return `receipt_body_erased` with the permitted minimal outcome;
never re-execute because the body is gone.

Random UUID keys carry no trustworthy creation time. Therefore minimal replay
fences MUST remain for the active owner-store epoch until all stale commands,
device leases, source generations and restore paths for that epoch are closed.
There is no unconditional short TTL for those fences. To remove the fences, retire
the epoch, revoke its leases, fence old queues/backups, and use a new epoch for new
work. Re-pairing MUST quarantine old queues pending a new user decision; it MUST
NOT upgrade them automatically. Erasing an epoch key MUST not reactivate the epoch.
Restore MUST preserve retired-epoch knowledge and quarantine old effects.

## Reply and error contracts

**API-009** Replies MUST be a closed tagged union with `schema_version`, the
current request's `command_id`, and exactly one outcome form. These reply forms are
normative and are not covered by the current command-only schema proof.

| `outcome` | Required data | Meaning |
| --- | --- | --- |
| `committed` | Owning receipt ID, original command ID, target, committed revision, owner time, effect IDs, replay flag | Durable owner acceptance |
| `rejected` | Typed error; optional owning rejected-receipt ID | No transition for this command |
| `pending_owner` | Forwarding ticket, immutable target owner, current last-known status | Forwarding persisted; owner has not acknowledged |
| `uncertain` | Logical key/status-query handle, typed reason | The caller cannot yet establish the owner outcome |
| `receipt_body_erased` | Minimal authorized receipt metadata, terminal local outcome | Previous outcome remains fenced; payload unavailable |

The reply MUST NOT include an actor/grant token that the caller can replay to
enlarge authority. External state uses the calendar/notification state machines;
`committed` MUST NOT be renamed `delivered` or `synced` without their evidence.

**API-010** Errors MUST use a stable code and an operation-specific closed detail
type. Human-readable text is explanatory, not a machine dispatch field. Error
details MUST be redacted to the caller's read scope.

| Code | Meaning | Allowed next action |
| --- | --- | --- |
| `invalid_envelope`, `unsupported_version`, `unsupported_operation` | Invalid or unsupported wire input | Correct input/negotiate; no execution claim |
| `invalid_input`, `invalid_local_time`, `resource_limit` | Typed or bounded semantic refusal | New corrected command |
| `unauthenticated`, `authority_denied`, `epoch_retired` | Execution scope unavailable or disallowed | Reauthenticate or explicitly reauthorize new work |
| `not_found`, `already_exists`, `state_conflict`, `revision_exhausted` | Owner identity/state refusal | Inspect current authorized state; no blind retry |
| `revision_conflict`, `source_stale`, `coverage_incomplete` | Proposal/input no longer valid or incomplete | Refresh and make a new decision |
| `idempotency_conflict` | Key reused for different semantic content | Recover original intent; never overwrite its receipt |
| `storage_unavailable`, `owner_unavailable`, `dependency_unavailable` | Temporary dependency failure | Query/retry same key; bound backoff |
| `provider_conflict`, `provider_denied` | Provider precondition or permission failure | Retain desired edit; resolve against current source |
| `external_outcome_unknown` | External attempt lacks a definitive outcome | Reconcile same effect identity; no blind resend |

A read of another person's resource MAY return `not_found` instead of disclosing
its existence. Clients MUST NOT infer authority from a different error string.

**API-011** A non-owning host/device MAY durably forward a command only to its
recorded owner, preserving key, digest, precondition and original epoch. Its
forwarding receipt MUST remain distinct from an owning receipt. A remote focus
stop or quiet change remains pending until the owner acknowledges it; forwarding
MUST NOT start a replacement timer or claim immediate control of an offline device.

The first-party local control path MUST commit an idempotent restrictive
suppression fence for the exact session before reconciling its aggregate state,
without waiting for host synchronization. Suppression admission is serialized
with cue admission and remains effective if a revisioned `focus.stop` fails with
`revision_conflict`. The local bridge then reads current owner state and issues a
fresh correctly scoped expected-revision command. Another conflict MUST retain
suppression and a visible pending reconciliation; it MUST NOT silently retarget a
different session. The general command precondition contract remains unchanged.

## Operation vocabulary

**API-012** Implemented operations MUST use a closed payload record and a single
declared owner. The table specifies the additional operation shapes to formalize;
it does not extend the current four-operation JSON Schema. An implementation MUST
publish their full schemas before admission. Optional fields are absent rather
than inferred; clear/unset is an explicit tagged change.

| Operation | Target / precondition | Required typed payload and effect |
| --- | --- | --- |
| `task.update` | task / revision | Nonempty list of distinct typed field changes; state transitions remain named operations |
| `task.start`, `task.pause`, `task.drop`, `task.restore` | task / revision | Empty object; transitions from domain table |
| `task.archive` | task / revision | `{archived: boolean}`; visibility only |
| `task.instance.skip` | task occurrence / revision | Empty object; apply series missed/next-instance contract |
| `event.create` | event / absent | `calendar_id`, `title`, typed `interval`, availability, visibility; optional supported location/description/recurrence/audience |
| `event.update` | event/binding / revision | Distinct typed changes, explicit recurrence scope, recorded provider base when connected |
| `event.cancel` | event/binding / revision | Explicit recurrence scope and audience/notification policy |
| `event.respond` | event binding / revision | Response enum `accepted`, `declined`, or `tentative`; caller's attendee identity is host-bound |
| `event.hide` | local event projection / revision | `{hidden: boolean}`; no provider deletion |
| `block.move` | time block / revision | Typed new interval; optional accepted linked-block proposal reference |
| `series.edit` | event/task series / revision | Scope enum with original instance key where needed, typed changes, exception treatment |
| `plan.propose` | proposal / absent | Bounded horizon, selected object references, declared constraints and source coverage |
| `plan.accept` | plan / revision | Stored proposal ID and expected local/source revisions; owner checks the proposal's complete dependency set |
| `reminder.set` | reminder rule / absent or revision | Closed rule spec: source, timing, owner/channel, late policy, finite repetition, quiet exceptions |
| `reminder.snooze` | delivery occurrence / revision | Typed next instant or bounded relative duration; no source-time edit |
| `reminder.cancel` | rule/occurrence / revision | Explicit cancellation scope |
| `quiet.set` | quiet policy / revision | Scope `focus`, `optional`, or `all`; end instant or explicit until-resumed tag |
| `focus.pause`, `focus.resume` | focus session / revision | Empty object; owner-clock transition |
| `focus.extend` | focus session / revision | New chosen duration boundary and finite new cue offsets; terminal cue identities remain terminal |
| `mindful.dismiss` | cue / revision | Empty object; no diagnosis or escalation |
| `support.start` | device support session / absent | Pinned content ID/version and chosen modality under current exclusions |
| `support.stop` | device support session / revision | Empty object; stop output, no automatic focus resume |
| `schedule.import_preview` | import preview / absent | Admitted source-bytes handle, stable import-source ID and typed mapping |
| `schedule.import_commit` | import batch / absent | Stored preview ID/digest and explicit conflict choices; no implicit publication |
| `schedule.export` | export job / absent | Format enum, selected records and authorized disclosure scope |
| `artifact.create`, `artifact.update` | artifact / absent or revision | Typed kind/body/source references; no external publication |
| `routine.enable` | routine / revision | Pinned workflow version, trigger, existing grant scope, budgets and result destination |

`TypedFieldChange` is a closed tagged union of `set` with a named field's exact
value type and `clear` for a field that permits absence. A field MUST appear at
most once. `RecurrenceScope` is `single`, `instance`, `following`, or `series`;
instance/following require the original recurrence key. Arbitrary JSON Patch,
SQL, executable strings, or guessed provider-field bags are not command types.
Calendar interval, source and rule records use the calendar contract; notification
and focus records use their respective contracts. A response never grants a
capability merely by including a tool or operation name.

## Compatibility and input limits

**API-013** Negotiation MUST enumerate supported schema versions and exact
operation contracts. A client MUST NOT infer support from a version number alone
or call an unsupported operation and rely on fallback. Unknown command fields and
required enum values fail closed. An additive optional field can be compatible
only for clients that negotiated its contract; the old closed schema remains
valid for old messages. Authority changes require authorization independently
of wire compatibility. Package, wire, policy, provider, and state-schema versions
MUST remain distinct.

**API-014** Mutation envelopes MUST be limited to 64 KiB of UTF-8 input and a
maximum nesting depth of 32 before general parsing. Source files, media, and large
imports MUST use a separately bounded admitted-byte handle, not inline arbitrary
paths or an oversized command. Reject duplicate keys and invalid Unicode before
canonicalization. No input may exceed a typed integer range or be rounded into an
allowed revision. Timestamps use explicit typed calendar values; implicit server
locale/timezone conversion is forbidden.

Owner precondition checks are semantic checks even when the envelope passes the
schema. Expected-absent MUST reject tombstoned IDs. Expected-revision MUST compare
the current owning aggregate, not a device cache. Multi-object commands MUST check
the full server-recorded dependency set, including dependencies omitted by an
untrusted caller.

## Four-operation proof semantics

**API-015** The four proof operations MUST obey these owner pre/postconditions.
The schema proves only its own structural restrictions; authorization, revisions,
timing, and side effects below remain runtime requirements.

| Operation | Structural payload | Additional preconditions | Postconditions |
| --- | --- | --- | --- |
| `task.create` | Exactly `{title}`; 1..1000 Unicode scalar values, including one outside the schema's explicit Unicode `White_Space` set | Current create authority; ID absent including no tombstone | Host creates `inbox` task at revision 0 and one receipt; no model or reminder |
| `task.complete` | Exactly `{}` | Current target revision; task nonterminal | Task becomes `done`; completion and any unique next recurring instance commit together |
| `focus.start` | Exactly `{duration_seconds, cue_offsets_seconds}`; duration 1..86400; at most 16 unique integer offsets 1..86400 | Offsets strictly increasing and no larger than duration; no active session on this start device; locally accepted finite policy | Start device creates one running session at revision 0, clock anchors and stable finite cues; host receives only later history |
| `focus.stop` | Exactly `{}` | Same session owner; current revision; authenticated local restrictive control remains allowed after start permission expires | Owner prevents subsequent cue admission and stops its timer; one receipt; no task/calendar edit |

A direct local stop also installs the separate restrictive fence required by
`API-011` and `NOT-008`. A stale revision still rejects the aggregate command;
it MUST NOT undo or defer that local fence. The UI reports cues stopped locally
and session-state reconciliation pending until the owning revisioned command
commits. Receipt and suppression identities MUST remain separate so replaying a
rejected aggregate command cannot reactivate a cue.

An empty cue array means no check-ins. `duration_seconds` is a chosen planning
boundary, not forced human interruption or policy expiry. Reaching it MUST NOT
implicitly add a cue, pause the timer, or move a meeting. Policy validity is a
separate owner-attached boundary. A cue exactly at the chosen duration is valid
only if its separately accepted policy/expiry permits admission then. A new
correctly-scoped stop against an already stopped/expired session MAY commit an
explicit no-op receipt without advancing the session revision or reviving it.

For example, offsets `[20, 10]` and duration `30` with offset `[40]` can satisfy
the proof schema's scalar/uniqueness constraints while violating the domain
contract. The fixture manifest MUST label these domain refusals without claiming
an owner was run.

**API-016** Support, focus, and reminder stop controls MUST not depend on a
model, external provider, or host round trip when the control is invoked on the
owner device. A rejected unrelated task/event mutation MUST not undo a restrictive
control. A remote restrictive request MUST preserve its pending status until
acknowledged; remote validity expiry alone is not evidence that the request was
received or the timer stopped.

## Acceptance cases

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| API-A01 | `API-001`, `API-002`, `API-015` | Validate four-operation fixtures, including schema-valid bad cue order | Structural results are reported separately; semantic expectations remain not-run |
| API-A02 | `API-003`, `API-005` | Reordered JSON keys and canonical UUID spelling; same key with changed title | Same semantic digest replays; changed content conflicts; user text is preserved |
| API-A03 | `API-004`, `API-011` | Forged actor fields, old epoch after re-pair, remote focus stop while offline | Body authority rejected; stale queue fenced; remote stop remains pending |
| API-A04 | `API-005`, `API-006`, `API-007` | Concurrent duplicate command and crash after commit before reply | One owning outcome; retry returns receipt despite advanced revision; no repeated effect |
| API-A05 | `API-008`, `API-009` | Erase result body, retry old command, restore retired-epoch backup | Minimal outcome remains fenced; no body recreation or effect replay |
| API-A06 | `API-009`, `API-010` | Provider timeout follows local event-edit acceptance | Local committed receipt and unknown external outcome remain separate |
| API-A07 | `API-012`, `API-013`, `API-014` | Unsupported operation, unknown field, huge envelope, omitted dependency | Refusal before mutation; no unrestricted payload fallback |
| API-A08 | `API-011`, `API-015`, `API-016` | Local stop races session update while host/model unavailable; aggregate stop has stale revision | Local suppression commits immediately; aggregate mutation rejects stale revision and reconciles later without removing suppression, retargeting, or task/calendar edit |
