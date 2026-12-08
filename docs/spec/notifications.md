# Reminder admission and delivery

Status: normative implementation contract. No reminder scheduler, mobile delivery,
or reliability guarantee is implemented or established by this repository.

Read with [domain](domain.md), [calendar](calendar.md), [protocol](protocol.md),
[Mindful](mindful.md), and [privacy](privacy.md). The
[state and delivery decision](../decisions/state-and-delivery.md) explains why
durable intent, effect admission, and external outcomes are separate.

## Consent and notification authority

**NOT-001** A reminder MUST derive from an explicit user command or an accepted,
bounded standing rule. The rule MUST state source, channel, delivery owner,
timing, expiry/late behavior, quiet exceptions, and any repeated-cue limit.
Starting a task, missing a deadline, or declining a cue MUST NOT create reminder
authority. Model output and third-party content MUST NOT decide whether an
interruption is authorized.

Explicit appointments, user-selected focus boundaries, optional planning prompts,
and outreach are different classes. Initial Focus cues are finite session-selected
reminders. Unsolicited adaptive coaching and a strict shared offline coaching budget
are outside the initial release. Outreach requires its own audience and scope.

**NOT-002** Each event/rule MUST declare notification authority as
`agenda_managed`, `provider_managed`, or `disabled`. Agenda MUST NOT create a
parallel local alert for a provider-managed rule merely because it imported the
event. Migration MUST inventory supported provider reminder settings, expose
overlap, and require the applicable grant before changing the user's own settings.
It MUST NOT change another attendee's preferences or claim control of unrelated
calendar applications and inaccessible provider defaults.

**NOT-003** Ordinary reminders MUST use deterministic, approved templates from
accepted domain state. Delivery MUST NOT wait for a model. A routine that uses a
model to produce an artifact is a separate workflow with its own budget and
failure state; its unfinished output MUST NOT block or invent an ordinary reminder.
Private lock-screen content MUST use the user's accepted display policy, with a
generic title by default. Support choices and diagnostic labels MUST NOT leak
through template interpolation.

## Identity and durable state

**NOT-004** A delivery occurrence MUST have a stable identity separate from rule
revision, owner epoch, transport attempt, and provider event ID. Its uniqueness key
is `(rule_id, logical_slot_key)`; the owner stores a UUID occurrence ID for that key.
For event-linked rules, the slot includes the source's stable instance identity and
the rule's boundary identity. For Focus, it includes session and boundary identity.
For native daily/weekly rules, it includes the nominal local calendar slot and its
declared timezone interpretation.

Text edits, source refresh, retry, and handoff MUST NOT create a new delivery for a
terminal slot. A deliberate resend is a new command with a new resend identity
referencing the original slot. A snooze changes that occurrence's next eligible
attempt under its command receipt; it MUST NOT change a task deadline, event time,
or recurrence master.

**NOT-005** Rules have `active`, `paused`, `canceled`, or `expired` state. A
canceled or expired rule does not silently reactivate. Occurrence state follows
the table below; user response and transport outcome are separate records.

| State | Allowed next state | Meaning |
| --- | --- | --- |
| `planned` | `ready`, `suppressed`, `expired`, `coalesced` | Durable slot, not admitted |
| `ready` | `admitted`, `suppressed`, `expired`, `coalesced` | Eligible under timing; policy still needs checking |
| `admitted` | `submitted`, `failed`, `unknown` | Effect authority recorded before transport I/O |
| `failed` | `ready` | Proven not submitted; bounded retry remains authorized |
| `unknown` | `submitted`, `failed` | Positive reconciliation evidence resolves uncertainty |
| `submitted`, `suppressed`, `expired`, `coalesced` | Terminal for automatic dispatch | No implicit replay |

`submitted` means the documented transport acceptance, not human-visible delivery.
Optional `displayed`, `opened`, or `acted` facts MUST name the platform evidence
supporting them. No response is missing response data, never proof of distress or
permission to escalate. Each attempt has a unique attempt ID under the same
occurrence/effect identity.

## Admission and cancellation boundary

**NOT-006** Effect admission MUST be serialized with local quiet, suppression,
cancel, expiry, ownership, source revision, and current known grant/policy checks
in the delivery owner's store. The admitted record MUST include occurrence,
attempt, owner epoch, source/rule revision, and effective policy/grant revision.
A committed restrictive change prevents later admissions on that owner.

