# Product contract

Status: normative implementation requirements. Application implementation and
runtime acceptance evidence are pending.

Agenda is a general personal agent built on a restricted Dalgona integration.
Its daily schedule connects useful work with the user's available time. The
product owner owns this contract; trusted application and device owners enforce
the behavior described in the linked specifications.

Related contracts: [architecture](architecture.md), [domain](domain.md),
[calendar](calendar.md), [notifications](notifications.md), [design](design.md),
[Mindful](mindful.md), and [privacy](privacy.md). The
[human scheduling decision](../decisions/human-scheduling.md) records the reasons.
The [governing philosophy](../../PHILOSOPHY.md) establishes human augmentation
as the product's purpose, with behavior defined by this contract.

## Purpose and audience

**PROD-001** Agenda must support research, drafting, remembering, planning, and
authorized routines as ordinary personal-agent work. An accepted artifact, task,
event, or routine must remain usable independently of its originating
conversation. Deleting that conversation must not silently delete those objects.

**PROD-002** The product must support individual attention, sensory, transition,
and trauma-related preferences without requiring a diagnosis or personal history.
Autistic people, people with ADHD, and people with trauma-related needs inform
co-design. Identity must not automatically select a mode, grant, notification
policy, or intervention. Agenda must not assess a condition or claim clinical
efficacy from these requirements.

The intended outcome is less effort to choose, start, resume, and revise an
activity. Declining an activity, reducing its scope, resting, and retiring an
obsolete goal are valid outcomes.

## Task and calendar replacement

**PROD-003** Agenda must own native tasks, calendars, plans, and private time
blocks. A provider account must not be required for native ownership. Connected
events must retain their source, organizer, attendee, and permission semantics;
owning the interface must not imply authority over someone else's event.

**PROD-004** The declared task-replacement workflow must include capture, direct
editing, notes and checklists, next actions, optional project and goal links,
search, deadlines, recurring occurrences, completion, postponement, restoration,
archiving, bulk editing, and undo where a compensating change remains valid.
Unscheduled tasks must remain usable. Capturing a task must not require a project,
goal, estimate, or diagnostic explanation.

**PROD-005** The declared calendar-replacement workflow must include native
calendars; timed, all-day, and multiday events; day, week, month, and list views;
supported recurrence and exceptions; visibility and availability; reminders;
supported invitations and attendee responses; and task time blocks. Event time,
task deadline, and reserved work time must remain distinct. Removing a work block
must not delete its task; finishing a block must not assert task completion.

**PROD-006** Replacement must include a published compatibility matrix,
field-mapped task import, documented iCalendar import/export, a complete Agenda
archive, and a rehearsed exit path. The first connected provider is selected
Google calendars with permitted reading, bounded writing, and reconciliation.
Read-only free/busy is an intermediate integration, not calendar replacement.
Unsupported source fields or operations must be visible before commitment; an
import must not silently send invitations, activate inherited alarms, or fetch
remote attachments.

The first deployment target is one personal Linux host and an Android companion.
Additional providers, organization administration, and collaborative planning are
separate releases. The compatibility matrix defines the supported claim; it must
not imply support for every calendar service or every recurrence expression.

## A human schedule

**PROD-007** The schedule must support optional preparation, travel, transition,
and protected recovery blocks linked to an activity. Their durations must come
from the user or an accepted estimate or template. A source-event change must
expose affected linked blocks and conflicts. It must not silently move unrelated
commitments or publish private support notes.

**PROD-008** Goals must support an optional chain from direction to outcome,
project, and next action. Each goal must have an editable definition of enough
and a review date, which is distinct from a deadline. Pausing, revising, or
retiring a goal must be normal state changes. A long-term ambition must not
automatically fill the calendar or create reminders.

**PROD-009** Replanning must use the user's declared scope and availability,
preserve authority and genuine commitments, protect pinned and recovery time,
and minimize unwanted change to an accepted plan. It must return proposed
changes, unplaced work, and remaining conflicts. A failed bounded placement
attempt must not be presented as proof of mathematical infeasibility. Model
proposals and standing grants must pass the same trusted validation.

