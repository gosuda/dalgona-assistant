# Domain state and local transactions

Status: normative implementation contract; application behavior is not implemented
or runtime-tested in this repository. MUST and MUST NOT identify required behavior.

Read with [protocol](protocol.md), [calendar](calendar.md),
[notifications](notifications.md), [Mindful](mindful.md), and [privacy](privacy.md).
The [state and delivery decision](../decisions/state-and-delivery.md) explains the
ownership choice.

## Ownership and identity

**DOM-001** Each aggregate MUST have one declared owner. The following table is
the authority map; a replica or model output MUST NOT become an additional owner.

| State | Owner | Other copies |
| --- | --- | --- |
| Native task, task series, goal, plan, native calendar event, private block | Go host's local domain store | Device caches and pending local intent |
| Confirmed connected event and organizer/attendee permissions | Connected provider | Host projection with source revision and freshness |
| Desired connected-event edit and its command receipt | Go host | Device presentation of pending intent |
| Live focus session and its cue-admission state | Explicit start device | Host projection and synchronized receipt history |
| Live voluntary support session and player controls | Explicit start device | Only consented host history |
| Reminder rule and configured ownership | Go host | Finite accepted schedule bundles |
| Notification admission and local suppression | Assigned delivery device | Host delivery-status projection |
| Personal preferences and grants | Go host | Versioned, finite device snapshots; immediate local restrictive controls |

A device's local focus or notification authority MUST NOT authorize task, native
calendar, or provider mutations. A provider projection MUST identify its account,
calendar, object, and source revision. Long-term host preferences and locally
effective quiet/stop actions have different acknowledgement boundaries.

**DOM-002** Native aggregate IDs MUST be UUIDs and MUST never be reused within an
owner-store epoch, including after deletion. Provider IDs remain opaque and scoped
to their exact provider/account/calendar tuple. A display title, UTC start time,
list position, or model-generated label MUST NOT serve as identity.

Creation with an expected-absent precondition establishes revision `0`. Each
successful state-changing command advances the owner's revision by one. Revisions
are integers in `0..9007199254740991`; an exhausted revision is an explicit
`revision_exhausted` error, never a wrap or reset. A deletion tombstone counts as
present when checking expected-absent. Owner-store epochs, delivery-owner epochs,
device boot IDs, aggregate revisions, and provider revisions are distinct values.

## Entity contracts

The fields below are semantic requirements, not a claim that a corresponding
machine schema or database already exists. Text fields remain private unless an
explicit disclosure operation selects them.

| Entity | Required data | Optional or conditional data |
| --- | --- | --- |
| Task | ID, revision, title, state, creation receipt | Next action, notes, checklist, deadline, duration range, context, project, dependencies, archive marker |
| Task series | ID, revision, cadence kind, anchor, missed-instance policy | End condition, instance overrides |
| Task occurrence | ID, series ID, original occurrence key, state | Completion receipt, skip reason chosen by user |
| Goal | ID, revision, desired outcome, state | Evidence of enough, horizon, review date, direction |
| Project | ID, revision, outcome | Goal, task references |
| Plan | ID, revision, bounded horizon, selected references | Assumptions, pinned items, frozen interval |
| Time block | ID, revision, interval, flexibility | Task occurrence, pin, linked preparation/travel/transition/recovery role |
| Commitment | Source reference and revision, interval, planning treatment | Source freshness, unresolved-conflict marker |
| Proposal | ID, target revisions, source snapshots, proposed delta, explanation | Model run, algorithm version, disclosure receipt |
| Checkpoint | ID, revision, task/artifact reference, accepted resumption text | Originating proposal |
| Capacity declaration | ID, revision, scope, expiry | Stated available time and separate load preferences |

**DOM-003** Task creation MUST accept a title without requiring a project, goal,
duration estimate, classification, calendar, or model call. The original capture
MUST survive failed interpretation. A task title MUST contain 1..1000 Unicode
scalar values, including at least one value outside the Unicode `White_Space`
property. The explicit property code-point set is fixed by the versioned command
schema; language-runtime whitespace predicates MUST NOT replace it. The owner MUST
reject invalid input rather than silently replacing it with a generated title.

Task state is one of `inbox`, `ready`, `active`, `paused`, `blocked`, `done`, or
`dropped`. Archive visibility is separate from state. A deadline is either absent,
a calendar date, or a typed timed value from the calendar contract; a date MUST NOT
silently acquire a 23:59 deadline.

**DOM-004** Task transitions MUST obey this table and current-revision checks.
The operation result MUST describe the actual transition.

