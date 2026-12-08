# Mindful and voluntary support contract

Status: normative implementation requirements. Runtime, device, content-review,
usability, and efficacy evidence are pending.

Mindful helps a user notice a chosen boundary and decide whether to continue,
wrap up, or pause. The live session's device owns its timer and cues. The host
owns only its synchronized projection and the ordinary task/calendar records.
Related contracts: [domain](domain.md), [protocol](protocol.md),
[notifications](notifications.md), [design](design.md), and [privacy](privacy.md).

## Intent and ownership

**MND-001** Mindful must recognize explicit session state, user-chosen
boundaries, deliberate extensions, and confirmed transition constraints. It must
not claim to detect hyperfocus, dissociation, distress, burnout, or continuous
attention. Sustained concentration must not be labeled unhealthy. The initial
feature must use no foreground-app tracking, idle monitoring, camera,
microphone, screen capture, window titles, keystrokes, or wearable data.

**MND-002** A focus session must start only from a deliberate user action under
a current, finite, locally accepted policy. Starting a task must not start a
session. A saved policy may be reused without repetitive permission prompts and
may specify no check-ins. The user must see the selected boundary, cue policy,
modality, and validity before activation.

**MND-003** The initiating device must own the live session. Enforce one active
session per device and one owner per session. Distinct sessions may be started
on disconnected devices; the product must not claim global exclusivity, combine
their durations into measured attention, or silently cancel either. The host
must not start another timer or replay a cue when it receives session history.
Live transfer is outside the initial contract.

**MND-004** Before reporting a start accepted, the owner must durably record
session identity, revision, authenticated device identity and epoch, policy
version and validity, boot identity, clock anchor, accumulated segments, pauses,
finite cue identities, and the command outcome. Local commands must be
idempotent. A failed durable start must not leave an unreported active session
or background cue. The trusted transport or first-party local owner supplies
authenticated authority. The command envelope supplies the request only; caller
data must not self-assert an owner grant.

## Time and state

**MND-005** Elapsed-duration boundaries must use a supported sleep-inclusive
monotonic clock within one boot. Explicitly paused segments must not accumulate.
A dated wall-clock boundary must carry its date and timezone interpretation.
Clock correction and travel must not stretch an elapsed-duration boundary.
Ordinary process recovery may use persisted anchors within the same boot; after
reboot, mark the session interrupted unless verified platform evidence permits
continuity. Never reconstruct measured focus from wall-clock subtraction.

**MND-006** A chosen planning duration is not an enforced stop or authorization
expiry. Reaching it may emit only an explicitly selected cue; it must not
automatically pause the session, close other applications, move an appointment,
or create another cue. Policy validity is a separate finite limit: at its expiry,
the session becomes expired and admits no further cues. A requested cue must fit
the installed validity and grace policy or be rejected before start.

The initial machine proof covers a duration and finite cue-offset list as
described in [protocol](protocol.md). Domain validation must establish strictly
increasing offsets within the selected duration. A structural schema alone does
not establish that ordering or grant validity.

**MND-007** The owner must apply the state transitions below. Pause suspends
elapsed accumulation and optional focus cues. Resume requires user action and
current validity; missed optional wall-clock cues expire. Stopped and expired
sessions are terminal. Resuming an interrupted session establishes a new
verified clock segment and must not count an unobserved gap as focus time.

| Current state | Trigger | Result | Cue behavior |
| --- | --- | --- | --- |
| Absent | Accepted start | Running | Install only the accepted finite set |
| Running | User pauses | Paused | Suspend pending optional focus cues |
| Paused | User resumes under current validity | Running | Restore remaining eligible cues; expire missed wall-clock cues |
| Running, Paused or Interrupted | User stops | Stopped | Prevent new admissions and cancel pending cues |
| Running or Paused | Continuity cannot be established | Interrupted | Suspend cues until explicit recovery |
| Interrupted | User resumes with valid new anchor | Running | Revalidate remaining cues without replay |
| Nonterminal | Installed validity ends | Expired | Prevent new admissions |
| Stopped or Expired | User wants another session | New session identity | Old terminal cues remain terminal |