**PROD-010** Agenda must provide direct ways to say "I'm running late,"
"Something changed," and "Make today smaller." The user must not need to explain
symptoms, motivation, or emotions. A reduced plan must preserve real deadlines
and expose unresolved consequences; it must not invent more availability or
erase a protected break to make the result appear feasible.

## Agency, routines, and continuity

**PROD-011** A reminder must deliver an agreed template under a consent and
delivery policy without depending on a model. A routine must execute a separately
authorized, versioned, bounded workflow and report its output or failure through
the notification policy. A routine must not enlarge its own authority, invent
reminders, or block ordinary reminder delivery while waiting for inference.

**PROD-012** Core capture, native task/calendar editing, manual planning,
explicit reminder scheduling, local focus controls, and cached reviewed support
must remain useful without a model. The interface must distinguish native local
changes, host acceptance, provider confirmation, and device installation. Offline
or stale sources must not be shown as current evidence that time is free.

**PROD-013** Mindful and support content must remain optional. Disabling them
must not disable task/calendar use, research, or drafting. Starting a task must
not start a focus timer or support session. A check-in must never start grounding,
infer distress from silence, or compel a break.

**PROD-014** The general-agent release must demonstrate a bounded
research-to-draft workflow: admitted sources, a source-linked brief, an editable
artifact, visible unresolved questions, and an optional chosen next action.
Unavailable evidence must remain unavailable rather than become an invented
citation. The user must be able to stop at the artifact without creating a task.

## Human augmentation

**PROD-017** The user must retain authority over their goals, definition of
enough and extent of assistance. Agenda must respect a correction or rejected
priority within its stated scope and must not restore it from an inferred
preference without a new user instruction. Accepted support must remain
available under its declared policy; apparent success or inferred competence
must not silently taper it or require justification to keep it. Chosen
long-term assistance and bounded delegation are valid outcomes. This principle
must not add generic approvals inside an existing grant or enlarge that grant.
Declared expiry, revocation and delivery limits still apply; unavailable
assistance must be reported rather than reframed as a training exercise.

**PROD-018** Agenda must honor the user's requested involvement in a task.
Requests for hints, critique, guided practice and a finished artifact are
distinct instructions. It must not provide a complete solution in place of a
requested hint or withhold delegated work to impose practice. The user must be
able to change that instruction without a quiz, penalty or permanent competence
label. When requested, Agenda must supply a checkable explanation or reusable
strategy within its declared capabilities, or state why it cannot. The basis,
assumptions and uncertainty must be explicit. Learning support must remain
optional, interruptible and separate from execution authority.

## Claims and evaluation

**PROD-015** Release claims must name the supported workflows and providers and
link to recorded acceptance evidence. The manual pilot, TODO/calendar replacement,
and general-agent beta are separate gates. A specification check, component
library, source citation, or prototype must not be described as runtime,
accessibility, device-delivery, or clinical validation.

**PROD-016** Evaluation must prioritize user-reported effort, unwanted
interruption, correction burden, resumption, migration fidelity, and useful
operation without inference. It must also assess whether users can pursue their
chosen goals, understand consequential results when they want to, correct the
assistant and change assistance depth without unwanted supervisory work. It
must not optimize dependence, time in the app, raw task count, streaks, focus
minutes, or grounding completion. Fewer reminders, less AI use and unaided
performance must not be universal success criteria. Skill-development evaluation
must be voluntary, concern a user-chosen skill and state its assistance
conditions, observation period and limits. Usage alone must not be treated as
evidence of improved or degraded capability. Credible reports of capability or
control regression must be investigated; an unresolved violation of `PROD-017`
or `PROD-018` blocks the affected feature's release gate while accepted support
remains available. Formative research must not require diagnosis disclosure or
trauma narratives. A small usability cohort must not be presented as an efficacy
study.

