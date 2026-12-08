# Design and accessibility contract

Status: normative implementation requirements. Visual tokens are starting
values; no accessibility or usability result is claimed.

The client owns presentation and immediate local feedback. Domain, provider,
delivery, and focus owners remain authoritative for their state. Related
contracts: [product](product.md), [calendar](calendar.md),
[notifications](notifications.md), [Mindful](mindful.md), and
[privacy](privacy.md). Accessibility evidence is indexed in
[primary sources](../sources.md).

## Information architecture

**UX-001** The main navigation must remain **Today**, **Conversations**,
**Plans**, and **Library**. Ask Agenda, direct capture, Quiet, and voluntary Pause
must be reachable without rearranging navigation based on inferred mood,
capacity, or diagnosis. Settings must expose integrations and permissions.

| Surface | Main job | Required content |
| --- | --- | --- |
| Today | Orient and continue | Chosen next action, genuine commitments and transitions, capture inbox, resumable work, optional focus strip |
| Conversations | Research, draft, and ask | Editable output, adjacent sources, current work state, stop and resume |
| Plans | Own future intent | Schedule, Tasks, Goals, and Routines sections; reviewable edits and scope |
| Library | Retrieve durable work | Accepted notes, drafts, briefs, selected sources, and What Agenda remembers |

**UX-002** Today must show a calm selected-day view with direct access to the
complete schedule. Plans must offer day, week, month, and list views of the same
records. The list view must support every essential scheduling operation without
dragging, color recognition, or fine pointer control. Density preferences must
not change data, consent, or enabled features.

**UX-003** Capture must save the original text before classification, date
interpretation, or model work. No project, category, estimate, or conversation
must be required. Voice must have separate microphone consent and an equally
usable text path. An ambiguous date must become an editable unscheduled proposal
or a focused clarification, not an invented commitment.

## Work, schedule, and change

**UX-004** The client must distinguish a task, its deadline, a work reservation,
and an appointment in labels and editing controls. It must expose source,
timezone, recurrence-edit scope, sync state, and organizer rights when they affect
a decision. Pending sync and stale data must remain distinguishable from
confirmed commitments and free time.

**UX-005** Grouped proposed edits must show affected items, unchanged protected
constraints, unresolved conflicts, and unscheduled work before acceptance. Direct
edits to an owned flexible item within understood scope must not require a second
generic confirmation. Shared invitations, broader grants, conflict overwrites,
and series-wide changes must present their actual scope. A standing grant may
remove repetitive prompts only inside its explicit limits.

**UX-006** The direct actions "I'm running late," "Something changed," and
"Make today smaller" must work without an explanation of symptoms or emotions.
The client must preserve the user's selected near-term freeze and pinned items.
It must not portray unallocated time as work the user failed to schedule.

**UX-007** Starting an activity must expose a concrete next action without
implicitly starting monitoring, a timer, audio, or recording. Pausing must offer
an optional checkpoint. After an absence, the client must show current
commitments and a way to restart without a punitive missed-task wall. Generated
checkpoint text must be labeled and accepted before replacing existing accepted
text.

**UX-008** A long-running agent request must expose Working, Waiting for you,
Paused, Complete, or Failed state, a concise current-step explanation, and a
direct stop control. On a wide display, output may sit beside the conversation;
on a narrow display, the conversation/output switch must preserve each position.
Sources, assumptions, unresolved questions, and proposed actions must be adjacent
to the output rather than buried in tool transcripts.
On request, provide a concise, checkable explanation of a recommendation using
its available inputs and constraints; do not invent an unavailable basis. Let
the user change their requested involvement as defined by `PROD-018`. Reading an
explanation or completing practice must not be required to use direct editing
or an already authorized action. Closing guidance must preserve accepted work
and return to the same task without changing grants.

## Quiet, support, and private context

**UX-009** Quiet controls must state scope and duration. Quiet focus prompts and
Quiet all reminders must be distinct. Existing exceptions must be visible rather
than implied by urgency. A remote device change must remain Pending until
acknowledged; the client must not claim it has silenced an offline phone. Turning
on a support session must not silently change global quiet policy.

**UX-010** A chosen focus check-in must explain Why now with observed facts and
offer direct continuation, wrap-up, pause, and quiet controls. Stop, Skip, and
Return must remain visible during support content. No surprise voice, forced
full-screen input, compulsory body-focused activity, or escalating prompt after
silence is permitted. A low-input route must include silent rest without an
exercise or questionnaire.

**UX-011** Private preparation, recovery, and support notes must remain separate
from calendar-visible fields. Sharing and export must preview the actual public
fields or a generic Busy block. A diagnosis or personal reason for declining an
activity must never be a required field. Diagnostics must not appear as normal
task content or expose sensitive payloads in error messages.

## Presentation and implementation direction

**UX-012** The web client must use React, Vite, and Park UI with strict typed
boundaries. Android must load a signed local UI bundle before granting access to
its narrow native bridge. Remote navigation must not inherit that bridge. A
component library must not be treated as proof of accessible behavior. The
verified Park UI setup supports the selected composition; this contract does
not assert a direct Svelte integration.