The transaction MUST commit admission before transport I/O. A worker claim or
timer callback is not admission. An earlier admitted effect may complete or become
uncertain after cancellation; the UI MUST not report it definitely canceled.
Remote quiet/revocation becomes effective on an offline owner only upon its
acknowledgement or an already-installed validity boundary. The host MUST NOT claim
that its own commit instantly changed an unreachable device.

**NOT-007** Recovery MUST distinguish an unadmitted claim from an admitted attempt.
An abandoned claim with no admission may be requeued. An admitted attempt without
a definitive result MUST become `unknown`. Reuse channel idempotency or query by
the original effect identity when supported; otherwise do not automatically resend.

A failure may be retried only when evidence establishes no submission, the cause
is transient, and the rule, owner, expiry and attempt budget remain valid. Retries
MUST use bounded backoff and MUST NOT enlarge the rule's authority. This contract
does not promise exactly-once human-visible notifications.

**NOT-008** Stop/cancel/snooze/quiet commands MUST have durable idempotent receipts.
The same key returns the same committed result; a later fresh command is a new
decision. Local stop and quiet MUST remain available without a model or host
connection and despite a task-edit conflict. Dismissing a displayed notification
MUST NOT complete its task or cancel its source event unless the action explicitly
names that operation.

A direct local focus stop MUST first commit a restrictive suppression fence for
that exact session, serialized with cue admission. This fence MUST take effect
even when the separate revisioned `focus.stop` aggregate command returns
`revision_conflict`. The local bridge then reconciles the session's stopped state
using a fresh expected-revision command. Reconciliation failure, a stale state
projection, or a retry MUST NOT remove the fence or permit further cue admission.
An already admitted external attempt retains the outcome limits of `NOT-006`.

## Timing and shared interruption policy

**NOT-009** Timing MUST distinguish UTC deadlines, native zoned recurrence, and
elapsed durations. Native daily/weekly reminder rules use a declared IANA zone and
timezone-data version. Their initial gap policy is the first valid local instant
after a nonexistent time; a repeated local time fires once at its first occurrence.
The configured rule MUST expose that policy. Imported event recurrence instead
follows the calendar standard and source exceptions.

Each occurrence MUST have `not_before` and exclusive `expires_at`, or an explicitly
accepted late policy that derives them. At admission, `not_before <= now < expires_at`.
An elapsed timer MUST use the platform's required monotonic basis, including sleep
where the Focus contract requires it. Clock corrections MUST NOT extend a duration.
After downtime, expired optional cues MUST be suppressed/expired, not replayed in
a burst. Reconstructing calendar history is not a reason to dispatch old alerts.

**NOT-010** All local channels MUST share one admission policy. Quiet scopes are
`focus`, `optional`, and `all`, with a visible duration or explicit until-resumed
state. Existing accepted exceptions remain explicit; the app MUST NOT invent an
urgency exception based on a diagnosis, inferred mood, or model interpretation.
Starting support MUST NOT automatically change global quiet or cancel appointment
reminders.

When a Focus cue overlaps an explicit transition reminder on the same owner,
channel, permitted timing and privacy scope, the optional cue MAY be coalesced into
that reminder. Its record MUST reference the resulting effect and become terminal;
it MUST NOT return later as a separate alert. An appointment cue MUST not be masked
by an optional check-in. Per-session finite cue limits, local cooldown, and expiry
remain enforced. A future account-wide offline optional budget requires disjoint
device allowances or online reservation; copied counters are insufficient.

## Device bundles and ownership

**NOT-011** A host schedule bundle MUST include bundle ID, owner device, owner
epoch, monotonically increasing bundle revision, issue/validity information,
occurrence IDs and source revisions, policy revision, and an authenticated digest.
The first-party bridge MUST verify the sender and ownership; UI/plugin-supplied
claims are not authority. Initial coverage is at most seven days and MUST be shown
with last-confirmed synchronization time.

Accepting a bundle MUST atomically update the local schedule intent without
discarding newer suppression records. Device OS registration is a separate effect:
acknowledge `installed_complete` only after the required registrations/cancellations
are confirmed. Partial registration remains `installed_partial` with affected
occurrence status. Every OS callback MUST recheck current local state before
admission, so an old alarm callback cannot bypass a newer bundle or quiet action.
Reject older bundle revisions; never install indefinite repeating alarms beyond
the bundle's validity.

**NOT-012** There MUST be one delivery owner per rule and one owner per live Focus
session. Ownership transfer requires acknowledgement that the previous owner's
pending deliveries were canceled, or validity expiry already installed and
enforced on that owner. A host MUST NOT invent a retroactive expiry or silently
take over because the owner is offline.