## Preconditions and outcomes

| Operation | Preconditions | Required outcome | Failure behavior |
| --- | --- | --- | --- |
| Capture | Authenticated local owner and writable store | Original intent is saved before optional interpretation | Report unsaved capture; preserve entered text for recovery |
| Replan | Current source revisions, explicit scope, applicable authority, bounded horizon | Reviewable delta with conflicts and unplaced work | Preserve accepted state on stale input, denied authority, or unavailable source |
| Move an event | Source and actor rights permit the specific operation | Native acceptance or an explicit pending provider operation | Never label a pending or rejected remote write confirmed |
| Start a routine | Installed workflow, current grants, finite budget, output destination | Bounded run and an inspectable outcome | Stop or report failure without extending grants or generating extra nudges |
| Change involvement | User requests a different kind or amount of help | Apply the requested involvement within existing authority; preserve accepted work | Explain unavailable assistance; do not substitute compulsory practice or silently change goals |
| Claim replacement | Published compatibility matrix and passing runtime evidence | User can complete the declared workflows in Agenda | Keep the release labeled a pilot when a required workflow needs another app to repair it |

## Acceptance examples

These are proposed acceptance cases, not executed tests.

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| PROD-A01 | `PROD-001`, `PROD-014` | Delete a research conversation after accepting its draft | The draft remains editable and its sources remain inspectable |
| PROD-A02 | `PROD-002`, `PROD-013` | Enter no health information and decline Mindful | The normal task/calendar flow remains available |
| PROD-A03 | `PROD-003`, `PROD-012` | Create a native event and task without a provider account or model | Native ownership works; connected stale data remains labeled stale |
| PROD-A04 | `PROD-004`, `PROD-005` | Complete a recurring occurrence once and remove one work block | The series, task, and meeting retain their distinct states |
| PROD-A05 | `PROD-006`, `PROD-015` | Rehearse supported import, repeat import, export, and departure | No duplicates or hidden effects; unsupported fields are reported |
| PROD-A06 | `PROD-007`, `PROD-010` | Move an appointment under proper authority | Linked private blocks are proposed coherently and fixed conflicts remain visible |
| PROD-A07 | `PROD-008` | Retire an obsolete goal | No failure badge or automatic deletion of unrelated tasks |
| PROD-A08 | `PROD-009`, `PROD-010` | Reduce availability and request a smaller plan | Deadlines and protected time remain; unplaced work is named |
| PROD-A09 | `PROD-011`, `PROD-012` | A model provider fails during a routine | The failure is visible; reminders and native editing continue under their own policies |
| PROD-A10 | `PROD-015`, `PROD-016` | Publish a pilot report | Pending checks, measured behavior, participant feedback, and untested efficacy are separate |
| PROD-A11 | `PROD-008`, `PROD-009`, `PROD-017` | Reject a proposed priority and then request another replan in the same scope | The accepted correction remains; inferred preferences do not restore the rejected priority |
| PROD-A12 | `PROD-011`, `PROD-017`, `PROD-018` | Keep accepted reminders and a delegated routine after weeks of successful use; decline practice | Support continues under its declared policy without a competence test, penalty or new generic approvals |
| PROD-A13 | `PROD-014`, `PROD-018` | Request one hint, then explicitly request a complete draft | The first response preserves the requested learning role; the second produces an editable draft without changing execution grants |
| PROD-A14 | `PROD-015`, `PROD-016`, `PROD-017`, `PROD-018` | A pilot completes tasks faster but participants report that corrections are ignored and required hints are replaced with full solutions | Investigate the regression, block the violating feature and preserve accepted support; do not report speed or usage as proof of augmentation |

## Evidence boundary

[Primary sources](../sources.md) include W3C cognitive accessibility guidance,
NICE environmental adaptations, SAMHSA principles of voice and choice, WHO
self-help material, and participatory autistic-burnout research. They inform
design constraints. They do not establish that Agenda treats a condition,
prevents burnout, or has an optimal reminder cadence.