**UX-013** Use stable semantic tokens, restrained emphasis, clear labels, and
predictable spacing. Do not use gradients, decorative urgency, automatic sound,
or animated transitions. Asynchronous updates must preserve focus and avoid
unexpected layout movement. A dark theme must use the same semantic roles and
undergo its own verification.

| Token | Initial value | Required use |
| --- | --- | --- |
| Canvas | `#FAF8F2` | Warm neutral ground |
| Surface | `#F1EEE5` | Structural separation |
| Ink | `#20251F` | Main text |
| Secondary ink | `#62695F` | Supporting text, subject to context contrast checks |
| Accent | `#405E45` | Primary action or selection with a text/state cue |
| Typography | Hanken Grotesk for Latin, Pretendard for Korean; Bricolage Grotesque sparingly for titles | Bundle verified fonts and record distribution rights |
| Spacing | 4, 8, 12, 16, 24, 32, 48, 64 | Shared responsive rhythm |

**UX-014** Essential web flows must meet the declared WCAG 2.2 AA target and
also undergo cognitive-accessibility review. Verification must include keyboard
use, screen readers, visible and unobscured focus, contrast, magnification, text
resizing, reflow, Korean input, and alternatives to spatial gestures. Timed cues
must not impose a response timeout on ordinary editing or require a motor action
to stop content. State must not rely only on color, sound, position, or animation.

**UX-015** Errors must preserve recoverable input and explain the failed action,
current known state, and useful next step. Invalid, stale, denied, unavailable,
pending, and uncertain outcomes must not collapse into a success message or a
generic failure that conceals whether an external effect occurred. A user-facing
explanation must use ordinary language; detailed diagnostics belong in their
separate, privacy-controlled surface.

**UX-016** Research must test the real supported flows with adults with varied
sensory, attention, and trauma-related needs, including people who stopped using
planning applications. Participants must be able to omit diagnosis, decline an
exercise, or stop participation without explaining personal history. No design
token, interface review, or small study may be advertised as clinical efficacy.

## Interaction preconditions and outcomes

| Interaction | Preconditions | Required outcome | Failure behavior |
| --- | --- | --- | --- |
| Save capture | Input exists and local save is available | Confirm durable capture before optional interpretation | Keep entered text and state that it has not been saved |
| Apply grouped edits | Current preview identifies scope and relevant revisions | Display accepted native state and separate pending provider outcomes | Keep the prior accepted state or show explicit partial external outcomes |
| Quiet a device | Device is local, or a remote command can be queued | Immediate local state or an honest pending remote state | Preserve local stop access; do not claim remote acknowledgement |
| Stop support | A session or media output is active | Stop further steps and cancel owned playback; retain direct Return | Keep Stop usable even if persistence, inference, or the host is unavailable |
| Resolve conflict | Current and proposed versions are available within authority | Show the difference and submit a new scoped command | Do not overwrite or discard user intent silently |

## Acceptance examples

These cases remain pending until an implemented client is tested.

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| UX-A01 | `UX-001`, `UX-002` | Change density and reopen after an absence | Destinations and data identity remain stable |
| UX-A02 | `UX-003`, `UX-015` | Disable inference and enter an ambiguous date | Original text is saved without a fabricated event |
| UX-A03 | `UX-002`, `UX-004`, `UX-014` | Edit a recurring event using keyboard/list and pointer/week views | Both paths support the same operation and communicate the same scope |
| UX-A04 | `UX-004`, `UX-005` | Edit one instance, a series, and a shared invitation | Each exposes its distinct effect scope before commitment |
| UX-A05 | `UX-006`, `UX-007` | Reduce availability without a reason | Frozen items remain protected and a checkpoint supports return |
| UX-A06 | `UX-008`, `UX-015` | Stop work on mobile and resume on a wider display | Output position and unresolved sources remain available |
| UX-A07 | `UX-009` | Change quiet policy while the target phone is offline | Remote status stays Pending and appointment policy remains legible |
| UX-A08 | `UX-010` | Decline exercises, use silent rest, and stop | Direct return is available without a completion penalty |
| UX-A09 | `UX-011` | Share a Busy block | Actual outgoing fields exclude private preparation notes and reasons |
| UX-A10 | `UX-012` | Navigate to remote content | Native notification and local-cache bridge operations are unavailable to it |
| UX-A11 | `UX-013`, `UX-014` | Test actual sensory and accessibility behavior | Contrast, focus, reflow, Korean composition, and no automatic motion/audio satisfy the declared checks |
| UX-A12 | `UX-016` | A participant declines personal questions and grounding | Useful task/calendar testing still proceeds |
| UX-A13 | `UX-005`, `UX-008`, `PROD-012`, `PROD-018` | Inspect a plan's available basis, close guidance, then correct an accepted artifact while inference is unavailable | Input and work position remain; direct editing works without a lesson or extra generic approval, and unavailable explanations are not fabricated |

## Evidence boundary

W3C supplies the accessibility target and supplemental cognitive patterns.
SAMHSA's choice and transparency principles and NICE's environmental guidance
inform product decisions. Their application here is a design inference. See
[primary sources](../sources.md) for evidence and its limits.