Explicit appointment and independently accepted finish-time reminders retain
their own policy; pausing focus must not silently suppress them.

## Cues and direct control

**MND-008** Each agreed boundary must have one stable cue identity independent
of later policy revisions. An extension may create a new explicitly accepted
boundary; it must not revive an old terminal cue. Apply finite per-session
limits, local cooldown, grace, and the notification contract's serialized
admission checks. On wake or reconnection, expire missed cues and admit at most
one still-relevant cue under the accepted grace policy.

**MND-009** Every cue must state a factual reason, relevant source freshness,
and any pending provider change. A pending appointment move must not replace the
last-confirmed transition time. A confirmed change must invalidate obsolete,
not-yet-admitted cues. An optional focus cue may be coalesced into a relevant
explicit transition reminder only when accepted channel and policy semantics
permit it; it must not obscure that reminder.

**MND-010** A missed check-in must expire without inferred distress, louder
audio, repeated interrogation, a forced overlay, outreach, or increased
authority. A separately accepted finite cadence or extension-count rule remains
permitted. No-response must not create that rule. Quiet focus prompts must state
scope and duration separately from global quiet.

**MND-011** The check-in must provide direct Continue, Wrap up, Pause, and Quiet
focus prompts actions. Continue must show its next chosen boundary and any known
conflict without forcing a change to the commitment. Wrap up may preserve
Agenda's artifact position and an accepted checkpoint; it must not claim to have
saved unsaved work in another application. The user may continue concentrating
or decline every support action without penalty.

**MND-012** Local Stop and Help me stop must remain available despite host or
model outage, permission expiry, or a conflicting command. Commit the local stop
or suppression before admitting any further optional cue. An older host
projection must not remove it. Already admitted output may complete or become
uncertain under the notification contract; the interface must not claim to
retract a previously sent cue.

**MND-013** A remote stop or preference change must remain Pending until its
owner acknowledges it. Expiry of a validity limit already enforced by the owner
can establish that new cues are unauthorized; it cannot establish that the
remote command arrived, that local data was erased, or that the timer stopped
earlier. Offline use must expose actual OS permission and delivery limitations.

## Grounding and the path back

**MND-014** A support session must require deliberate selection and start.
Provide a silent low-input rest route with no exercise. A combined Pause and
ground action must pause focus before starting selected content; if content
cannot start, focus remains paused and the failure is visible. Finishing support
must not restart focus, change global quiet, or cancel appointment reminders.
Help me stop must permit skipping checkpoint editing and grounding entirely.

**MND-015** Playable support content must be a reviewed, versioned, finite
content pack with provenance, reviewer, locale, modalities, instructions,
optional duration, and documented redistribution rights. The player must not
execute embedded tools or model-generated interventions. Initial somatic content
must be limited to reviewed gentle awareness or movement choices. It must not
include generated trauma processing, intense breathwork, forced exposure, or
claims to reset a nervous system. A model may locate an admitted session; it
must not replace its reviewed steps.

**MND-016** Selection and playback must enforce current locally known modality
exclusions, including audio, closed eyes, breath focus, body scanning, movement,
touch, or named sensory prompts. A new local exclusion must stop affected owned
output; an old cached selection cannot override it. Remote changes remain
pending under `MND-013`. App-generated audio needs a selected audio route and
must not start from an unsolicited check-in. These controls must not disable the
user's independently controlled assistive technology.

**MND-017** Stop, Skip, and Return must remain direct during support. Owned
playback and future steps must be canceled on Stop even if persistence or
inference fails. Already emitted sound cannot be retracted. Do not require
completion, feedback, an emotional label, or a reason for declining. Do not
assert environmental facts the app cannot establish, such as "You are safe now."
Support steps must not trap the user in a modal or timer.

**MND-018** Focus history must follow the privacy contract: retain current
operational state and necessary replay protection; longer personal history is
opt-in for a declared period. Session duration, silence, extension count, and
support choices must not become a hidden health profile or productivity rank.
Evaluate wanted cues, useful timing, stopping, resumption, and unwanted
interruption. More focus minutes or completed grounding sessions must not be
the success target.