| Operation | Admitted source state | Result |
| --- | --- | --- |
| Create | Expected absent | `inbox`, revision 0 |
| Set ready | `inbox`, `paused`, `blocked` | `ready` |
| Start | `inbox`, `ready`, `paused`, `blocked` | `active`; no implicit focus timer |
| Pause | `active` | `paused` |
| Block | Any nonterminal state | `blocked` |
| Complete | Any nonterminal state | `done` with owner-recorded completion receipt |
| Drop | Any nonterminal state | `dropped` |
| Restore | `done`, `dropped` | `ready`; preserve the earlier completion/drop history |

`done` and `dropped` are terminal until an explicit restore. Repeating an action
with its original idempotency key returns its receipt. A fresh command asking for
an inadmissible transition returns `state_conflict`; it does not create another
completion or advance the revision. Editing text or archive visibility does not
imply a task-state transition.

**DOM-005** Recurring tasks MUST separate the series from each occurrence. A
calendar cadence and an interval after completion are different cadence kinds.
Each series MUST declare one missed-instance policy: `retain`, `skip`, or
`roll_forward`. A series change MUST NOT rewrite earlier completion history.

Occurrence identity MUST remain stable through edits. Completing or skipping an
instance and creating the next eligible instance MUST share one local transaction
with a uniqueness constraint on `(series_id, original_occurrence_key)`. A retry,
offline duplicate, or restored snapshot MUST NOT produce another next instance.
Restoring a completed occurrence MUST NOT delete an already-created successor or
create another one. Backlog generation MUST be bounded by the calendar expansion
contract; any unmaterialized range remains explicit rather than silently empty.

**DOM-006** Tasks, calendar events, time blocks, and delivery occurrences MUST
have separate identities and commands. Several blocks MAY reference one task.
Removing a block MUST NOT delete its task; finishing a block MUST NOT complete its
task; completing a task MUST NOT cancel a meeting; moving a block MUST NOT move a
task deadline. A command that intentionally performs several changes MUST name
those changes and validate each affected revision.

Private preparation, travel, transition, and recovery blocks MUST remain distinct
from a shared event's description. An accepted event move MAY produce a proposal
for linked blocks. Pinned or detached blocks MUST remain unchanged without their
own authorized edit.

**DOM-007** A commitment MUST be a derived planning projection, not a second
editable event copy. It MUST carry the source identity, source revision, source
freshness, and planning treatment. Busy, free, tentative, declined, and canceled
source states MUST remain distinguishable. Overlapping imported commitments MUST
remain visible; the owner MUST NOT reject or alter them merely to obtain a feasible
local plan.

## Planning without hidden state changes

**DOM-008** Planning MUST operate over a bounded horizon and a declared set of
current source snapshots. Apply constraints in this order: source authority and
fixed commitments; user-selected deadlines and dependencies; pinned/frozen and
protected time; preservation of the accepted plan; user-selected priorities and
reduced unwanted switching. Quiet hours constrain interruptions and MUST NOT be
treated as work unavailability unless the user also declares that constraint.

A bounded placement heuristic MUST return its proposed delta, unplaced actions,
remaining conflicts, algorithm version, and source coverage. Failure to place an
action is not proof of mathematical infeasibility. Unknown or stale calendar
coverage MUST NOT be declared free time. Unallocated time MUST NOT be automatically
filled merely because it exists.

Dependencies MUST be bounded typed references to existing tasks or occurrences in
the authorized scope. Creating a native self-edge or cycle in scheduling
dependencies MUST fail atomically without modifying the graph. Imported unresolved
or cyclic constraints MUST remain visible source conflicts rather than being
silently removed. Dependency order constrains proposed placement; it MUST NOT
prevent the user from recording an actual manual completion out of order.

**DOM-009** A proposal MUST be inert until an authorized acceptance command. It
MUST name every affected local revision and relevant confirmed provider snapshot.
Acceptance MUST revalidate all dependencies, current scope, and domain invariants.
A changed dependency returns `revision_conflict` or `source_stale`; it MUST NOT
apply a partial local plan or silently replace a user's newer edits.

`plan.accept` MUST commit all valid local changes and their outbox intents in one
transaction. Provider confirmation is outside that transaction. Partial external
application MUST remain visible under the calendar contract. A direct user edit
within an already-understood scope need not incur a second generic confirmation.

## Transactions, receipts, and recovery

**DOM-010** The owning store MUST atomically commit the domain change, new
revision, command receipt, canonical request digest, audit reference, and required
outbox rows. A crash before commit leaves none of those changes; a crash after
commit leaves all of them recoverable. Read-check-write revision validation MUST
occur within that serialized transaction. A lost acknowledgement MUST be resolved
using the protocol receipt contract, never by assuming the transaction failed.

The transaction MUST NOT include an external network side effect. Model calls,
provider requests, and device installation occur after durable intent exists.
The implementation MUST bound write contention and surface a typed temporary
storage failure rather than silently losing a capture or falling back to another
authority store.