Validity MUST not extend because a wall clock moves backward. Anchor finite
validity to a trustworthy clock basis when accepting the bundle. If reboot or a
clock discontinuity prevents the device from proving an old bundle is still valid,
it MUST suspend that bundle and require renewal rather than risk overlapping
ownership. New-owner activation MUST respect the previous grant's actual validity.
This limitation MUST be visible in capability and coverage state.

**NOT-013** Local suppression MUST use durable tombstones keyed to the logical
occurrence/rule scope, not only an OS notification handle. Offline completion,
cancel, or quiet can restrict that device immediately while the associated native
edit remains pending. A stale host bundle, revision-conflict reply, provider refresh,
or restored cache MUST NOT remove that restriction. Re-enabling requires a fresh
explicit instruction naming its scope.

Retain suppression/terminal-occurrence fences until all bundles and source
generations capable of replaying the slot have expired, been acknowledged, or been
retired. Retention is based on the stale-source horizon, not an arbitrary short TTL.
An active recurring rule retains the minimal terminal-slot coverage needed to
prevent rematerialization; contiguous covered slots MAY be compacted without
weakening that guarantee.

**NOT-014** Native edits, provider confirmation, delivery installation, and live
Focus ownership MUST remain separate. A pending provider-backed move preserves the
last-confirmed reminder unless the user suppresses it. A confirmed move invalidates
obsolete unadmitted cues but cannot retract an admitted one. A host-accepted native
change still needs device installation acknowledgement. Uploading a device-owned
Focus receipt MUST synchronize history without starting another timer or cue.

## Capability, privacy, and diagnostics

**NOT-015** Device capability MUST report actual supported state, including
notification permission, applicable alarm capability, expired coverage,
installation failure, and last-confirmed status when unreachable. Force-stop,
uninstall, revoked permission, and ordinary process death MUST not be presented as
equivalent recoverable conditions. Request exact timing only for supported,
qualifying user-selected cases. The UI MUST not label an unsupported alarm reliable
or promise medical-alarm delivery.

**NOT-016** Pending content MUST follow encrypted payload retention. Terminal
delivery records MUST discard rendered private text when no longer needed and
retain only the minimal identity/outcome/fence metadata required for recovery.
Logs MUST exclude task titles, event descriptions, support choices, and secrets.
User-visible explanations MAY be stored separately under the privacy contract.
Deleting a source MUST queue cancellation to paired devices and report pending
acknowledgements; local deletion is not proof of remote erasure or suppression.

## Acceptance cases

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| NOT-A01 | `NOT-001`, `NOT-002` | Import provider reminders; miss tasks without enabling coaching | No extra authority; notification owner/overlap is explicit |
| NOT-A02 | `NOT-003`, `NOT-016` | Model fails and a reminder becomes due with private support context nearby | Approved deterministic reminder remains available; no private data enters logs or lock screen |
| NOT-A03 | `NOT-004`, `NOT-005` | Deliver slot, edit text, hand off owner, then rebuild schedule | Stable identity remains terminal; no new automatic delivery |
| NOT-A04 | `NOT-006`, `NOT-008` | Barrier before/after admission races local quiet; local focus stop has a stale aggregate revision | Durable local suppression blocks later admissions despite revision conflict; earlier attempt remains in flight/uncertain; state reconciliation cannot remove suppression |
| NOT-A05 | `NOT-007` | Crash after claim versus after admission; transport acknowledgement lost | Unadmitted work recovers; uncertain attempt is not blindly resent |
| NOT-A06 | `NOT-009` | DST gap/fold, wall-clock rollback, sleep across several optional cues | Declared semantics; no stretched duration or overdue cue burst |
| NOT-A07 | `NOT-010` | Focus cue, appointment and grounding coincide | Shared policy coalesces only allowed cues; appointment remains governed by its own rule |
| NOT-A08 | `NOT-011`, `NOT-012` | Partial OS registration; stale callback; offline old owner; uncertain validity after reboot | Truthful installation state; old callbacks fail checks; no unsafe takeover |
| NOT-A09 | `NOT-013`, `NOT-014` | Offline suppression conflicts with task edit; provider refresh and old bundle follow | Suppression survives; pending/confirmed/installed facts remain separate |
| NOT-A10 | `NOT-014` | Upload a stopped Focus session from another device | History updates only; no duplicate timer or cue |
| NOT-A11 | `NOT-015`, `NOT-016` | Permission revoked or device offline during deletion | Capability/erasure remain pending or unavailable, never falsely complete |