## Preconditions and failure outcomes

| Action | Preconditions | Postcondition | Failure outcome |
| --- | --- | --- | --- |
| Start focus | Current local policy and epoch, valid clock anchor, no active local session, durable store | One device-owned running session and finite eligible cues | No acceptance or hidden timer if the start cannot be persisted |
| Extend | Current session revision, explicit bounded instruction, current authority | New boundary or changed pending boundary without replay | Preserve prior state and explain stale/expired authority |
| Pause and ground | Active focus, selected admitted content, current exclusions | Focus paused; selected content starts only if eligible | Keep focus paused if playback fails; never report both actions succeeded |
| Stop locally | An owned nonterminal session or pending cue exists | Terminal stop or suppression, no later optional admission | Local stop remains possible even when host reconciliation is pending |
| Resume after reboot | Explicit user action, revalidated policy, new verified anchor | A new elapsed segment with unobserved time excluded | Remain interrupted if continuity or authority is unresolved |

## Acceptance examples

All cases are proposed and remain unexecuted until an implementation exists.

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| MND-A01 | `MND-001`, `MND-002` | Start a task, then deliberately start focus with no cues | Task start produces no monitoring; the silent session makes no health or attention claim |
| MND-A02 | `MND-003`, `MND-004` | Start distinct sessions on two offline devices; retry each start | One session per local device, no duplicate timer, no claim of global exclusivity |
| MND-A03 | `MND-004`, `MND-012` | Fail the durable start; separately stop an existing session during host outage | Failed start creates no hidden cue; existing local stop still prevents new admissions |
| MND-A04 | `MND-005`, `MND-007` | Change wall time, sleep, pause, kill the process, and reboot | Duration semantics remain explicit; unverified reboot continuity becomes Interrupted |
| MND-A05 | `MND-006`, `MND-008` | Reach the chosen duration with one explicitly listed final cue | The cue may fire once within validity; no forced stop or extra cue is created |
| MND-A06 | `MND-007`, `MND-014` | Pause and ground, then exit support | Focus stays paused, expired optional cues do not replay, and appointments retain their policy |
| MND-A07 | `MND-008`, `MND-010` | Ignore a cue, revise policy, and reconnect after several boundaries | Terminal cues stay terminal; no escalation or cue burst occurs |
| MND-A08 | `MND-009` | An appointment move is pending, then confirmed | Cues describe the last-confirmed state until confirmation; obsolete pending cues are invalidated |
| MND-A09 | `MND-011` | Continue beyond a planning boundary, then wrap up | A conflict is visible without moving it; only Agenda's own context is saved |
| MND-A10 | `MND-012`, `MND-013` | Stop locally, deliver a stale host projection, and request remote stop from an offline owner | Local stop survives; remote acknowledgement is not invented |
| MND-A11 | `MND-014`, `MND-017` | Choose Help me stop and decline every exercise | Silent rest or direct return is available without a questionnaire or penalty |
| MND-A12 | `MND-015` | Supply unreviewed generated steps or an unlicensed pack | The player refuses activation; cited source existence is not treated as content approval |
| MND-A13 | `MND-016`, `MND-017` | Exclude audio during playback and press Stop while the host is unavailable | Owned affected output and future steps stop; assistive technology remains under user control |
| MND-A14 | `MND-018` | Disable personal history and inspect telemetry and metrics | Necessary minimal receipts remain bounded; no hidden health inference or productivity ranking exists |

## Evidence and uncertainty

W3C supports control over reminders and interruptions; SAMHSA informs voice,
choice, and transparency; WHO supplies a grounding/self-help reference. See
[primary sources](../sources.md). These sources do not validate Agenda's overrun
detection, prove treatment or burnout prevention, or establish an optimal timer
interval. The hypothesis is that chosen boundaries and an easy resumption path
can make unwanted overruns and transitions easier to manage. It requires user
research and must remain distinct from clinical claims.