**DOM-011** A device MUST label these facts separately: `saved_on_device`,
`accepted_by_owner`, `installed_on_delivery_device`, and `confirmed_by_provider`.
Only applicable facts are shown; they are not a compulsory four-step sequence.
An offline native edit stores its target, base revision, immutable command identity,
and original authentication epoch. It MUST NOT be presented as host-accepted until
the host supplies the owning receipt.

Reconciliation MUST preserve rejected local intent for correction and MUST NOT
silently overwrite it with a mirror refresh. Locally effective stop, quiet, and
notification-suppression records remain effective even if an associated task edit
conflicts. Focus receipt upload MUST update host history without replaying timer
or notification effects.

**DOM-012** Every external effect MUST have a durable identity and explicit
state separate from its initiating aggregate. A command's local commit MUST NOT
be reported as external completion. An implementation MUST recover unstarted work
from the outbox, fence uncertain work, and use the external operation's retry
contract. Retrying an entire multi-effect plan to repair one failed effect is
forbidden.

**DOM-013** Undo MUST be a new compensating command against current revisions.
It MUST NOT overwrite changes made after the original action. Undoing a local
import before publication MAY remove its inserted records under the import batch
receipt. Undo MUST NOT claim to retract an invitation, notification, provider
write, or disclosed data that has already left the owner. Compensation against a
provider requires current authority and provider-version checks.

**DOM-014** Archive, forget, local delete, provider delete, and device
suppression MUST be different operations with different effects. A deletion MUST
invalidate future local work derived from the deleted object and preserve the
minimal replay/erasure fence until stale sources cannot reintroduce it. Sensitive
payloads MUST follow the deletion and retention contract in privacy; a tombstone
MUST NOT retain the deleted text merely to aid diagnostics.

Restore from backup MUST create or validate an active owner epoch, quarantine old
outbox entries, and reconcile external/device outcomes before enabling effects.
It MUST NOT reactivate retired epochs or resend archived effects. A provider full
refresh MUST NOT erase native tasks or pending desired changes.

**DOM-015** Goals, accepted checkpoints, capacity declarations, and durable
memory MUST retain user control and provenance. A goal MAY be paused or retired
without a penalty state. Missing capacity is `unknown`, not zero or illness.
Model-written checkpoint text MUST remain a proposal until accepted before it
replaces an existing checkpoint. An absent response or missed task MUST NOT become
a diagnosis, inferred consent, or a durable claim about motivation.

**DOM-016** Derived views, indexes, commitment projections, and synchronized
focus histories MUST be rebuildable from their owners and MUST NOT accept direct
authoritative writes. Rebuilding MUST preserve source coverage, deletion fences,
pending intent, and privacy exclusions. An index or model outage MUST leave native
capture, direct editing, local planning, accepted reminders, and owner-device stop
available within their declared offline capability.

## Acceptance cases

These cases require an implementation. Their presence is not execution evidence.

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| DOM-A01 | `DOM-001`, `DOM-002` | Device attempts provider mutation; create a deleted ID; exhaust a revision | Authority denied; tombstone blocks reuse; revision never wraps |
| DOM-A02 | `DOM-003`, `DOM-004` | Capture offline; complete twice under one key and again under a fresh key | Capture is retained; replay returns one completion; fresh invalid transition conflicts |
| DOM-A03 | `DOM-005` | Duplicate offline recurring completion, then restore the original instance | One successor; history retained; restore does not duplicate or erase the successor |
| DOM-A04 | `DOM-006`, `DOM-007` | Move/remove a task block beside overlapping imported commitments | Task deadline and meeting remain intact; source overlap remains visible |
| DOM-A05 | `DOM-008`, `DOM-009` | Stale coverage and manual edit race a proposal; native dependency cycle and imported unresolved edge | Stale acceptance makes no partial local change; native cycle is rejected; imported conflict stays visible; actual manual completion remains allowed |
| DOM-A06 | `DOM-010`, `DOM-012` | Crash before/after commit and lose the command acknowledgement | All-or-none local commit; one receipt; external state is reported separately |
| DOM-A07 | `DOM-011` | Offline task completion conflicts after local notification suppression | Intent survives; task is visibly provisional/conflicted; suppression remains effective |
| DOM-A08 | `DOM-013` | Undo after a later local edit and after a provider write | Revision conflict preserves later edit; remote compensation needs a fresh precondition |
| DOM-A09 | `DOM-014`, `DOM-016` | Restore old backup and rebuild provider/index state after deletion | No retired epoch or queued effect reactivates; deleted payload does not return |
| DOM-A10 | `DOM-015`, `DOM-016` | Model unavailable; missed tasks and no capacity declaration | Manual loop works; no diagnosis, coercive reminder, or invented capacity appears |
